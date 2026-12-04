# Z13 Tablet Kit — Linux Tablet Mode for the ASUS ROG Flow Z13

<div align="center">

[![Device](https://img.shields.io/badge/device-ROG%20Flow%20Z13%20GZ302-red)](#requirements)
[![Desktop](https://img.shields.io/badge/desktop-KDE%20Plasma%206%20%2F%20Wayland-1d99f3)](#requirements)
[![Distro](https://img.shields.io/badge/tested%20on-Arch%20%2F%20CachyOS-1793d1)](#quick-start)
[![AUR](https://img.shields.io/aur/version/z13-tablet-kit)](https://aur.archlinux.org/packages/z13-tablet-kit)
[![Tests](https://img.shields.io/badge/tests-offline%2C%20no%20hardware-brightgreen)](docs/INSTALL.md#verify)

[Quick start](#quick-start) |
[Posture model](#posture-model) |
[Features](#features) |
[Requirements](#requirements) |
[Docs](#docs)

</div>

<img src="docs/z13gui-plus-tablet-kit.png" align="right" width="300"
     alt="Z13GUI+ Tablet Kit card in desktop posture: posture, health and keyboard folio status, toggles for disabling the touchscreen on desktop, two-finger hold context menu and keeping scale across postures, plus scroll sensitivity and speed sliders.">

On the 2025 ASUS ROG Flow Z13 (GZ302), firmware advertises `SW_TABLET_MODE` over WMI without emitting events, so KDE Plasma 6 on Wayland stays stuck in desktop behavior. Plasma skips auto-rotate, opens the on-screen keyboard while the folio is attached, and lets a faulty folio touchpad move the cursor on its own.

`z13-tablet-kit` watches dock, folio, and display hotplug events to switch between docked, laptop, and tablet postures with no kernel patches. Each posture change updates the touchscreen, display scale, rotation gate, and on-screen keyboard together.

<br clear="right">

> [!TIP]
> **⭐ Star this repo on GitHub** if it saves you setup time on a Flow Z13, so other GZ302 Linux users can find it: [aic0d3r/z13-tablet-kit](https://github.com/aic0d3r/z13-tablet-kit).

## Quick start

Run these commands as your normal user on Arch or CachyOS after stopping any other Z13 hardware daemon:

```bash
paru -S z13-tablet-kit iio-sensor-proxy   # pulls in z13ctl-plus-bin; optional: z13gui-plus-bin
systemctl --user enable --now z13ctl-plus.socket z13ctl-plus.service
systemctl --user enable --now z13-tablet-switch.service z13-touch-scroll.service
```

Enable Plasma's rotation gate once via **Quick Settings > Auto-rotate > right-click > "Rotate only in tablet mode"**, then reboot or re-attach the folio so the touchpad udev rule takes effect. For other distros, source installs, verification, or removal, read [Install from source](docs/INSTALL.md).

## Posture model

Priority runs `desktop > laptop > tablet`.

| Posture | Trigger | Touch | Tablet mode | Auto-rotate | Virtual keyboard |
|---|---|---|---|---|---|
| **desktop** | Dock hub `0b05:1ac1` or external display | off (default) | off | off | off |
| **laptop** | Folio `0b05:1a30`, no dock | on (default) | off | off | off |
| **tablet** | Neither attached | on | on | on | on |

If this fixes tablet mode on your Z13, [star the repo on GitHub](https://github.com/aic0d3r/z13-tablet-kit) or [sponsor the work](https://github.com/sponsors/aic0d3r).

## Features

| Feature | Behavior | Status / control |
|---|---|---|
| Virtual tablet switch | Emits `SW_TABLET_MODE` only in tablet posture | Default |
| On-screen keyboard | Sets `TouchOnly` in tablet mode and `Off` otherwise | Default |
| SDDM login keyboard | Launches `plasma-keyboard` at the login screen | With `plasma-keyboard` |
| Two-finger scroll | Sends wheel events in terminals and browsers | Default (`z13-touch-scroll`) |
| Touch right-click | Opens a context menu after a ~650 ms two-finger hold | Opt-in in `z13gui-plus` |
| Per-posture scale | Restores scale per posture (`1.75` tablet, `1.5` desktop/laptop) | Default (`Keep scale` opt-in) |
| Folio touchpad block | Inhibits the jumping folio touchpad via udev | Default (`users` group opt-in) |
| Touch toggle shortcut | Flips `desktop` or `laptop` touch with a Plasma OSD | `Meta+Shift+T` |

## Requirements

You need **KDE Plasma 6 on Wayland** with systemd, plus [`z13ctl-plus`](https://github.com/aic0d3r/z13ctl-plus) `v2.7.0+` with its user socket enabled (the AUR package pulls `z13ctl-plus-bin` in). Install `iio-sensor-proxy` for auto-rotate, `python-evdev` for touch scroll and the virtual switch, and `plasma-keyboard` (Plasma 6.7+, recommended) or `maliit-keyboard` (AUR, legacy) for the on-screen keyboard.

### Notes

- Posture reads the dock hub (`0b05:1ac1`), the keyboard folio (`0b05:1a30`), and external DRM displays rather than generic keyboards, so a bare Z13 with a Bluetooth keyboard stays in `tablet` posture and any external display switches to `desktop`.
- GNOME lacks the KWin D-Bus interfaces this kit uses for posture, touch, and on-screen keyboard control (`z13ctl-plus` and `z13gui-plus` run on GNOME).
- Desktop touch defaults off, laptop touch defaults on, and tablet touch stays on; toggle `desktop` or `laptop` touch with `Meta+Shift+T` or in [`z13gui-plus`](https://github.com/aic0d3r/z13gui-plus) (`v2.9.0+`).
- The udev `uaccess` rule grants raw touchscreen read access to your user session, so any program you run can read raw touch positions, including taps on the on-screen keyboard.
- Tested on Arch and CachyOS; other Plasma 6 Wayland distros should work from source.

## Docs

- [Architecture](docs/ARCHITECTURE.md): the three-repo stack and how each component works
- [Install from source, verify, uninstall](docs/INSTALL.md): non-Arch setup, service checks, and cleanup
- [Tips](docs/TIPS.md): touch scrolling, context menus, Page Up/Down, and auto-rotate quirks

## License

[Apache-2.0](LICENSE)
