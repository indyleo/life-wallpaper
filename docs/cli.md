# Command-line reference

Run:

```sh
life-wallpaper --help
```

for the exact usage text from the built binary.

## General options

| Option | Purpose |
|---|---|
| `-h`, `--help` | Print help |
| `-o`, `--output NAME` | Render only on one output; default is all outputs |
| `--list-outputs` | List detected output names, make/model, logical size, and scale |
| `--version` | Print package version |
| `--dump-config` | Print resolved configuration |
| `--validate-config PATH` | Validate a TOML config file |
| `--config PATH` | Select a config file |
| `--preset NAME` | Select a preset |
| `--stats`, `--verbose` | Enable status/diagnostic output |

## Rendering and simulation

The man page documents options including:

- `--cell-size PX`
- `--fps HZ`
- `--density VALUE`
- `--rule RULE`
- `--color COLOR`
- `--[no-]trail`
- `--[no-]rain`
- `--[no-]overlay`
- `--[no-]sysload`
- `--[no-]patterns`
- `--[no-]stamps`

Many configuration keys can also be passed as command-line flags, with underscores converted to dashes. Consult `life-wallpaper --help` for the exact flags supported by the current build.

## Headless preview

Render one frame without a compositor:

```sh
life-wallpaper --once --output preview.png
```

The man page also documents `--once-size WxH` and `--once-gens N`. Pattern injection can be applied after the requested generations.

## Pattern injection

```sh
life-wallpaper --inject glider
life-wallpaper --inject glider --at 10 5
life-wallpaper --inject lwss --edge left
```

For the complete current option syntax, use the built-in help or `man life-wallpaper`.
