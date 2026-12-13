# life-wallpaper documentation

**Conway's Game of Life as a native Wayland wallpaper**

This documentation is based on the repository's README, Rust source, example TOML files, command-line help, man page, and GitHub workflow definitions.

## Start here

- [Overview](overview.md)
- [Installation](installation.md)
- [Quick start](quickstart.md)
- [Configuration](configuration.md)
- [Presets](presets.md)
- [Features](features.md)
- [Command-line reference](cli.md)
- [Control socket and CLI](control-socket.md)
- [Development](development.md)
- [GitHub workflows and contributions](github.md)
- [Troubleshooting](troubleshooting.md)

## Important compatibility note

This project is a **Wayland** wallpaper application. It requires a compositor supporting `zwlr_layer_shell_v1`; it is not intended for a plain X11 session. Hyprland-specific integrations only operate under Hyprland. Optional audio, media-player, and weather features require their respective external helpers.

## Documentation formats

The `docs/` directory is suitable for a documentation site (including MkDocs). The `github-wiki/` directory contains GitHub Wiki page files, including `Home.md` and `_Sidebar.md`. Both sets are plain Markdown and can also be read directly in GitHub.
