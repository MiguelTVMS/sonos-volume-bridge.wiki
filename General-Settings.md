# General settings

## Start at login

Starts Sonos Volume Bridge automatically after you sign in.

Turn this on after the selected speaker and audio output work reliably. On Windows, uninstalling the application removes its startup entry unless the installer is performing an in-place update.

## Keep checking if updates are missed

Keeps a conservative polling recovery path available when normal Sonos event notifications are unavailable or stale. This setting is enabled by default.

Leave it on for normal use. Turn it off only when diagnosing network behavior or when a maintainer specifically requests that test. Without fallback polling, a network that blocks callback notifications can take longer to reflect external Sonos changes.

When fallback polling is active, the app can still show **Connected** because synchronization remains operational through the recovery path.
