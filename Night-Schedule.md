# Night schedule

Available in [v1.5.0](https://github.com/MiguelTVMS/sonos-volume-bridge/releases/tag/v1.5.0).

Use **Night schedule** in Settings to turn Night Mode on automatically during selected weekly periods. It controls the same speaker feature labeled **Night sound** on the Speaker page.

## Set up quiet hours

1. Select a compatible Sonos speaker under **Devices**.
2. Open **Night schedule**.
3. Select the half-hour blocks when Night Mode should stay on.
4. Choose **Save schedule**. This saves the grid and applies its current block immediately.
5. Turn on **Enable schedule** for recurring operation.
6. Optionally choose **Notify when schedule starts or ends**.

The default is an empty grid, scheduling off, and notifications set to **Never**. One global schedule follows the selected speaker. Switching speakers applies that schedule to the new selection without changing the previous speaker. Unavailable or unsupported speakers pause scheduling and preserve the grid.

## Edit the week

The grid has Monday–Sunday rows and 48 half-hour cells per day. Hover a cell to see its exact interval. Times follow the computer's time zone and regional clock format.

- Click a cell or use Space to toggle it. Arrow keys move between cells.
- Drag from an empty cell to select a rectangle across times and days. Drag from a selected cell to clear a rectangle.
- Moving back during a drag shrinks the rectangle and restores cells outside it.
- **Clear all** clears the draft. It takes effect only after saving.
- **Cancel** restores the saved grid.
- Background refreshes and speaker selection changes preserve unsaved drafts.

For a period crossing midnight, select the late-evening cells on one day and the early-morning cells on the next. Adjacent selected blocks form one continuous period, including across midnight and Sunday into Monday.

## Saving and enabling are different

**Save schedule** always applies the current saved block once: Night Mode on inside a selected block, off outside. This works even with recurring scheduling disabled and can be repeated without editing the grid.

**Enable schedule** saves immediately and starts recurring operation using the saved grid. The notification preference also saves immediately; neither replaces **Save schedule** for draft grid edits.

While enabled:

- Inside selected periods, Night Mode stays on. Settings and the tray block manual off, and external off changes are corrected.
- Leaving a selected period turns Night Mode off once.
- Outside selected periods, manual changes remain effective until the next applicable schedule action.

Disable scheduling before turning Night sound off during a selected period. **Disabling scheduling alone leaves the speaker's current Night Mode state unchanged.**

The tray's checked **Night schedule** item toggles recurring scheduling. Edit the grid through Settings.

## Notifications

| Choice | Notification |
| --- | --- |
| Never | None; the default |
| On Start | When a scheduled period starts |
| On End | When a scheduled period ends |
| Both | At both boundaries |

Notifications require a confirmed speaker state. Adjacent selected cells do not create repeated notifications. Startup, wake, reconnection, selection changes, manual changes, and enforcement corrections are silent.

**Save schedule** also tests the matching notification direction: an on block counts as Start, and an off block counts as End. Choose **Both** to test either result. Each confirmed save can repeat the test without changing the grid.

Allow Sonos Volume Bridge notifications in system settings when requested. Focus, Do Not Disturb, or desktop notification settings can suppress delivery. Scheduling and volume synchronization continue even when notifications are blocked.

## Sleep, travel, and interruptions

The app must be running for scheduling to act. Closing Settings keeps it running; quitting stops scheduling. After startup, wake, reconnection, speaker selection, schedule enabling, or clock/time-zone changes, it reconciles the current expected state without replaying missed transitions. Daylight-saving changes follow local civil time: skipped boundary times move to the first valid instant, and repeated times use the first occurrence.

Scheduling runs independently of computer audio availability and **Keep checking if updates are missed**. A missing local output can affect volume synchronization while the schedule still works with a reachable compatible speaker.

See [[Speaker settings|Speaker-Settings]] and [[Diagnostics and troubleshooting|Diagnostics-and-Troubleshooting]].
