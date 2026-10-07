# FAQ

**Do I need my own ROM?**
Yes. No release or repository file contains game data. You need your own *Maniac
Mansion (USA)* NES cartridge dump (No-Intro, 262,160 bytes). See
[Installation and Setup](Installation-and-Setup).

**Is this an emulator? Is it native?**
It is a **hybrid**. The window, input, mouse, display, audio output and options are
native PC code, but the game itself (scripts, walking, rendering, sound driver) still
runs the original 6502 program through a built-in CPU interpreter using your ROM.
Converting the engine to native code is work in progress and is not part of the public
builds yet. We say this plainly so expectations match reality.

**What are Original and Enhanced mode?**
Original (the default on every boot) is the unchanged retail game. Enhanced is opt-in
at the boot chooser and adds PC mouse and verb keys, smoother display, palette presets
and quality-of-life options — each defaults to off and is enabled individually. See
[Controls and Options](Controls-and-Options).

**Where are my saves?**
Battery saves live in the application’s per-user save directory, separate from the
installation. The package documentation names the save file `maniac-mansion-usa.sav`.

**Does it cost anything? Is it official?**
No and no. It is a free, non-commercial fan project, not affiliated with or endorsed
by Lucasfilm, LucasArts, Disney, Jaleco or Nintendo. See [Credits](Credits).

**Which platforms are supported?**
Linux x86_64 (glibc 2.38+ for r14). The README describes non-Steam-game setup;
r14’s physical handheld testing is unverified. Check the installed glibc version.

**Can I use a PAL or modified ROM?**
Not yet — only the USA No-Intro dump (a clean dump with a different iNES header is
accepted).

**How do I skip cutscenes?**
With the Enhanced mouse mode, right click (the controller B press). With a
controller, B, as on the NES.

**How do I report a bug?**
[Issue tracker](https://github.com/Blizz127/Maniac-Mansion/issues), with the release
tag and your setup. Note that only the traced parts of the game are verified so far
([Milestones](Milestones)).

**What is the relationship to the decompilation?**
The matching decompilation tooling and address documentation are public in the same
repository; current port development happens privately, with public binary releases at
milestones.

Sources checked 2026-10-07: [README.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/README.md), [docs/port-package.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/docs/port-package.md), [published mm-r14-12c0015d notes](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d).
