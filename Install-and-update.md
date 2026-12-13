# Install and update

## Install

1. Download **`SnapMark-Setup-<version>.exe`** from the [latest release](https://github.com/mneyshtadt-stack/SnapMark/releases/latest).
2. Run it. SnapMark installs for your user account only, so no admin rights are needed.

Requires Windows 10 or 11, 64-bit.

**SmartScreen warning.** The installer is not code-signed yet, so Windows may show "Windows protected your PC". Click **More info › Run anyway**. Every release is built from this repository by [GitHub Actions](https://github.com/mneyshtadt-stack/SnapMark/actions/workflows/release.yml), so you can check what went into it.

After installing you get:

- **SnapMark** in the Start menu and the tray (the capture app).
- **SnapForge** with its own Start menu entry, desktop shortcut and tray icon (the editor).
- The floating widget, a small bar at the edge of the screen with capture buttons.

Tip: open Start, right-click **SnapMark** and choose **Pin to taskbar**.

## Start with Windows

**Settings › General › Start SnapMark when I sign in** is on by default. Since 2.15.2 SnapMark starts from its own sign-in task (Task Scheduler, named `SnapMark - <your user name>`), so a slow app in the Windows startup list can't hold it back.

## Updates

SnapMark checks GitHub for a new version once at start. When one is out, you are offered **Update now** (also in **Settings › About** and the tray menu).

- Most updates are **quick updates**: only the changed program code is downloaded (about 1 MB), checked, swapped in, and SnapMark restarts.
- When an update needs a new Electron runtime or installer, the full installer (about 120 MB) is downloaded and run silently instead.

Your settings, captures and projects are kept.

The version shown in **Settings › About** is the one running. Windows' **Installed apps** list shows the same version from 2.15.3 on.

## Uninstall

Windows **Settings › Apps › Installed apps › SnapMark › Uninstall**. This removes the app, its shortcuts and its sign-in task. Your captures in `Pictures\SnapMark` are not deleted.
