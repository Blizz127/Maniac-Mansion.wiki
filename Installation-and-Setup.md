# Installation and Setup

For the **r14 hybrid preview**, use Linux x86_64 with **glibc 2.38+**. SDL2 is bundled. Older milestones and the current README say glibc 2.34+, but r14’s release-specific minimum is higher. Check your distribution’s version; a SteamOS/Bazzite label alone does not prove compatibility.

1. Download `maniac-mansion-port-mm-r14-12c0015d-linux-x86_64.tar.gz` and optionally `SHA256SUMS` from [r14](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d).
2. Extract it into a writable directory: `tar xzf maniac-mansion-port-mm-r14-12c0015d-linux-x86_64.tar.gz`.
3. Supply your own **Maniac Mansion (USA) NES ROM**, a 262,160-byte `.nes` file. Extract ZIPs first. Clean dumps with another iNES header are accepted; other regions or modified ROMs are unsupported.
4. Enter the extracted package folder and run `./launch.sh "/path/to/Maniac Mansion (USA).nes"`. You can also use **FIND MY ROM** in the launcher. The ROM is checked before launch and never uploaded.

The documented launcher remembers the ROM. `MM_ROM` can specify it, and `./launch.sh --check-rom FILE` validates it without opening the game. The package's `config.example.ini` describes configuration defaults. Battery saves and `port.log` are stored in per-user application directories, separate from the installation.

On Steam Deck/Bazzite, the README describes adding `launch.sh` as a non-Steam game. For r14 this is setup guidance; physical handheld and physical mouse testing are not verified in the release notes.

Original mode is the default each boot. Enhanced is opt-in, and every enhancement starts OFF; see [[Controls and Options]].

**Build from source:** the public repository contains the matching decompilation baseline; inherited `port/` sources are historical and do not reproduce the current release. With Python 3, Make, cc65 and your own USA ROM at `rom/original.nes`, follow [the decomp guide](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/docs/decomp.md):

```sh
make identify
make
make test
```

A byte-matching rebuilt ROM is a reconstruction result, not proof of a finished native engine. Keep generated ROMs, assembly and extracted content local.

Sources checked 2026-10-07: [README.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/README.md), [docs/port-package.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/docs/port-package.md), [docs/decomp.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/docs/decomp.md), [published mm-r14-12c0015d notes](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d).
