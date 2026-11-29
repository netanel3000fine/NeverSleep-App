# 🌙 Never Sleep — v21.7.0

> **Release date:** November 29, 2026  
> **Platform:** Windows 10 / 11 (x64)  
> **App size:** ~8 MB

---

## 🚀 What's New in v21.7.0

### 🛡️ Screen Darken — Reliability Overhaul
- **Grace-window protection**: After the screen darkens, mouse/other events within 1.5 seconds no longer prematurely dismiss the overlay — only keyboard input can break through, preventing phantom-wakes from cursor jitter or Window focus events.
- **Pre-completion activity filter**: Input timestamps that predate the darken start are now ignored, eliminating stale-event wakes.
- **Accurate input attribution**: `GetLastInputInfo` activity that rdev didn't capture is now labeled `"other"` instead of silently inheriting the last mouse/keyboard tag.
- **`clearActiveDarken()` helper**: All overlay-dismiss paths now go through a single function that logs elapsed time, the wake source, and the darken method, making future debugging much easier.
- **Pre-darken activity check**: Right before displaying the overlay, the app re-queries the latest activity timestamp; if new input arrived during setup, the darken is cancelled before the user ever sees it.
- **Darken-soon notification**: A system notification now warns the user N seconds before the screen darkens ("Screen Darkening Soon"), with i18n support for English, Hebrew, and Russian.

### 🖥️ Screen Overlay — Smarter Mouse Detection
- **Zero-pixel move filter**: Synthetic `mousemove` events with 0px delta (e.g., from window show / toast focus) are now silently ignored, preventing false overlay dismissals.
- **Accumulated-movement decay**: Mouse movement accumulation now resets after 400ms of inactivity, so a slow drift doesn't build up over time and trigger an unintended wake.
- **Enhanced debug logging**: Every overlay-dismiss event now logs the specific input detail (button number, delta, accumulated pixels), making support triage much faster.

### 🗂️ Tray Window — Slim Mode & Dynamic Width
- **Slim tray mode**: When "Show quick toggles in tray" is OFF, the tray flyout now shrinks to 260px wide, hides the uptime counter and settings button, and tightens padding — a minimal, distraction-free flyout.
- **Dynamic width support**: `resize_tray_window` now accepts an optional `width` parameter; the tray repositions itself correctly on the X axis when its width changes (clamped to screen bounds).
- **Darken settings gear button**: A ⚙️ icon now appears next to the Darken section header; clicking it closes the tray and opens Settings directly to the Darken section.
- **Darken section always visible**: The Darken section header with its status dot and settings gear is now always visible in the tray, even when quick toggles are OFF — only the method-selector dropdown hides.

### 🎨 UI Refinements
- **Liquid Glass switch thumb**: The toggle switch thumb position is now driven by a CSS custom property (`--lg-switch-travel`), making animation distances consistent across all screen scales.
- **Fullscreen icon redesigned**: The fullscreen/expand icon in the main window header is now a stroked open-corner design instead of a filled shape, matching modern UI conventions.
- **Cleaning Mode emoji fix**: The tray's Cleaning Mode button now shows the correct ⌨️ keyboard emoji instead of 🧹.
- **Status dot → Black Hole icon**: In Liquid Glass mode, the status dot now shows the animated black-hole mark when the screen is darkened, replacing the plain colored dot.
- **Settings window height**: Non–Liquid Glass themes now use 520px (down from 540px), tightening vertical spacing.

### ⏰ Settings — Clock Dial & Lock Screen
- **Click-on-ring-only pin placement**: New lock-screen time pins can now only be placed by clicking directly on the clock ring (radius 58–86px from center), not anywhere inside the dial area — prevents accidental pin creation.
- **Lock PC toggle scoping**: The "Lock PC when done" toggle row is now only visible in Session Timer (countdown) mode, not in Lock Screen scheduler mode where it doesn't apply.
- **Faster section animation**: Settings section transitions reduced from 800ms to 400ms for snappier navigation.
- **Clock cursor**: The lock-screen clock dial cursor changed from `crosshair` to `default`, removing the misleading precision cursor.

### 🦀 Rust Backend
- **Mouse-move deduplication**: The `rdev` listener now tracks the last cursor position and silently drops 0px-delta synthetic mouse moves, reducing unnecessary mutex locks and CPU overhead.
- **Tray flyout X-positioning**: The tray flyout now reads its actual `outer_size().width` instead of hard-coding 320px, ensuring correct placement for both standard and slim modes.
- **`close_screen_overlay` attribution**: The overlay-close command now preserves recent input attribution (within 2 seconds) instead of overwriting it with `"mouse"`, and falls back to `"other"` for stale timestamps.

### 🌐 Localization
- New strings added for all three languages (EN, HE, RU):
  - `notify_darken_title` / `notify_darken_body` — darken-soon notification
  - `tray_open_darken_settings` — gear button tooltip

---

## 🐛 Summary of Changes & Fixes

| Component | Improvement / Fix |
|---|---|
| **Darken Grace Window** | 1.5s post-darken grace period blocks mouse/other wakes; only keyboard breaks through |
| **Darken Pre-completion Filter** | Input timestamps before darken start are ignored |
| **Darken Input Attribution** | GetLastInputInfo events now labeled "other" instead of inheriting stale type |
| **Darken Pre-check** | Re-queries activity right before displaying overlay; cancels if new input arrived |
| **Darken-soon Notification** | System notification warns user before screen darkens (EN/HE/RU) |
| **Overlay Zero-px Filter** | Synthetic 0px mouse moves no longer dismiss the overlay |
| **Overlay Move Decay** | Accumulated movement resets after 400ms idle; prevents slow-drift false wakes |
| **Overlay Debug Logging** | Every dismiss event logs specific input detail (button, delta, accumulated px) |
| **Tray Slim Mode** | 260px-wide minimal tray when quick toggles are off |
| **Tray Dynamic Width** | resize_tray_window accepts width; correct X-axis repositioning |
| **Tray Darken Gear** | ⚙️ button opens Settings → Darken section directly from tray |
| **LG Switch Thumb** | CSS custom property `--lg-switch-travel` for consistent toggle animation |
| **Fullscreen Icon** | Stroked open-corner design replaces filled shape |
| **Cleaning Mode Emoji** | ⌨️ keyboard emoji replaces 🧹 broom in tray |
| **Status Dot → Black Hole** | Animated black-hole icon in LG mode when darkened |
| **Settings Height** | Non-LG themes: 520px (was 540px) |
| **Clock Dial Pin Placement** | Click-on-ring-only (radius 58–86px); prevents accidental pins |
| **Lock PC Toggle Scope** | Only shown in countdown mode, hidden in lock-screen scheduler |
| **Settings Section Speed** | 800ms → 400ms transition animation |
| **Rust Mouse Dedup** | Drops 0px-delta synthetic mouse moves in rdev listener |
| **Rust Tray X-Position** | Uses actual window width instead of hard-coded 320px |
| **Rust Overlay Attribution** | Preserves recent input type (2s window); falls back to "other" |
| **i18n Darken Strings** | 3 new strings in EN, HE, RU for darken notification + settings link |
