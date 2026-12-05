# Wattdial

**Power profiles, Low Power Mode and a live dashboard for TLP.**

A friendly control panel for [TLP](https://linrunner.de/tlp), the Linux laptop power tool. Pick a power profile, turn on
Low Power Mode like on a MacBook, protect your battery with charge limits, and see exactly where the power goes.

![Dashboard](docs/screenshots/01-dashboard.png)

## What it does

- **Four power profiles, plus your own.** Ultra power saving, Power saver, Balanced and Performance. Each one sets the CPU speed
  cap, turbo, the integrated GPU's maximum frequency, a CPU power limit, PCIe/USB/audio power saving and the platform profile.
  Ultra applies on battery only and falls back to Balanced on AC. Build up to three custom profiles of your own.
- **Low Power Mode, with one switch.** Switches to your low-power profile and shortens the display and sleep timers; turning it
  off puts back exactly what you had. It can switch itself on at a battery level you choose (default 20%) and off again when
  you plug in.
- **Automatic switching.** By power source (for example Balanced on AC, Ultra on battery) or by application ("while Steam runs,
  use Performance").
- **Battery care.** Charge start/stop thresholds with presets, and one-time actions: charge once, full charge, discharge, recalibrate.
- **See where the power goes.** Live CPU cores / GPU / rest-of-system split, temperatures, fan, top CPU users, brightness.
- **History.** Battery level, power draw and temperature for up to 30 days, plus the average draw and estimated runtime *per profile*.
- **Power Doctor.** A live checklist of what is costing battery right now (screen timers, display scaling, a busy process, how deeply
  the CPU idles...) with one-click fixes where it is safe.
- **All of TLP's settings** in one searchable place, each with its documentation. Your changes are saved as a drop-in file; your
  `/etc/tlp.conf` is never edited.
- **Lives in the system tray.** Closing the window hides it to the tray so the background features keep working.
- **Cinnamon panel applet** (optional): battery with time remaining, brightness and keyboard-backlight sliders, a Low Power switch and
  the profile list, in place of the stock power applet.

## Screenshots

| | |
|---|---|
| ![Profiles](docs/screenshots/02-profiles.png) **Profiles.** Four profiles and your own, with the settings of each. | ![Automation](docs/screenshots/03-automation.png) **Automation.** Low Power Mode, by power source, by application. |
| ![Battery](docs/screenshots/04-battery.png) **Battery.** Charge limits, health and one-time actions. | ![History](docs/screenshots/05-history-sample-data.png) **History.** Charts and average draw per profile *(sample data)*. |
| ![Power Doctor](docs/screenshots/06-power-doctor.png) **Power Doctor.** What costs battery, and how to fix it. | ![Cores](docs/screenshots/07-cores.png) **Cores.** Per-thread frequency and an efficiency experiment. |
| ![Settings](docs/screenshots/08-settings.png) **Settings.** Every TLP option with its documentation. | ![Light theme](docs/screenshots/09-dashboard-light-theme.png) **Light theme.** Follows your system, or choose. |

## Install

From the package:

```sh
sudo apt install ./wattdial_1.0.0-1_amd64.deb
```

From an APT repository :

```sh
sudo install -d -m 0755 /usr/share/keyrings
curl -fsSL https://4mm-ar.github.io/wattdial/wattdial.gpg | sudo tee /usr/share/keyrings/wattdial.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/wattdial.gpg] https://4mm-ar.github.io/wattdial/apt stable main" | sudo tee /etc/apt/sources.list.d/wattdial.list
sudo apt update && sudo apt install wattdial
```

Then open **Wattdial** and press **Install profiles** in the "Finish setup" banner (one password prompt: the profiles
depend on your hardware, so they are generated on your machine). After that, switching profiles needs no password.

## Requirements

- Linux Mint 22 / Ubuntu 24.04 or newer, 64-bit (amd64), with `tlp` 1.5 or newer.
- Works best on laptops with an Intel CPU and graphics (CPU power limits, GPU frequency cap) and a battery that supports charge
  thresholds (ThinkPads, and others via TLP). Features that need hardware support are simply unavailable elsewhere.
- The panel applet is for the Cinnamon desktop; everything else works in any desktop with a system tray.

## Privacy and security

- **No network access, no telemetry, no accounts.** The program contains no networking code; everything stays on your computer.
- **Small, auditable privileged part.** Nothing runs as root inside the app. Four short helper scripts do the privileged work; the one
  reachable without a password accepts only a fixed list of profile ids (`ultra saver balanced performance custom1-3`) and applies
  root-owned files. Saving your own settings or a custom profile asks for your password, every time.
- **Your files:** settings and the Low Power state in `~/.config/wattdial/`, the history log in
  `~/.local/share/wattdial/`. Removing the package restores your firmware CPU power limits and leaves your settings.

## Known limits

- Developed and tested on one machine (ThinkPad T14s Gen 2i, Linux Mint 22.3 Cinnamon). Other hardware may behave differently.
- ThinkPad fans are controlled by firmware; the app never forces a fan off and cannot change when it spins.
- The system tray uses the classic status-icon protocol; a desktop without a tray area (some Wayland setups) may not show it.
- Numbers quoted by the Power Doctor were measured on the test laptop and are illustrative for other models.

## Details

| | |
|---|---|
| Version | 1.0.0 |
| Package | `wattdial` (about 7.5 MB, about 25 MB installed) |
| Categories | System, Settings |
| Licence | Freeware, closed source (see `LICENSE`) |
| Maintainer | Ammar Mohamed <amar9683@outlook.com> |
| Homepage / bug tracker | https://github.com/4mm-ar/wattdial (issues: /issues) |

## Downloads

- The `.deb` is attached to each [release](https://github.com/4mm-ar/wattdial/releases).
- Repository signing key fingerprint: `0918 3FF9 D9B9 3812 4AAB D198 6CFE 58C8 FC72 CF32` (`wattdial.asc` in this repository).

This repository holds the binary distribution only; the source code is not published. See `LICENSE`.
