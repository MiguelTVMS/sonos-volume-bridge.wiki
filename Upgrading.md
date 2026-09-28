# Upgrading to Speaker Volume Bridge

Formerly Sonos Volume Bridge. SVB and svb.miguel.ms stay unchanged. The rebrand keeps the same Store products, saved settings and Sonos support.

Quit the old app from its menu bar or system tray before updating. If it remains running, Settings shows a persistent warning and the renamed app pauses synchronization and scheduled speaker changes. A local notification appears once per conflict when permitted. Quit the old app, then select **Check again** or wait for the next check. The app never closes or uninstalls the old version automatically.

On macOS direct downloads, replace the old app bundle with Speaker Volume Bridge.app and retain application data. Check Start at login after replacement. On Windows, update the existing installation or Store product; do not create a second installation. On Ubuntu, the speaker-volume-bridge package replaces the old package and retains the old command as a compatibility link.

If process inspection is unavailable, quit the old app manually. The app does not claim that an unavailable check proves absence. A confirmed conflict stays paused until a successful check confirms that the old process exited. Previously stopped synchronization stays stopped after recovery.

See the [complete upgrade guide](https://svb.miguel.ms/upgrade.html). These instructions are staged for the next release; publication follows signed package and upgrade verification.
