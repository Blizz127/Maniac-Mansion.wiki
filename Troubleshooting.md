# Troubleshooting

- **ROM missing:** pass your own `.nes` file to `./launch.sh`, set `MM_ROM`, or use r14’s **FIND MY ROM** option. No ROM is supplied.
- **ZIP/wrong size/header:** extract the `.nes` first. The supported USA dump is 262,160 bytes; truncated files and ZIP archives fail validation.
- **Wrong region/modified ROM:** use your own clean supported USA dump. A different clean iNES header can be accepted by the PRG check; this does not make other regions supported.
- **Cannot open/read ROM:** check that the supplied file exists and can be read. The package contract reports exit 3 for read failures.
- **glibc error:** r14 needs glibc 2.38+, even though the README’s older minimum is 2.34+.
- **Window/audio failure:** the documented package contract reports exit 1 for runtime failures. Run from a terminal and include the exact error; no universal display/audio fix is published.
- **Controller, mouse or later-room problem:** r14’s physical handheld and physical mouse testing and full playthrough are unverified. Report exact reproduction steps rather than assuming a platform-specific fix.

`./launch.sh --check-rom FILE` checks the ROM without starting a window. The documented validator uses codes 2 (missing), 3 (unreadable), 4 (not a supported NES-file format) and 5 (wrong payload). These are the public package contract; r14 release notes do not independently revalidate every legacy diagnostic.

Include tag, distribution, expected/actual behavior and relevant `port.log` output in [Issues](https://github.com/Blizz127/Maniac-Mansion/issues). Remove personal paths; never attach ROMs, extracted assets or saves.

Sources checked 2026-10-07: [README.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/README.md), [docs/port-package.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/docs/port-package.md), [published mm-r14-12c0015d notes](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d).
