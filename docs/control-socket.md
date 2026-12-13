# Control socket and `life-wallpaper-ctl`

## Enable IPC

The local control socket is opt-in. Add this to the configuration:

```toml
ipc = true
```

The default socket path is:

```text
$XDG_RUNTIME_DIR/life-wallpaper-<output|all>.sock
```

You can override it with `ipc_path`. The socket is created with mode `0600`. The wallpaper must be running with IPC enabled.

## Client commands

The repository includes `life-wallpaper-ctl`, a small client that sends one command line and reads one reply line.

```sh
life-wallpaper-ctl stats
life-wallpaper-ctl inject glider --edge left
life-wallpaper-ctl inject text "hello world" --at 10 5
life-wallpaper-ctl set glow 0.5
life-wallpaper-ctl pause
life-wallpaper-ctl resume
life-wallpaper-ctl quit
```

The command parser also documents:

```text
inject NAME [--at X Y] [--edge E]
inject text WORDS
reseed [--rule R] [--density D]
stats
set KEY VALUE
pause
resume
quit
load scene NAME
save scene NAME
```

Select an output or socket:

```sh
life-wallpaper-ctl -o DP-1 stats
life-wallpaper-ctl --socket /path/to/socket stats
```

The client also checks `LIFE_WALLPAPER_SOCK` when an explicit socket is not supplied.

## Injection names

The README lists these names:

```text
glider lwss mwss hwss r-pentomino acorn diehard pulsar gun tux arch
blinker toad beacon pentadecathlon engine infinite-line queen-bee-shuttle
crown lantern petals cross soup convoy methuselah clock text=WORDS
```

## Replies and exit codes

- Exit `0`: reply begins with `ok`.
- Exit `1`: server returned an error reply.
- Exit `2`: the client could not reach the wallpaper or could not complete the request.

Injections share a cooldown with beat and Hyprland events; a flood can be rejected with `err busy`.

## Runtime behavior

`set KEY VALUE` changes supported runtime settings, but not settings that are read only at startup. Runtime changes last until the next configuration reload. For exact command parsing and current behavior, consult `src/ipc.rs` and `src/bin/life-wallpaper-ctl.rs`.
