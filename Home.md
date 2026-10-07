# Maniac Mansion (NES) — PC port

A fan-made, free, non-commercial project to bring **Maniac Mansion** (NES, USA version)
to the PC, using your own cartridge dump. It is a preservation passion project: the goal
is a faithful port, verified against reference emulators, with optional quality-of-life
enhancements that default to off.

**You need your own ROM.** Neither the repository, its releases nor this wiki contains
any game data: no ROM, no graphics, music, scripts or text. See
[NOTICE.md](https://github.com/Blizz127/Maniac-Mansion/blob/main/NOTICE.md).

## Current release

The current public release is
[`mm-r14-12c0015d`](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d)
(hybrid preview, Linux x86_64).

- **Original mode** (default on every boot) plays the unchanged retail game.
- **Enhanced mode** is opt-in at the boot chooser: PC mouse and verb keys, smoother
  display, palette presets and quality-of-life options — every enhancement defaults to
  off, and each can be turned on individually in the menu.
- **Honest disclosure — hybrid, not native:** the window, input, mouse, display, audio
  output and options are native PC code, but the game itself (scripts, walking,
  rendering, sound driver) still runs the original 6502 program from your ROM through a
  built-in CPU interpreter. Work on converting the engine to native code is in
  progress; the experimental static-recompilation runtime is not part of the public
  build.

## Where to go

- [Installation and Setup](Installation-and-Setup) — download, ROM requirements, first run
- [Controls and Options](Controls-and-Options) — keyboard, controller, mouse mode, enhancements
- [Troubleshooting](Troubleshooting) — ROM validation and startup messages
- [Known Issues](Known-Issues) — platform limits and what is verified
- [FAQ](FAQ) — common questions, including the native/hybrid question
- [Milestones](Milestones) — status, changelog and verification level
- [Credits](Credits) — who made what, licences and legal notices
- [Releases](https://github.com/Blizz127/Maniac-Mansion/releases) ·
  [Issue tracker](https://github.com/Blizz127/Maniac-Mansion/issues)

Source checked: 2026-10-05 (repository `main`, release `mm-r14-12c0015d`).
