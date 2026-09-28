# Updating and uninstalling

## Update only to full releases

This wiki follows generally available releases only. For normal use, install the version returned by the [latest full release link](https://github.com/MiguelTVMS/speaker-volume-bridge/releases/latest). v1.5.5 includes the volume feedback fix and Night scheduling. Check **About** after updating to confirm the installed version.

## Windows direct-download updates

Download and run the newer full-release installer. A newer version is installed in place and preserves application data and shortcuts.

The normal graphical installer keeps the desktop clear. It uses a Start menu shortcut and does not offer a desktop shortcut by default.

## Windows uninstall

Uninstall Speaker Volume Bridge from Windows Settings or its uninstaller. The uninstaller can delete application data when that option is selected. If application data is retained, a later installation can reuse the saved configuration.

Uninstalling also removes the normal startup entry and app notification registration. In-place upgrades preserve notification registration for the installed app.

## macOS direct-download updates

Quit the current app, download and open the newest full-release DMG, and drag the app into Applications to replace the existing copy. Eject the disk image afterward. Per-user settings normally remain outside the application bundle.

## Ubuntu updates and uninstall

Download the newer full-release Debian package and install it over the current version with Ubuntu's software installer or:

```sh
sudo apt install ./speaker-volume-bridge-linux-x64.deb
```

For ARM64, use `speaker-volume-bridge-linux-arm64.deb` instead.

Remove the application through Ubuntu's software manager or package manager. Removing the package normally leaves per-user configuration in place. Delete that application data separately only when you intentionally want a clean setup.

## Store updates

Use the store that installed the app to check for updates. GitHub publication and Store certification are separate, so a store installation may remain on an earlier version after v1.5.5 becomes available as a direct download.

## Switching distribution channels

Direct-download and store editions can be separate applications with separate data. Before installing a Mac App Store edition, remove the direct-download edition. Settings are not migrated automatically, so select the speaker and audio preferences again.

After any channel change, verify the selected speaker, selected output, highest speaker volume, and two-way synchronization before normal use.
