# Fantech Phantom II VX6 — Linux Control Software

<p align="center">
  <img width="200" height="200" alt="Fantech Phantom II VX6 logo" src="https://github.com/user-attachments/assets/685fa3db-84c1-4599-9d01-6c32fcbfd080" />
</p>

Native Linux (GTK4 / libadwaita + `/dev/hidraw*`) configuration software for the **Fantech Phantom II VX6** (`VID 0x30FA`, `PID 0x1040` / `0x1201`), reverse-engineered from `Phantom_II_VX6_Software_V1.0_2023032400.exe` (`Gaming Mouse 3.0.exe`).

## Screenshot

<p align="center">
  <img width="900" alt="VX6 Control application screenshot" src="https://github.com/user-attachments/assets/e24631b3-34c1-436b-a36f-229f2a9452f4" />
</p>

## Features
- **4 Profiles**: Office, Game I, Game II, Game III
- **9 Programmable Buttons**: Mouse functions, Extend (Rapid Fire, Double Click, DPI+/-, LED Loop, Show Desktop), Media keys, Shortcuts, Profile Switch, and Macros
- **DPI Control**: 6 independent stages across 23 hardware steps (`200` – `12800 DPI`) with per-stage enable toggles and RGB indicator colors
- **LED & Music-Lighting**: 16 RGB effects, brightness, speed, flow direction/symmetry/overwrite, 7 custom cycle colors, per-button reactive LED, and live PipeWire (`pw-record`) Music-Lighting (`Wave`, `Flicker`, `Starlight`) from system audio or microphone
- **Advanced Settings**: Pointer precision (`1–11`), Wheel speed (`1–11`), Rapid Fire interval (`1–300 ms`)
- **Macro Editor**: Groups (up to 12), live keystroke & delay recording, event insertion/deletion, and repeat modes (`Run Until Release`, `Run Until Click`, `Repeat N Times`)
- **Import / Export / Reset**: Supports native JSON profiles and importing Windows `config.ini` files
- **CLI Mode**: Headless control via `--cli` / `--list-devices`

## Install on Arch Linux

Run these commands from the repository folder:

```bash
clone https://github.com/eye-god-ctrl/Phantom-II-VX6-Mouse-Software-linux
cd Phantom-II-VX6-Mouse-Software-linux
sudo pacman -S --needed base-devel
makepkg -si
```

The package installs:
- `/usr/bin/vx6-control`
- the **Fantech Phantom II VX6 Control** desktop shortcut
- the udev rule for the mouse in `/usr/lib/udev/rules.d/60-fantech-vx6.rules`

For Music-Lighting audio capture, install the optional audio packages:

```bash
sudo pacman -S --needed pipewire-audio libpulse
```

## Running

Launch **Fantech Phantom II VX6 Control** from the application menu, or run:

```bash
vx6-control
```

CLI examples:
```bash
vx6-control --list-devices
vx6-control --cli --dpi-stage 2
vx6-control --cli --led-mode 7 --brightness 4
vx6-control --cli --apply
```

To run directly from the source folder without installing the package:
```bash
./vx6-control
```

## USB HID Permissions

The package installs the udev rule automatically. If the app reports permission denied, reload the rules and replug the mouse:

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=hidraw
```

When running directly from the source folder without installing the package, install the included rule first:

```bash
sudo cp 60-fantech-vx6.rules /etc/udev/rules.d/60-fantech-vx6.rules
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=hidraw
```

## Roadmap

See [roadmap.md](roadmap.md) for the future Blood/Rust rewrite idea.
