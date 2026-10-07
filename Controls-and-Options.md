# Controls and Options

## Keyboard and controller

| | Keyboard | Controller |
| --- | --- | --- |
| D-pad | arrows | D-pad / left stick |
| A / B | X / Z | A / B (or X) |
| Start / Select | Enter / Right Shift | Start (Menu) / Back (View) |
| Fast-forward | F6 on/off, Backspace hold | L3 on/off, R3 hold |
| Screenshot | F10 | |
| Fullscreen | Alt+Enter | |
| Quit | Esc | |
| Options menu | F8 | Back+Start |

## Mouse mode (Enhanced, opt-in)

Turn on **MOUSE + VERB KEYS** under Options → Enhancements (menu: F8, or Back+Start
on a controller):

- **Left click** = A — walk/select
- **Right click** = B — in cutscenes it is the controller B press, which skips
  cutscenes exactly as on the NES
- **Middle click** = Start — same as Enter
- Hold the left button to keep walking

## Verb keys (Enhanced, opt-in)

Direct verb selection from the keyboard: W P L G O C U E R N F K; **Q / Shift+Q**
cycle through verbs.

## Modes and options

- **Original mode** (default every boot): the retail game, unchanged.
- **Enhanced mode** (opt-in at the boot chooser): PC mouse + verb keys, smoother
  display, palette presets and quality-of-life options. **Every option defaults to
  OFF**; turn them on individually in the menu (F8) → Options → Enhancements.
- The out-of-the-box defaults reproduce the original game on an NTSC console: 8:7
  pixels at an integer scale, no filters, no enhancements.
- All options with their defaults are documented in `config.example.ini` in the
  package.

## Version-specific menu

In r14, open the Options/Enhancements menu with **F8** or **Back+Start** on a controller. Enhanced mode is opt-in and its options start OFF. The README’s older `MM_DEV_MENU=1` instructions and r2’s default-on dev-menu description belong to earlier configurations; they do not establish r14’s menu defaults.

Sources checked 2026-10-07: [README.md](https://github.com/Blizz127/Maniac-Mansion/blob/b0da26f9480cf19d034fb25f146bdd1cc6c8c15f/README.md), [published mm-r14-12c0015d notes](https://github.com/Blizz127/Maniac-Mansion/releases/tag/mm-r14-12c0015d).
