# Architecture

Tauri 2 app: a Rust core that samples Windows, runs a tracking state machine and owns a SQLite database, plus a React frontend in WebView2 for two windows (dashboard and widget).

```
 Win32 (foreground, idle, lock, fullscreen)
        │ every 1 s
        ▼
 tracker thread ──► Engine (pure state machine) ──► Actions ──► SQLite
        │                                                     ▲
        └─ emits "tracker://state" on change                  │
                         ▼                                    │
   React: Dashboard · Analytics · Settings · Widget ── invoke ┘
```

## Rust core (`src-tauri/src`)

| Module | Responsibility |
|---|---|
| `lib.rs` | App setup: single instance, autostart, DB open + recovery, tracker thread, tray, widget, commands, clean shutdown. |
| `tracker/engine.rs` | Pure state machine, no I/O, fully unit-tested. |
| `tracker/win.rs` | Win32 sampling: exe path + description, idle, lock, fullscreen. Never reads window titles. |
| `tracker/mod.rs` | 1 s loop: sample → engine → write actions; publishes a snapshot. |
| `db.rs` | Migrations, queries, interval clipping, range deletion. |
| `stats.rs` | Day summary, hourly buckets, timeline merge, range analytics. |
| `icons.rs` | Executable icon → PNG, cached in the database. |
| `categories.rs` | Default category from executable name. |
| `settings.rs` | Settings, consent, exclusions, categories, deletion. |
| `tray.rs` / `widget.rs` | Tray menu; widget window lifecycle and fullscreen hiding. |

## Tracking rules
- An app switch closes the old session and opens the new one at the same instant, so sessions never overlap.
- Idle ≥ threshold closes the session at `now - idle_ms`.
- A tick gap over 15 s or the clock going backwards (sleep, hibernate) closes at the last tick.
- Locked, paused, excluded or no foreground app closes at `now`.
- Checkpoint every 30 s, so a crash loses at most 30 s.

## Data model
- `applications`: one row per executable, display name, path, category, excluded flag, cached icon.
- `activity_sessions`: `started_at` / `ended_at` in UTC milliseconds.
- `projects`: reserved (no UI yet).
- `settings`: key/value.

Times are stored in UTC; the frontend passes local-midnight bounds so DST days and time zones are handled.

## Frontend (`src`)
- `main.tsx` picks `Widget` or `App` by window label.
- `App.tsx`: consent gate, then Dashboard / Analytics (lazy-loaded) / Settings.
- `lib/api.ts`: typed wrappers for Tauri commands and events.

Full detail: [ARCHITECTURE.md](https://github.com/goprocker/Dayframe/blob/main/ARCHITECTURE.md).
