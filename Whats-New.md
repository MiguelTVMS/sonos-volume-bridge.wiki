# What changed

This update brings the wiki forward from v1.3.3 through v1.5.0.

## Night Mode scheduling

A dedicated **Night schedule** page provides a weekly half-hour grid for the selected speaker, rectangular drag selection, keyboard editing, explicit Save/Cancel, a tray toggle, and optional Start/End desktop notifications. The scheduler handles wake, reconnection, and time-zone changes and keeps Night Mode on during selected periods. Read [[Night schedule|Night-Schedule]], particularly the immediate effect of **Save schedule**.

## Refreshed Settings

macOS has grouped controls and section navigation; Windows has responsive Windows 11-style cards; Linux uses system fonts and an Ubuntu accent. Sliders preserve gestures during background refreshes, preview changes, and commit on release. Volume, mute, and connection status update live. See [[Settings|Settings]].

## More reliable speaker controls

Tray controls preload asynchronously. Changes from Sonos and other controllers refresh Settings and the tray, with backup reads. Controls distinguish unsupported features from temporary failures, and off/zero values remain valid. Speech enhancement supports legacy and Ultra soundbar controls. See [[Speaker settings|Speaker-Settings]].

## First-launch settings and distribution

Ordinary settings saves no longer depend on login-item registration. Windows direct downloads remain unsigned; macOS downloads are Developer ID signed and notarized; Ubuntu has an AMD64 Debian package. Store submissions and Mac App Store packaging are opt-in release steps, so store versions may differ from GitHub.

The project also has a [website](https://svb.miguel.ms/) with stable download links and separate website privacy choices, plus a published Security Policy. Developer tooling and regression coverage have been refreshed. See [[Privacy and security|Privacy-and-Security]] and [[Testing and releases|Testing-and-Releases]].
