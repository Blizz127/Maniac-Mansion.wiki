# Installation and Setup

## Requirements

- Linux, x86_64. The r14 hybrid preview needs **glibc 2.38 or newer** (SteamOS,
  Bazzite and current desktop distributions; earlier milestone builds targeted
  glibc 2.34+). SDL2 is bundled — no other dependencies.
- Your own **Maniac Mansion (USA)** NES ROM as an `.nes` file: the No-Intro dump,
  262,160 bytes. A clean dump with a different iNES header is also accepted. Other
  regions and modified ROMs are not supported yet.

## 1. Download

From the [releases page](https://github.com/Blizz127/Maniac-Mansion/releases), take
`maniac-mansion-port-<tag>-linux-x86_64.tar.gz`, plus `SHA256SUMS` if you want to
verify it (`sha256sum -c SHA256SUMS`).

## 2. Unpack

Anywhere you like, for example:

```sh
mkdir -p ~/Games
tar xzf ~/Downloads/maniac-mansion-port-*-linux-x86_64.tar.gz -C ~/Games
```

## 3. Your ROM

Extract the `.nes` file first if it is inside a `.zip`. The port checks the ROM by
hash before launch; it is never uploaded anywhere. If it is in a `.zip`, extract it
first. The expected values:

| Check | Value |
| --- | --- |
| SHA-256 (whole file) | `e59f95a80497779b861daa26e1b890929fd2f9939e78003898d9bff3ea3f6db2` |
| SHA-256 (PRG, without the 16-byte header) | `84f5377980d2fd44d71faec42f858b1e83540c2f55aba9236c3279d6dde8592a` |

`launch.sh --check-rom FILE` checks a ROM and prints the result without launching.

## 4. Run

```sh
~/Games/maniac-mansion-port-*/launch.sh "/path/to/Maniac Mansion (USA).nes"
```

The ROM is remembered, so afterwards `launch.sh` alone is enough. You can also:

- set `MM_ROM`,
- put `rom = …` under `[game]` in `~/.config/maniac-mansion-port/config.ini`,
- or drop the `.nes` file on the window when asked,
- or use **FIND MY ROM** in the launcher.

On the Steam Deck or in Bazzite's Game Mode, add `launch.sh` as a non-Steam game.

At the boot chooser you pick **Original** (the unchanged game, default) or
**Enhanced** (opt-in; every enhancement still defaults to off — see
[Controls and Options](Controls-and-Options)).

## Data locations

- Battery saves: `~/.local/share/maniac-mansion-port/saves/`
- Log: `~/.local/state/maniac-mansion-port/port.log`
- Options and their defaults: `config.example.ini` in the package

The defaults reproduce the original game on an NTSC console: 8:7 pixels at an integer
scale, no filters, nothing enhanced.
