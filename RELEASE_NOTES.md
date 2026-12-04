# 🌙 Never Sleep — v21.7.5

> **Release date:** December 4, 2026  
> **Platform:** Windows 10 / 11 (x64)  
> **App size:** ~8 MB

---

## 🚀 What's New in v21.7.5

### 🪟 Windows Session & Multi-User Reliability
- **Per-session single-instance lock**: Switched the Windows single-instance mutex from `Global\` to `Local\`, so multiple Windows user accounts (e.g., Fast User Switching) can run Never Sleep independently without blocking one another.
- **Second-instance restore**: Launching Never Sleep while it is already running in the same user session now signals the active instance (`Local\NeverSleepRestoreEvent`) to bring its main window to the foreground and refresh its tray icon instead of silently exiting.
- **Clean restart handle cleanup**: App restarts now release the restore event handle cleanly alongside the single-instance mutex before relaunching.

### 🗂️ System Tray Icon Auto-Recovery
- **Workstation unlock recovery**: After unlocking Windows or returning from Fast User Switching, Never Sleep automatically waits 1.5 seconds for Windows Explorer to settle and rebuilds the system tray icon so it never goes missing.
- **Custom icon preservation**: `refresh_system_tray()` destroys and re-registers the tray icon while preserving your selected custom `appIcon` from `settings.json`, serialized with a lock to prevent race conditions.

---

## 🐛 Summary of Changes & Fixes

| Component | Improvement / Fix |
|---|---|
| **Single-Instance Mutex** | Changed from `Global\` to `Local\` mutex for per-session isolation across Windows user accounts |
| **Second-Instance Launch** | Signals `Local\NeverSleepRestoreEvent` to restore the main window and refresh the tray icon |
| **Tray Unlock Recovery** | Automatically refreshes the system tray icon 1.5s after workstation unlock or user switch |
| **Tray Refresh Safety** | Added `refresh_system_tray()` with mutex serialization and saved `appIcon` restoration |
| **Restart Handle Cleanup** | Closes `RESTORE_EVENT_HANDLE` cleanly on app restart before relaunching |
