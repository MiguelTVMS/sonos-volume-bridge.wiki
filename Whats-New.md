# What changed

This wiki documents [v1.5.3](https://github.com/MiguelTVMS/sonos-volume-bridge/releases/tag/v1.5.3), the current generally available release, whose source matches `main`.

## Night Mode scheduling

**Night schedule** provides a weekly half-hour grid, rectangular drag selection, keyboard editing, explicit Save/Cancel, a tray toggle, and optional desktop notifications. It handles wake, reconnection, and time-zone changes and keeps Night Mode on during selected periods. Read [[Night schedule|Night-Schedule]], particularly the immediate effect of **Save schedule**.

Notifications follow confirmed schedule entry and exit. Saving an unchanged grid is silent. Enabling a disabled schedule during a selected period can send a start notification. The guide now explains the released behavior and exact notification labels.

## Windows and Ubuntu improvements

Windows has a dedicated schedule Status card and native app notification identity. Installer fixes cover Start menu shortcuts, desktop-shortcut avoidance, and notification-registration cleanup during uninstall.

Ubuntu has grouped Settings rows, a schedule status row, desktop notifications, and a repair for Wayland title-bar controls. Closing Settings keeps synchronization running. See [[Settings|Settings]] and [[Ubuntu|Ubuntu]].

## Downloads for each platform

The release provides five clearly named downloads: Windows x64 and ARM64 installers, an Apple Silicon macOS DMG, and Ubuntu x64 and ARM64 Debian packages. The macOS DMG replaces the ZIP and supports drag-to-Applications installation. See [[Installation|Installation]].

Windows direct downloads remain unsigned. The macOS app and disk image are signed and notarized. Store publication is separate, so store versions may lag behind GitHub.

## Speaker controls and volume synchronization

Settings and tray controls refresh from Sonos changes, with backup reads. Controls distinguish unsupported features from temporary failures. Speech enhancement supports legacy and Ultra soundbar controls. Volume sliders preserve active gestures and apply on release. See [[Speaker settings|Speaker-Settings]] and [[Volume settings|Volume-Settings]].
