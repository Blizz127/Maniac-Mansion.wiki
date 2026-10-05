# Known Issues

## Runtime model (hybrid)

The public builds are a **hybrid runtime, not a native game engine**. The window,
input, mouse, display, audio output and options are native PC code, but the game
itself (scripts, walking, rendering, sound driver) still runs the original 6502
program through a built-in CPU interpreter, using your ROM. The experimental
static-recompilation runtime is not included in public builds. This is disclosed so
nobody expects native engine performance or behaviour.

## Platform limits

- Linux x86_64 only. The r14 hybrid preview requires glibc 2.38+.
- Not verified on physical handheld hardware or with a physical mouse.
- Full playthrough untested.

## Verification level

Only the parts of the game covered by the verification traces have been checked
against reference emulators (boot, title, kid selection, opening scenes and the first
stretch of gameplay — see [Milestones](Milestones)). Later rooms, cutscenes and
endings have not been traced, so differences there are possible. If something looks or
sounds wrong, please [report it](https://github.com/Blizz127/Maniac-Mansion/issues).

## ROM acceptance

Only *Maniac Mansion (USA)* No-Intro dumps (or clean dumps with a different iNES
header) are accepted. Other regions and modified ROMs are not supported yet.

## Reporting

Use the [issue tracker](https://github.com/Blizz127/Maniac-Mansion/issues). Include
the release tag, your distribution, and what you expected versus what happened.
