# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Home Assistant custom integration (`kidroutine`) for tracking a kid's daily chores and screen time. It lives in `custom_components/kidroutine/` and is installed via HACS from this GitHub repo: HACS pulls a new copy when the `manifest.json` version changes, then HA must be restarted.

There is no build system, test runner, or linter configuration in this repo.

## Architecture

The integration has two layers that communicate exclusively via HA's WebSocket API — the frontend cards never call HA REST endpoints or read entity states directly.

### Python backend (`custom_components/kidroutine/`)

**Storage** (`store.py`) — three independent `Store` wrappers ("today" always comes from `_today()`, i.e. HA's configured timezone, never `date.today()`):
- `ChoreDefinitionStore` — persists chore definitions (UUID-keyed dicts: name, schedule, type, options, enabled). Schedule format is `"daily"` or `"weekly:monday,friday"`.
- `DailyStateStore` — rolling 7-day dict keyed by ISO date string (e.g. `"2026-05-04"`). Each day holds `done` (list of chore IDs), `choices` (chore_id → chosen option), and `done_names` (name captured at mark-done time so history survives chore deletion). **No daily reset timer** — the date rolls over naturally when a new date is first accessed. Schedules also include `"weekly_once"` (shown each day until done once that week; stays visible on its completion day so it can be undone).
- `ScreenTimeStore` — per-day screen-time minutes, sessions, an active session, and daily/weekly limits. Pushed to `ScreenTimeTodaySensor` / `ScreenTimeWeekSensor` via `update_from_state()`.

Admin chore edits (`add_chore`/`update_chore`/`delete_chore`) also refresh the chore sensors, and the midnight tracker in `__init__.py` refreshes both chore and screen-time sensors.

**WebSocket API** (`ws_api.py`) — all commands prefixed `kidroutine/`. Read: `get_today`, `get_history`, `get_chores`. Write: `mark_done`, `pick_choice`, `add_chore`, `update_chore`, `delete_chore`. After any write that changes today's state, `_notify_entities()` pushes the update to the two HA sensor entities. Note: WS messages use `chore_type` (not `type`) to avoid collision with HA's routing field; handlers map it back to `"type"` for storage.

**Entities** — both are push-only (`_attr_should_poll = False`) and register themselves into `hass.data[DOMAIN]` so `ws_api.py` can call `update_from_today()` directly:
- `ChoreProgressSensor` (`sensor.py`) — state is `"done/total"` string, e.g. `"3/5"`
- `ChoreAllDoneSensor` (`binary_sensor.py`) — on when all scheduled chores complete

**Config flow** (`config_flow.py`) — enforces a single instance via `async_set_unique_id(DOMAIN)`. Stores only `kid_name`; all other config lives in the two stores.

**`__init__.py`** — on setup, loads both stores, registers static paths for `www/` JS files at `/kidroutine_static`, injects them as extra JS module URLs with a `?v=VERSION` query param for cache busting (version read dynamically from `manifest.json`), registers WebSocket commands, and forwards setup to `sensor` and `binary_sensor` platforms.

### JavaScript frontend (`www/`)

Vanilla custom elements (no build step) registered with `customElements.define`:
- `chore-dashboard-card` — kid-facing daily view with `ha-icon` MDI icons, gradient progress bar, celebration banner with CSS shimmer animation
- `chore-history-card` — 7-day history view using `<details>` expand/collapse rows
- `chore-admin-card` — CRUD admin panel with inline add/edit form
- `screen-time-dashboard-card` — start/stop screen-time sessions against daily/weekly limits

All cards call the HA WebSocket via `this._hass.connection.sendMessagePromise({type: "kidroutine/<command>", ...})`. Used in Lovelace as `type: custom:chore-dashboard-card` etc.

## Key data flows

1. **Page load**: card calls `kidroutine/get_today` → `DailyStateStore._build_today_response()` joins live chore definitions with today's completion state
2. **Mark done**: card calls `kidroutine/mark_done` → store saves (captures chore name into `done_names`) → `_notify_entities()` updates HA sensor states live
3. **Choice chores**: `pick_choice` records the chosen option AND marks the chore done in one operation (auto-done UX)
4. **Undo**: tapping a done row calls `mark_done(done=false)`; the chore list is always visible even when all chores are complete so undo is always accessible
5. **History**: `done_names` in each day entry means history shows correct names even after chores are deleted/renamed

## Cache busting

The JS version is read from `manifest.json` at `async_setup_entry` time and appended as `?v=X.X.X` to every `add_extra_js_url` call. **Bump `manifest.json` version on every change (Python or JS)** — this is also what makes HACS pull the update. Then restart HA.

## Adding new features

- **New WebSocket commands**: add handler in `ws_api.py`, register in `async_register_websocket_commands`, add matching `_ws()` call in the relevant card
- **New HA entities**: follow the `update_from_today` pattern — register entity in `hass.data[DOMAIN]` during platform setup, call `entity.update_from_today(today_data)` from `_notify_entities()` in `ws_api.py`
- **New store fields**: add to the default dict in `DailyStateStore._get_day()` to ensure backwards compatibility with existing stored data
