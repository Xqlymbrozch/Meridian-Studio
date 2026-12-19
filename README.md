# Meridian Studio

**Precision Desktop Clock, Focus Timer & Procedural Style Forge for Windows 11**

![Platform](https://img.shields.io/badge/Platform-Windows%2011%20(x64)-0078D4?style=flat-square&logo=windows11&logoColor=white)
![Version](https://img.shields.io/badge/Version-2026.19.12.1-00F0FF?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-.NET%20Framework%204.8%2B-512BD4?style=flat-square)
![Author](https://img.shields.io/badge/Creator-Xqlymbrozch-6366F1?style=flat-square)

---

## Overview

**Meridian Studio** is a native, hardware-accelerated desktop timepiece and timer platform for Windows 11. Engineered to replace resource-heavy widget frameworks and limited single-theme clocks, Meridian renders directly onto the desktop wallpaper layer using 32-bit per-pixel alpha blending (`UpdateLayeredWindow`).

Whether you need a massive typography clock for a clean desktop setup, a Pomodoro focus timer, or a live hardware telemetry HUD, Meridian delivers crisp visuals with zero jagged borders and near-zero idle CPU usage.

---

## Key Features

### True Per-Pixel Layered Transparency
Unlike standard borderless windows that exhibit clipping artifacts or black rectangular backing, Meridian uses native Win32 layered alpha composition (`ULW_ALPHA`). The clock blends smoothly against any dark, light, or dynamic wallpaper.

### 16 Handcrafted Visual Presets
Includes an extensive catalog of out-of-the-box designs:
- **Fluent Edge Prism:** Dimensional gradient card inspired by modern Microsoft design systems.
- **Minimalist Air Display:** Floating typography with zero background clutter.
- **Classic Fliqlo Flip:** Split-card retro mechanical flip clock.
- **Aurora Mint Pill:** Rounded capsule with dual-tone gradient accents.
- **Neon Pulse Ring:** Circular gauge with sweeping real-time second indicators.
- **Swiss Luxury Analog:** High-contrast watch face with minute chapter ring and smooth hands.
- **Vertical Lockscreen Stack:** Bold oversized split-hour/minute layout.
- **Triple Orbital Chrono:** Three concentric arcs tracking seconds, minutes, and hours.
- **Cyber Telemetry HUD:** Monospaced clock paired with real-time CPU and RAM utilization.
- **Matrix Terminal:** Terminal display with hexadecimal time and Unix epoch timestamps.
- **Editorial Gold Serif:** Magazine-grade serif layout with divider rules.
- **Segmented Digital Pro, Sunset Horizon, Arctic Light, and more.**

### Infinite Style Forge
Clicking **Generate New Style** dynamically synthesizes unique timepieces on the fly, randomizing harmonious color palettes, typography scales, backplate curves, neon glows, and layouts. Any generated design can be saved directly into your personal **My Styles** gallery.

### Multi-Mode Operation
- **Live Clock:** 12-hour or 24-hour format with optional second precision and date strings.
- **Focus Countdown Timer:** Configurable interval timer (default 25:00 Pomodoro) with audio and visual notification triggers upon completion.
- **Stopwatch:** Clean elapsed-time tracking directly on your desktop.

### Persistent Desktop Integration
- **Auto-Boot Recovery:** Automatically initializes and restores your active style, scale, position, and timer state when Windows boots.
- **Click-Through Mode:** Enable to allow mouse clicks to pass straight through the clock to underlying desktop icons and shortcuts.
- **Always-on-Top Toggle:** Float over active games and full-screen windows or pin to the wallpaper layer.
- **Single-File Setup:** Self-contained installer (`MeridianSetup.exe`) that registers cleanly in Windows 11 **Installed Apps** with full uninstallation support.

---

## Visual Architecture

```
Meridian Ecosystem
├── MeridianSetup.exe          (Self-extracting single-file installer)
│     ├── Embeds Meridian.exe binary payload
│     ├── Installs to %LOCALAPPDATA%\Meridian\
│     ├── Registers Windows Startup (HKCU\...\Run)
│     └── Registers Windows 11 Apps & Features uninstaller
│
├── Meridian Studio (Management GUI)
│     ├── 16 Flagship Style Catalog
│     ├── Style Forge (Procedural Style Generator)
│     ├── Live Render Preview Canvas
│     ├── Custom Color & Gradient Pickers
│     ├── Focus Timer & Stopwatch Controls
│     └── System Tray Daemon (Quick Actions & Persistence)
│
└── Desktop Overlay (32-bit ARGB Layered Window)
      ├── Win32 UpdateLayeredWindow
      ├── GDI+ Subpixel Anti-Aliased Graphics
      └── Hardware Telemetry Hooks (CPU & RAM)
```

---

## Installation

1. Download **`MeridianSetup.exe`** from the [Releases](https://github.com/Xqlymbrozch) section.
2. Run `MeridianSetup.exe`.
3. Choose your configuration preferences (Windows Startup, Desktop Shortcut, Start Menu Entry) and click **Install**.
4. Once installation completes, click **Finish & Open Studio** to choose or generate your clock design.

---

## Controls & Usage

| Action | Control |
| :--- | :--- |
| **Move Clock** | Click and drag anywhere on the clock body (when Click-Through is disabled). |
| **Center on Screen** | Double-click the clock overlay or double-click the System Tray icon. |
| **Open Studio** | Right-click the clock or right-click the System Tray icon -> **Open Meridian Studio**. |
| **Generate Style** | Click the **Generate New Style** button inside the Studio header or tray menu. |
| **Save Generated Style** | Click **+ Save Current Style to Gallery** to store custom designs in `custom_styles.cfg`. |
| **Start Focus Timer** | Navigate to the **Timer & Stopwatch** tab, set minutes, and click **Start Countdown**. |

---

## Versioning & Author

- **Creator:** `Xqlymbrozch`
- **Release:** `2026.19.12.1`
- **Build Date:** December 19, 2026

Version identifier format follows the date-based standard: `YYYY.DD.MM.REVISION`.

---

## License

Copyright © 2026 **Xqlymbrozch**. All rights reserved.  
Permission is hereby granted to use, distribute, and execute the official binaries for personal and commercial desktop environments without modification.
