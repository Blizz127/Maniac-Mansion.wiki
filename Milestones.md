# Milestones

Public milestone status for the Maniac Mansion (NES) decompilation and its native Linux port. Milestone releases are binaries only and never include game data; you supply your own ROM.

| # | Milestone | Status | Release |
| --- | --- | --- | --- |
| 1 | **Boots and plays**: the native port boots the game, plays the intro and takes input, frame-exact against Mesen2 on the traced runs | Released 2026-09-30 | [`mm-r2-17dd59ee`](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r2-17dd59ee) |
| 2 | **Dev-menu warps and a verified full playthrough**: room warps and a room/variable view in the dev menu, driven by verified SCUMM state locations; one complete playthrough traced against the reference emulator | Planned | |
| 3 | **Player options**: a player-facing Options / Enhancements menu (graphics and quality-of-life options, defaults identical to the console), grown from player feedback | Planned | |

## Honest status
- What is verified: boot, title, kid selection, the opening scenes and the first stretch of gameplay (about 9,000 frames) match Mesen2 exactly in CPU RAM at every NMI, in every APU register write, and in PPU memory snapshots. CPU, PPU and APU conformance test ROMs pass.
- What is not: everything after that in the game. Later rooms, cutscenes and endings have not been traced yet, so differences there are possible.
- The decompilation of the game's own code (this repository's `src/`) is a separate, ongoing effort; the port is a hardware-level runtime, not a rewrite of the game.

## Changelog
- 2026-09-30: Milestone 1 released as `mm-r2-17dd59ee` (Linux x86_64, dev menu on by default).
- 2026-09-30: `mm-r1-faffe3af` prerelease (first public alpha build).
