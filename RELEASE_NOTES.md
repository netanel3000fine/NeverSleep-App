# 🌙 Never Sleep — v21.7.6

> **Release date:** December 11, 2026  
> **Platform:** Windows 10 / 11 (x64)  
> **App size:** ~8 MB

---

## 🚀 What's New in v21.7.6

### 🪟 Match Windows — Theme, Accent & Live Sync
- **New Match Windows swatch**: Added a split-preview **Match Windows** circle with a 4-pane Windows logo next to the White Mode swatch in **Settings → Appearance → Theme Color**, showing a live preview of your current Windows Light/Dark mode and Accent color.
- **Syncs both Windows App Mode & Accent Color**: When enabled, Never Sleep automatically follows Windows' **Default app mode** (`AppsUseLightTheme` → Dark/Light surfaces) and **Windows Accent Color** (`DWM\AccentColor`) across the **Main window**, **Settings window**, **Tray flyout**, and **window borders**.
- **Real-time live updates**: A lightweight Rust background watcher detects Windows Dark/Light and Accent color changes immediately while Never Sleep is running, updating all windows and DWM borders live without needing a restart.
- **Active edge badge (`✓`) & toggle**: When Match Windows is active, a small green `✓` badge appears on the bottom-right edge of the Windows swatch. Clicking the swatch toggles Match Windows ON/OFF; clicking the White Mode swatch also exits Match Windows.

### 🎨 Dual-Layer Windows Background + Custom Foreground Accent
- **Windows accent on surfaces + manual color on controls**: While Match Windows is active, clicking any color swatch (e.g. Orange, Red, Blue) keeps Match Windows active and moves Windows' Accent Color onto the **Main**, **Settings**, and **Tray** window & card surface backgrounds (blended cleanly for both Dark and Light Windows modes), while your chosen color styles the **foreground toggles, active pills, icons, and borders**.
- **All 3 themes supported**: Works across **Classic**, **Liquid Glass** (including React `GlassContent` optical backdrop tinting), and **Coffee** (Dark & Light).
- **Quick reset**: Clicking the already-selected manual color swatch again clears the foreground override and moves Windows' Accent Color back to the foreground.

### 🌐 Localization
- Added `"match_windows"` translations for **English**, **Hebrew**, and **Russian**.

---

## 🐛 Summary of Changes & Fixes

| Component | Improvement / Fix |
|---|---|
| **Windows Theme Reader** | Reads `AppsUseLightTheme` and `DWM\AccentColor` (with Explorer/Colorization fallbacks) in Rust (`get_windows_theme`) |
| **Live Theme Watcher** | Emits `windows-theme-changed` and updates `settings.json`, DWM borders, and `settings-updated` automatically |
| **Match Windows Swatch** | Split Light/Dark + Accent preview button with 4-pane Windows icon and active edge `✓` badge |
| **Dual-Layer Color Mode** | Picking a swatch while Match Windows is active moves Windows Accent to surface backgrounds and applies the swatch to foreground controls |
| **Liquid Glass Backdrop** | `LiquidGlassApp` supports `winBgAccent` optical backdrop tinting for Dark & Light modes |
| **Main & Tray Live Sync** | Both Main (`index.html`) and Tray (`tray.html`) update surfaces, borders, and beak styling in real time |
| **i18n Translations** | Added `match_windows` tooltip string across EN, HE, and RU |
