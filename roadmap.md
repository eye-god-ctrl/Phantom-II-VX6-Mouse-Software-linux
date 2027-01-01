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
- Leave manual LED modes and Music-Lighting unchanged when wallpaper sync is off

### Reference behavior

vacuited-shell-v2 commits wallpapers through `WallpaperBridge.qml`. Its `Caelestia.Scheme` component derives a palette from the wallpaper, and the active shell palette is available in `~/.local/state/caelestia/scheme.json`.

### Open questions

- Whether to map one accent color to the whole mouse or map several palette colors to different lighting zones
- Whether to watch the shell's saved palette file or add direct shell integration
- How static themes and wallpaper previews should behave

### Current status

Only the future idea is recorded. No wallpaper-sync code exists yet.
