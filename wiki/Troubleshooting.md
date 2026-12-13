# Troubleshooting

## `life-wallpaper` is not found

Check that `~/.local/bin` is on `PATH`:

```sh
export PATH="$HOME/.local/bin:$PATH"
```

Confirm the installer completed successfully and that the executable exists.

## The application cannot connect to Wayland

The application requires a Wayland session and a compositor supporting `zwlr_layer_shell_v1`. It is not intended for a plain X11 session.

## The wallpaper does not appear on a particular output

List outputs:

```sh
life-wallpaper --list-outputs
```

Then target one explicitly:

```sh
life-wallpaper --output DP-1
```

Use an output name reported by the command.

## Configuration changes do not apply

- Confirm you edited the file selected by `--config`, if that option was used.
- Validate it:

  ```sh
  life-wallpaper --validate-config ~/.config/life-wallpaper/config.toml
  ```

- Inspect the merged settings:

  ```sh
  life-wallpaper --dump-config
  ```

- Send a reload signal:

  ```sh
  pkill -HUP life-wallpaper
  ```

CLI flags override the file, so a command-line override can make a file edit appear ineffective.

## IPC client cannot connect

Make sure `ipc = true` is enabled and the wallpaper is running. Check `XDG_RUNTIME_DIR`, `ipc_path`, or `LIFE_WALLPAPER_SOCK`. Use `life-wallpaper-ctl -o OUTPUT ...` when multiple output sockets exist.

## Audio does not react

Audio is off by default. Enable `audio = true`. The default helper tries `pw-cat`, then `parec` or `pacat`. A custom `audio_command` does not use those fallbacks. Use `--verbose` to inspect reported audio levels and beat thresholds.

## MPRIS does not react

Enable `mpris = true` and ensure `playerctl` is installed and can see the active player.

## Hyprland options do nothing

Window/workspace, pointer, and idle integrations are Hyprland-specific. They do not operate on other compositors.

## Weather effects do not appear

Weather is off by default. The default command uses `curl` to request wttr.in-style JSON. Confirm the command is available and that the configured command returns the expected response.
