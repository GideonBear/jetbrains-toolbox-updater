
# jetbrains-toolbox-updater

CLI and library that updates [JetBrains Toolbox](https://www.jetbrains.com/toolbox-app/) IDE's on demand using some trickery.
It currently supports Linux only, but Windows support is planned.

## Installation

jetbrains-toolbox-updater is included as part of [topgrade](https://github.com/topgrade-rs/topgrade), but it can also be installed separately:

```bash
# Using cargo-binstall:
cargo binstall jetbrains-toolbox-updater
# Using cargo:
cargo install jetbrains-toolbox-updater
```
And used by running:
```bash
jetbrains-toolbox-updater
```

## How it works
The process is as follows:

1. Close JetBrains Toolbox if it's open
2. Modify the configuration to enable automatic updates
3. Start JetBrains Toolbox in the background
4. Monitor the logs for possible updates, and wait until they're complete
5. Quit and reset the configuration
6. Restart JetBrains Toolbox if it was open

Library users can set `Config::skip_self_update_restart_wait` and call
`update_jetbrains_toolbox_with_config` to avoid waiting for Toolbox's
self-update restart. The updater continues monitoring IDE updates and waits for
them to finish. The default `Config` preserves the usual wait.

## MSRV

Find the current MSRV in `Cargo.toml` under `rust-version`. This MSRV will only be bumped in a major release.
