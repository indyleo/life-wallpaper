# Quick start

## 1. Build and install

```sh
./install.sh
```

Or build and run directly:

```sh
cargo run --release -- --preset ambient
```

## 2. Choose a preset

```sh
life-wallpaper --preset default
life-wallpaper --preset ambient
life-wallpaper --preset matrix-rain
life-wallpaper --preset neon-brain
life-wallpaper --preset minimal
```

## 3. Edit your configuration

Default path:

```text
~/.config/life-wallpaper/config.toml
```

For example, a compact configuration:

```toml
cell_size = 8
fps = 4
density = 0.25
rule = "life"
color = "age"
trail = true
trail_length = 4
rain = false
overlay = false
patterns = true
stamps = true
persist = true
smooth = true
```

The full list of documented settings and comments is in `config_example/config.default.toml`.

## 4. Apply changes

The selected configuration file is checked automatically. Save the file and the running wallpaper reloads changes. You can also send `SIGHUP`:

```sh
pkill -HUP life-wallpaper
```

Command-line flags override values from the configuration file.

## 5. Useful inspection commands

```sh
life-wallpaper --version
life-wallpaper --list-outputs
life-wallpaper --dump-config
life-wallpaper --validate-config ~/.config/life-wallpaper/config.toml
```
