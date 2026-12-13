# Presets

Five preset names are supported by the command line.

| Preset | Character |
|---|---|
| `default` | Balanced default colors and animation |
| `ambient` | Slower, calmer animation with fewer visual elements |
| `matrix-rain` | Green palette, code-rain effect, and status overlay |
| `neon-brain` | Fast Brian's Brain simulation with a neon palette |
| `minimal` | Uncluttered appearance without trails, rain, overlays, patterns, or stamps |

## Start a preset

```sh
life-wallpaper --preset matrix-rain
```

Override one value on the command line:

```sh
life-wallpaper --preset neon-brain --fps 6
```

## Example files

The repository includes matching TOML examples:

- `config_example/config.default.toml`
- `config_example/ambient.toml`
- `config_example/matrix-rain.toml`
- `config_example/neon-brain.toml`
- `config_example/minimal.toml`

You can copy a file's settings into your active configuration file. Saving the file triggers automatic reload.

## Precedence reminder

Preset values load before the config file. Existing config values can override the preset, and CLI flags override both. When the config file is missing, the app creates it from the default template but keeps the selected preset active for that first run.
