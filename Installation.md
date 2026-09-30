# Installation

Install the tools in [[Requirements and Dependencies]] first. Then install `orqa` itself.

## Install the release binary

```bash
curl -fsSL https://raw.githubusercontent.com/muresanroland/orqadence/main/install.sh | sh
```

This downloads the latest release for your platform (macOS Apple Silicon or Linux x86_64) as `~/.local/bin/orqa`. Set `ORQADENCE_INSTALL_DIR` to install somewhere else:

```bash
ORQADENCE_INSTALL_DIR=/opt/bin curl -fsSL https://raw.githubusercontent.com/muresanroland/orqadence/main/install.sh | sh
```

Keep that directory writable by you and on your `PATH`: the binary updates itself in place. Check:

```bash
orqa --version     # for example v1.4.10
```

## Updates

Updates are automatic. A release build checks GitHub Releases each time the Shell opens, and once a day while it stays open. A newer version is downloaded beside the binary and swapped in when no run is live in that repo; if a run is live, it retries every minute. The next Shell you open shows a green Notice naming the new version.

The same check refreshes the prices of the models in use from LiteLLM's public catalog, kept in `.orqadence-local/prices.json` for the cost column of the Epic summary.

There is nothing to run by hand. To force a reinstall, run the install script again.

## Build from source

For other platforms, or to run a development build:

```bash
cargo install --git https://github.com/muresanroland/orqadence
```

Needs Rust 1.89 or newer. A source build reports a `-dev` version and never checks for updates.

From a checkout:

```bash
cargo build --release      # target/release/orqa
cargo test
```

The shipped skills are compiled into the binary with `include_str!`, so a source build carries the skills of its checkout.

## Commands

`orqa` has three forms:

| Command | What it does |
|---|---|
| `orqa` | Opens the Shell in the current Target repo. Needs `.orqadence-local/` to exist, which `orqa init` creates |
| `orqa init` | Sets up the current repo as a Target repo: see [[Setting Up a Target Repo]] |
| `orqa --version` | Prints the version |

Everything else is a slash command inside the Shell: see [[Shell Commands]].

## Next

[[Setting Up a Target Repo]]
