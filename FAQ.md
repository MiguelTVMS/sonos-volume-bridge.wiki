# Frequently asked questions

## Does the app send my computer audio to Sonos?

No. It synchronizes volume and optional mute state. It does not capture, stream, redirect, or modify audio.

## Does it need a Sonos cloud account?

No. Control is local between the computer and speaker.

## Does closing Settings stop synchronization?

No. Closing Settings hides the window. Use **Quit** from the tray or menu-bar menu to stop the app.

## Can it control several speakers?

It controls one selected Sonos device. For a group, create the group in the Sonos app and select its coordinator in Volume Bridge. Reliable group and stereo-pair control is tracked in [issue #86](https://github.com/MiguelTVMS/speaker-volume-bridge/issues/86).

## Why did my computer volume change when the app connected?

Two-way synchronization is enabled by default. On the first confirmed connection, Sonos state is applied to the computer. Disable two-way synchronization to make the direction computer to Sonos only.

## Does v1.5.5 fix volume feedback?

Yes. It fixes repeated and overlapping callbacks from the app's own audio writes being treated as new user changes on macOS and Ubuntu, and skips unchanged local volume and mute writes. The fix works automatically. If volume still moves unexpectedly, follow [[Diagnostics and troubleshooting|Diagnostics-and-Troubleshooting]].

## Why is a Speaker control gray?

Read the message beside the control: **Not supported by this speaker** means support is absent; **Temporarily unavailable** means the read failed or was inconclusive. Refresh after reconnecting. An off switch or zero tone value does not mean unsupported.

## Why does Connected appear during polling fallback?

Polling fallback is a working recovery mode used when normal event delivery is unavailable or stale. The bridge can continue synchronization, so the user-facing state remains Connected.

## Why does Windows show SmartScreen?

The v1.5.5 direct-download Windows installer is not digitally signed. Install it only from the project's official full-release page.

## What does Ubuntu require?

The v1.5.5 Ubuntu x64 (AMD64) and ARM64 packages require PulseAudio or PipeWire's PulseAudio compatibility service and the `pactl` command supplied by `pulseaudio-utils`. See the [[Ubuntu guide|Ubuntu]].

## Can I keep the computer source volume at 100%?

Not as a separate mode in v1.5.5. The design question is tracked in [issue #74](https://github.com/MiguelTVMS/speaker-volume-bridge/issues/74).

## Can Night Mode turn on automatically?

Yes. Open [[Night schedule|Night-Schedule]], select weekly half-hour blocks, save, and enable the schedule. One global schedule follows the speaker selected under Devices.

## Why can I not turn Night sound off?

An enabled schedule keeps it on during selected periods. Disable **Night schedule** first, then turn Night sound off. Disabling scheduling alone does not change the speaker.

## Why did Save schedule change Night sound with scheduling disabled?

Saving explicitly applies the current block once: on inside a selected block, off outside. **Enable schedule** controls recurring operation.

## Must the app stay running for the schedule?

Yes. The schedule runs on the computer. Closing Settings leaves it running; quitting the app stops it. After sleep or an interruption, the app applies the current expected state without replaying missed transitions.
