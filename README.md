# Hagos releases

Release builds of [Hagos](https://hagos.dev). Hagos starts coding agents in [Herdr](https://herdr.dev), one git worktree per task.

This repo holds only the builds. See [Releases](https://github.com/haplydev/hagos-releases/releases).

## Install

With Homebrew (macOS):

```sh
brew install --cask haplydev/tap/hagos
hagos setup             # skill, Claude Code mods and Herdr scripts
hagos watch --install   # once: notifications and local names, at every login
hagos doctor            # checks the rest
```

Needs macOS, git, [Herdr](https://herdr.dev) and an agent CLI (Claude Code by default).

Or download `hagos_<version>_darwin_<arch>.tar.gz` from [Releases](https://github.com/haplydev/hagos-releases/releases) (`arm64` for Apple silicon, `amd64` for Intel). Check it against `checksums.txt`, unpack it, put the `hagos*` binaries on your `PATH`, then run `hagos setup`, `hagos watch --install` and `hagos doctor`. If you downloaded it with a browser, remove the quarantine flag first: `xattr -dr com.apple.quarantine <folder>`.

## Upgrade

```sh
brew upgrade --cask hagos
hagos setup
```

Run `hagos setup` after each upgrade. It puts the new skill, scripts and mods in place and restarts Hagos' services.

## Uninstall

Turn the services off first. Claude Code reaches the API through the Hagos usage proxy, so it stops working if you remove Hagos while the proxy is on.

```sh
hagos usage --uninstall && hagos watch --uninstall
brew uninstall --cask hagos
```
