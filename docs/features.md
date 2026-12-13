# Features

## Simulation rules and topology

The documented built-in rule names are `life`, `highlife`, `daynight`, `seeds`, `brain`, and `rotate`. Rules can also be supplied in B/S notation, such as `B3/S23`.

Grid topologies:
- `square`: eight neighbours.
- `hex`: six neighbours on an offset layout; an even row count is used.
- `von-neumann`: four neighbours.

Life-like rules and Brian's Brain work on all supported topologies.

## Liveliness

The board is not routinely cleared. Instead, the application can add activity to calm regions and thin out settled clutter.

- `stagnation_secs` and `calm_pct`: add new life when the board becomes calm.
- `local_calm_secs` and `tile_size`: revive a quiet tile.
- `decay_after` and `decay_chance`: gradually remove cells stuck in settled shapes.
- `noise_per_sec`: add random single-cell disturbances.
- `rule_shift_*`: temporarily change rules; ripple mode moves the change across tiles, while global mode changes the whole board.
- `fastforward` and `fastforward_speed`: run extra generations during calm periods.
- `colonies`, `colony_mutation`, `colony_colors`: newborn cells inherit a parent-colony color, with occasional mutation.
- `traffic`, `gun_secs`, and `symmetry_chance`: add moving pattern convoys, limit Gosper gun lifetime, and vary injected soup symmetry.

`soft_reset_secs` is an optional full-reset timer and defaults to `0` (off). The README notes that older generated config files may contain `soft_reset_secs = 300`; set it to `0` or remove it if you do not want timed resets.

## Patterns and stamps

The project supports classic patterns and additional named patterns. Examples include `glider`, `lwss`, `mwss`, `hwss`, `r-pentomino`, `acorn`, `diehard`, `pulsar`, `gun`, `tux`, `arch`, `blinker`, `toad`, `beacon`, `pentadecathlon`, `engine`, `infinite-line`, `queen-bee-shuttle`, `crown`, `lantern`, `petals`, and `cross`.

The control socket documentation lists the complete set of accepted injection names. The project also contains `tools/verify_patterns/` scripts used to verify selected patterns. The README explicitly distinguishes the shipped patterns from unverified pattern families; do not assume omitted breeders, reflectors, or puffer trains are supported.

## Hyprland integrations

Hyprland-only options include workspace/window events, locating window geometry, pointer trails/sparks/soup, and idle detection. These integrations do nothing outside Hyprland.

- `hypr_events`: react to workspace and window events.
- `hypr_locate`: use Hyprland to locate windows for localized effects.
- `cursor`: leave cells along the pointer path, as a sparkle, or as a soup.
- `workspace_ripple`: ripple an alternative rule after a workspace switch.
- `idle`: reduce activity after a period without pointer or window/workspace activity.

Keyboard-only activity inside a single window is not treated as idle activity, per the project README.

## Audio reactivity

Audio is off by default. When enabled, the default helper tries `pw-cat`, then `parec` or `pacat`; a custom `audio_command` is used on its own.

The analyzer detects full-range and bass/mid/treble activity. Depending on configuration, beats can inject gliders and the wallpaper can brighten cells, add glow, tint the background, and flash briefly. The helper is supervised and can restart with backoff.

## Media player

MPRIS awareness requires `playerctl`. A new track can trigger a symmetric bloom; artist colors can be used when colonies are enabled. Paused or stopped playback changes the app's fast-forward/noise behavior.

## Battery and idle modes

Battery mode can dim the palette, scale the simulation rate, and disable selected features while on battery below a configured threshold. Returning to AC restores normal behavior.

Idle mode is Hyprland-only and can slow and dim the board after inactivity.

## Weather and external commands

Weather mode periodically runs `weather_command` (default uses `curl` and wttr.in-style JSON) and can tint the palette and add rain or snow effects.

The `command` setting runs an external command and interprets each stdout line as an event. The command is split on spaces, not run through a shell. See the README for accepted JSON event examples.
