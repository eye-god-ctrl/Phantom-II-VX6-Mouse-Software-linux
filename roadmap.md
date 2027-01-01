# Roadmap

## Future: rewrite in Blood or Rust

Idea: rewrite the Python/GTK4 application in Blood or Rust for maximum speed and a smaller install size.

### Goals

- Faster startup and lower memory use
- Smaller binary and installed footprint than Python + GTK4 + libadwaita
- Keep the same mouse protocol, profiles, macros, CLI, and Music-Lighting behavior

### Open questions

- Whether Blood is mature enough for this kind of GUI and HID application
- Which GUI toolkit and HID library would be used
- How packaging and distribution would work across Linux distributions

### Current status

The Python/GTK4 application is the working implementation. No rewrite has started; this file only records the future idea.

## Future: wallpaper-synced mouse RGB

Idea: add an optional lighting mode that follows the desktop's wallpaper-derived color scheme, using vacuited-shell-v2's wallpaper and palette behavior as the reference.

### Goals

- Update the mouse RGB when the committed wallpaper produces a new shell palette
- Use the same colors as the desktop theme without re-analysing the wallpaper in the mouse app
- Let the user select any combination of the palette's `primary`, `secondary`, and `tertiary` colors to follow (any one, any two, or all three)
- Run as a background helper started at login through a user autostart line
- Leave manual LED modes and Music-Lighting unchanged when wallpaper sync is off

### Reference behavior

vacuited-shell-v2 commits wallpapers through `WallpaperBridge.qml`. Its `Caelestia.Scheme` component derives a palette from the wallpaper, and the active shell palette is available in `~/.local/state/caelestia/scheme.json`.

### Proposed behavior

- Add a wallpaper-sync setting in the app, with checkboxes for following `primary`, `secondary`, and `tertiary`
- Start the background helper at login via a user autostart line
- Watch the shell palette file and update the mouse RGB when it changes

### Open questions

- How the selected colors map to the mouse lighting (whole-mouse color, color slots, or effects)
- Whether to support other theme tools' palette files or a generic hook
- How static themes and wallpaper previews should behave

### Current status

Only the future idea is recorded. No wallpaper-sync code exists yet.
