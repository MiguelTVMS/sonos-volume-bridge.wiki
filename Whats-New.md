# What changed

This wiki documents [v1.5.5](https://github.com/MiguelTVMS/speaker-volume-bridge/releases/tag/v1.5.5), the current generally available release.

## Volume feedback fix in v1.5.5

Repeated audio callbacks could be mistaken for a fresh user volume change and send another command to Sonos. This release retains protection for repeated and overlapping callbacks on macOS and Ubuntu, including intermediate channel-volume changes on macOS. It also avoids rewriting computer volume or mute when that property already matches the confirmed state.

No setting needs to be enabled for the fix. Two-way synchronization still applies confirmed Sonos changes to the computer, and computer-to-Sonos mode still leaves the computer in control. See [[Volume settings|Volume-Settings]] and [[Diagnostics and troubleshooting|Diagnostics-and-Troubleshooting]].

## Microsoft Store release handling

The release tooling can retry a published release's Store submission using its retained, verified package. It checks the version and both Windows architectures. These checks do not establish certification or Store availability; the Store can still offer an earlier version. See [[Testing and releases|Testing-and-Releases]].

## Features carried forward

The following features remain available in v1.5.5.

### Night Mode scheduling

**Night schedule** provides a weekly half-hour grid, rectangular drag selection, keyboard editing, explicit Save/Cancel, a tray toggle, and optional desktop notifications. It handles wake, reconnection, and time-zone changes and keeps Night Mode on during selected periods. Read [[Night schedule|Night-Schedule]], particularly the immediate effect of **Save schedule**.

Notifications follow confirmed schedule entry and exit. Saving an unchanged grid is silent. Enabling a disabled schedule during a selected period can send a start notification. The guide now explains the released behavior and exact notification labels.

### Windows and Ubuntu improvements

Windows has a dedicated schedule Status card and native app notification identity. Installer fixes cover Start menu shortcuts, desktop-shortcut avoidance, and notification-registration cleanup during uninstall.

Ubuntu has grouped Settings rows, a schedule status row, desktop notifications, and a repair for Wayland title-bar controls. Closing Settings keeps synchronization running. See [[Settings|Settings]] and [[Ubuntu|Ubuntu]].

### Downloads for each platform

The release provides five clearly named downloads: Windows x64 and ARM64 installers, an Apple Silicon macOS DMG, and Ubuntu x64 and ARM64 Debian packages. The macOS DMG replaces the ZIP and supports drag-to-Applications installation. See [[Installation|Installation]].

Windows direct downloads remain unsigned. The macOS app and disk image are signed and notarized. Store publication is separate, so store versions may lag behind GitHub.

### Speaker controls and volume synchronization

Settings and tray controls refresh from Sonos changes, with backup reads. Controls distinguish unsupported features from temporary failures. Speech enhancement supports legacy and Ultra soundbar controls. Volume sliders preserve active gestures and apply on release. See [[Speaker settings|Speaker-Settings]] and [[Volume settings|Volume-Settings]].
