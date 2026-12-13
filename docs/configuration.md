# Configuration

## Configuration file

By default, the application uses:

```text
$XDG_CONFIG_HOME/life-wallpaper/config.toml
```

or, when `XDG_CONFIG_HOME` is unset:

```text
~/.config/life-wallpaper/config.toml
```

You can select another file with `--config PATH`.

On first launch, the application attempts to create the selected file from the bundled default template. Parent directories are created as needed. If creation fails, it logs a warning and continues with built-in defaults.

## Precedence

Settings are merged in this order; later sources override earlier ones:

1. Built-in defaults
2. Selected preset
3. Configuration file
4. Command-line flags

A preset remains active on the first run even when the app creates a default config file.

## Reloading

The application checks the selected file's modification time during animation ticks. Save the file to apply changes without restarting. `SIGHUP` also reloads it:

```sh
pkill -HUP life-wallpaper
```

CLI flags continue to override config-file values after reload.

## Validate and inspect

```sh
life-wallpaper --validate-config ~/.config/life-wallpaper/config.toml
life-wallpaper --dump-config
```

`--validate-config` parses and validates a file, returning a non-zero exit status on failure. `--dump-config` prints the resolved configuration after defaults, preset, file, and flags are merged.

## Common settings

| Setting | Meaning |
|---|---|
| `cell_size` | Cell size in logical pixels |
| `fps` | Simulation generations per second |
| `density` | Initial and reseed population density |
| `reseed_density` | Density used for reseeds when set separately |
| `rule` | Automaton rule |
| `color` | Age-based coloring or a fixed color |
| `trail`, `trail_length` | Fading trails from dead cells |
| `rain`, `rain_density` | Background code-rain layer |
| `overlay` | Generation/population status text |
| `sysload` | CPU-load-driven effects |
| `patterns`, `stamps` | Periodic pattern and stamp injections |
| `smooth`, `render_fps` | Crossfade between generations |
| `pause_hidden` | Pause while the compositor hides the wallpaper |
| `persist`, `save_secs` | Save and restore per-output boards |
| `grid` | `square`, `hex`, or `von-neumann` topology |
| `cell_shape` | `square`, `circle`, `hex`, or `rounded` |
| `glow`, `vignette` | Cell halo and edge dimming |
| `night_dim`, `night_start`, `night_end` | Local-time dimming |

The default TOML file contains the full configuration reference, including advanced audio, battery, idle, Hyprland, command, and weather settings. Prefer that file over guessing undocumented key names or value ranges.

## Example: a quieter wallpaper

```toml
fps = 2
density = 0.16
rule = "life"
color = "age"
trail = true
trail_length = 6
rain = false
overlay = false
patterns = true
stamps = false
```

## Example: a fixed palette

```toml
color = "aqua"
bg = "#101820"
newborn = "#8ec07c"
mature = "#83a598"
old = "#458588"
ancient = "#3c6e71"
```
