# Hagos releases

Release builds of [Hagos](https://hagos.dev).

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

`hagos setup` also turns on the usage proxy: Claude Code then reaches the API through Hagos. See [Uninstall](#uninstall).

Or from the tarball on [Releases](https://github.com/haplydev/hagos-releases/releases). Pick `arm64` for Apple silicon, `amd64` for Intel:

```sh
shasum -a 256 hagos_<version>_darwin_<arch>.tar.gz   # must match its line in checksums.txt
mkdir -p hagos && tar xzf hagos_<version>_darwin_<arch>.tar.gz -C hagos
xattr -dr com.apple.quarantine hagos   # only if a browser downloaded it
mkdir -p ~/.local/bin                  # or another folder on your PATH
cp hagos/hagos* ~/.local/bin/          # ~/.local/bin must be on your PATH
hagos setup && hagos watch --install && hagos doctor
```

## Upgrade

```sh
brew upgrade --cask hagos
hagos setup
```

From the tarball: delete the old `hagos*` binaries, then copy in the new ones and run `hagos setup`. Do not `cp` over the old files: macOS can then kill the new binary when it starts.

Run `hagos setup` after each upgrade. It puts the new skill, scripts and mods in place and restarts Hagos' services.

## Uninstall

Turn the services off first. Claude Code reaches the API through the Hagos usage proxy, so it stops working if you remove Hagos while the proxy is on. The `&&` makes sure Hagos is only removed when both services are off:

```sh
hagos usage --uninstall && hagos watch --uninstall && brew uninstall --cask hagos
```

From the tarball: run the two `--uninstall` commands, then delete the `hagos*` binaries.

The skill, Claude Code mods and Herdr scripts that `hagos setup` put in place stay.
