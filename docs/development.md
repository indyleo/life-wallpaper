# Development

## Build and test

```sh
cargo build
cargo build --release
cargo test
```

The repository's Rust CI workflow runs a verbose build and test on pushes and pull requests targeting `main`.

## Formatting and linting

The pull-request template asks contributors to run:

```sh
cargo fmt
cargo clippy
cargo test
```

## Architecture map

| Module | Responsibility (based on source module names and comments) |
|---|---|
| `src/main.rs` | Application startup, Wayland setup, event loop, shutdown |
| `src/config.rs` | Defaults, TOML/CLI parsing, validation |
| `src/life.rs` | Cellular-automaton simulation core |
| `src/patterns.rs` | Pattern definitions and injection support |
| `src/render.rs` | Rendering |
| `src/wayland.rs` | Wayland integration |
| `src/state.rs` | Persistent board/state support |
| `src/ipc.rs` | Local control socket protocol |
| `src/bin/life-wallpaper-ctl.rs` | IPC client executable |
| `src/audio.rs` | Audio helper supervision, beat analysis, light envelope |
| `src/mpris.rs` | MPRIS/playerctl line parsing |
| `src/power.rs` | Battery/power integration |
| `src/hypr.rs` | Hyprland integration |
| `src/sysload.rs` | System-load integration |
| `src/feed.rs` | External command/weather event feed |
| `src/font.rs` | Text/stamp font |
| `src/png.rs` | PNG output support |

## Pattern verification tools

`tools/verify_patterns/` contains Python and C helpers for simulating/classifying candidate patterns. The README says the Rust tests in `src/patterns.rs` pin exact populations measured by these tools.

## Suggested contribution workflow

1. Fork the repository on GitHub.
2. Create a focused branch.
3. Make the change and add/update tests where appropriate.
4. Run formatting, linting, and tests.
5. Open a pull request using the repository template.
6. Include a concise explanation, related issue, and any user-visible behavior changes.

Do not claim a feature is supported until its implementation and tests confirm it.
