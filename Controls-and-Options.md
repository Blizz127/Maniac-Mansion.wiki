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

## Dev menu

An optional dev menu (fast-forward speed, screenshots, quick save and load, display
options) is off by default. Start the port with `MM_DEV_MENU=1`, then press F8, or
Back+Start on the same controller.
