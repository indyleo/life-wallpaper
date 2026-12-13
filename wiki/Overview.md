# Overview

`life-wallpaper` is a Rust application that renders an animated cellular-automaton wallpaper on Wayland using the `zwlr_layer_shell_v1` protocol.

## What it does

- Runs Conway's Game of Life and other supported life-like rules.
- Renders across outputs and responds to output hotplugging.
- Offers configurable cell size, speed, density, palette, trails, glow, rain, overlays, and patterns.
- Keeps boards alive by injecting new activity and pruning settled clutter rather than routinely wiping the board.
- Can persist each output's board between launches.
- Supports configuration hot reload.
- Provides optional integrations for Hyprland events, audio, MPRIS media players, battery state, idle state, weather, and external commands.
- Provides an optional local Unix control socket and the `life-wallpaper-ctl` client.

## Runtime requirements

Required:
- Rust/Cargo to build from source.
- A Wayland compositor supporting `zwlr_layer_shell_v1`.

Optional integrations:
- `playerctl` for MPRIS media-player awareness.
- PipeWire `pw-cat`, or PulseAudio-compatible `parec` / `pacat`, for the default audio capture helper.
- `curl` for the default weather command.
- Hyprland for Hyprland-specific window/workspace/pointer features.

The project does not bundle a separate audio or weather service; those features invoke helper commands.

## Repository map

| Path | Purpose |
|---|---|
| `src/` | Rust application and modules |
| `src/bin/life-wallpaper-ctl.rs` | Control-socket client |
| `config_example/` | Default and themed TOML configurations |
| `man/life-wallpaper.1` | Command manual |
| `tools/verify_patterns/` | Scripts used to inspect and verify patterns |
| `.github/workflows/rust.yml` | Build and test workflow |
| `.github/workflows/release.yml` | Automatic GitHub release workflow |
| `contributuion_templates/` | Issue and pull-request templates (directory spelling as present in repository) |
| `install.sh` | Per-user installation script |

## Project metadata

The checked-in `Cargo.toml` identifies the package as `life-wallpaper`, version `1.4.3`, Rust edition `2021`, with an MIT license file. Treat `Cargo.toml` as the source of truth for the current package version.
