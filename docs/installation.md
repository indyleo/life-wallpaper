# Installation

## Requirements

- A Rust toolchain with `cargo`.
- A Wayland compositor that supports `zwlr_layer_shell_v1`.

This application is not intended for a plain X11 session.

## Recommended: per-user installer

From the repository root:

```sh
./install.sh
```

The script builds the optimized release binary and installs:
- executable to `~/.local/bin`
- manual page to `~/.local/share/man/man1`
- example TOML files to `~/.local/share/life-wallpaper/config_example`

It creates `~/.config/life-wallpaper/config.toml` from the default template only if the file does not already exist. Existing settings are preserved.

If the command is not found, add the user binary directory to `PATH`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

View the installed manual:

```sh
man life-wallpaper
```

### Installer overrides

The script supports these environment variables:

| Variable | Default / purpose |
|---|---|
| `PREFIX` | `~/.local` |
| `BIN_DIR` | `$PREFIX/bin` |
| `DATA_DIR` | `$PREFIX/share/life-wallpaper` |
| `MAN_DIR` | `$PREFIX/share/man/man1` |
| `CONFIG_DIR` | `${XDG_CONFIG_HOME:-~/.config}/life-wallpaper` |
| `CARGO` | `cargo` |

## Manual installation

```sh
cargo build --release

mkdir -p "$HOME/.local/bin" \
  "$HOME/.local/share/man/man1" \
  "$HOME/.config/life-wallpaper"

install -m 755 target/release/life-wallpaper "$HOME/.local/bin/life-wallpaper"
install -m 644 man/life-wallpaper.1 "$HOME/.local/share/man/man1/life-wallpaper.1"

# Run this only if you do not already have a config file:
install -m 644 config_example/config.default.toml \
  "$HOME/.config/life-wallpaper/config.toml"
```

Do not overwrite an existing configuration file unless that is intentional.

## Run without installing

```sh
cargo run --release -- --preset ambient
```

## Verify the build

```sh
cargo test
```
