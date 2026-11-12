# Troubleshooting

**`npm run tauri dev` fails with "Port 1420 is already in use".**
An old Vite dev server is still running. Stop it in PowerShell:

```powershell
Get-NetTCPConnection -LocalPort 1420 -State Listen | % { Stop-Process -Id $_.OwningProcess }
```

Or keep it and run only the Rust app: `cd src-tauri && cargo run --no-default-features`.

**Launching does nothing.** Dayframe is single-instance: a second launch focuses the running one. Check the tray.

**An app shows as "Protected application".** Elevated or protected processes cannot be inspected.

**The widget disappeared.** It hides while a fullscreen app is focused. Borderless windows that exactly cover a monitor also count as fullscreen.

## Known limitations
- Windows only.
- Sleep/resume is detected from gaps between tracker ticks, not power broadcast messages.
- Lock is detected by checking the input desktop, not WTS session notifications.
- Projects exist in the database schema but have no UI yet.
