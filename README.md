# Toughbook Tools for Linux

Toughbook Tools helps get the Panasonic Toughbook CF-19 Mk6 working as a
tablet again. Use it to line up finger taps with the screen, get sound from the
internal speakers, and put the four front buttons to work.

## Quickstart

With Git and Python 3 installed, open a terminal in your desktop session and run:

```sh
git clone https://github.com/the1glorfindel/toughbook-linux-tools.git
cd toughbook-linux-tools
python3 tools/setup-linux.py
```

Setup installs dependencies and adds **Toughbook Tools** to your application
menu. Open it and start with the feature you need:

- **Finger touch** — With only the internal display active at 100% scale in
  normal landscape, tap **Calibrate finger touch** and follow the targets with
  your finger. Save and apply the candidate, then reboot and choose
  **Verify after reboot**. [Calibration and restore guide](docs/screen-calibration.md)
- **Audio** — Unplug your headphones, select the internal audio device, and
  click **Repair selected device**. Confirm the samples you hear. The app saves
  a backup you can restore from the same page. [Speaker repair guide](docs/audio-fix.md)
- **Buttons** — Choose what each front button does and save your assignments.
  Use **Identify physical buttons** to check presses and releases before trying
  the assigned actions. If the app can't find the buttons, open **Advanced setup**
  and follow the [driver installation guide](docs/driver-installation.md).
  [Button assignments and testing](docs/tablet-buttons.md)

## Source setup: Toughbook Tools GUI

Setup supports systemd based Debian and Ubuntu, Fedora, and Arch systems with
a local Wayland or X11 desktop. Use `python3 tools/setup-linux.py --dry-run`
to preview the package command. After pulling an update, run setup again to
refresh the installed copy. The tablet button driver is installed separately.

See [Linux installation and compatibility](docs/linux.md) for prerequisites,
desktop options, and troubleshooting. For desktop specific behavior, see
[desktop compatibility](docs/desktops.md).

## Current release and testing status

The CF-19 Mk6 is the reference hardware. Touch, speaker, and button workflows
have been tested on Fedora KDE and Ubuntu GNOME, with some release checks
still open. See the [validation record](docs/VALIDATION.md) for what passed and
the [Fedora checklist](docs/fedora.md) for the remaining hardware checks.

## Portable app (no Python installation)

The project can also build a portable x86_64 app. The older portable build
predates current fixes. Use the source setup above for the current version.
See the [portable build guide](docs/portable.md) for build and usage instructions.

## Independent scripts

You can also run these from the project directory:

| Command | Purpose |
| --- | --- |
| `python3 calibrate-screen.py --help` | Touchscreen calibration and restore |
| `python3 fix-audio.py --help` | Speaker repair and restore |
| `python3 toughbook-buttons.py --help` | Button settings, monitoring, and helper setup |
| `python3 toughbook-tools.py --status` | Overall app and device status |

Run `python3 toughbook-tools.py --uninstall` to remove the app and its session
integration. Saved settings and recovery backups are kept.

Start with the [documentation index](docs/README.md) for more guides. The app
is [MIT licensed](LICENSE), and the optional driver is
[GPL-2.0-only](driver/COPYING). See the [changelog](CHANGELOG.md) and
[third-party notices](THIRD_PARTY.md) for project details.
