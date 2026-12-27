# asdk-mint-design-theme

The reusable design system extracted from the [VoxTether](https://github.com/theonlyasdk/VoxTether) Android app (v0.4.5, Jetpack Compose / Material 3). Hand `DESIGN.md` (along with `tokens.json` and `fonts/`) to another coding agent when building a new app so it matches the same colors, typography, spacing, components, and spring animations.

## Contents

- `DESIGN.md` — full plain-language specification (colors, OLED mode, fonts, type scale, spacing, radii, icons, drawables, animations, spring values, component blueprints, 6 waveform styles, quirks, and checklist).
- `tokens.json` — raw light/dark palette, corner radius, spacing, type, and motion tokens.
- `fonts/` — `instrument_sans.ttf` (variable, `wght` 400–700 / `wdth` 75–100), `instrument_serif.ttf` (static 400), and `OFL.txt`.
- `drawables/` — reference vector icons (`waveform.xml`, `waveform_monochrome.xml`, `stop.xml`, `launcher.xml`) and the `connection_guide.png` illustration showing the matching 3-color editorial print style.
- `screenshots/` — reference Android captures from VoxTether.

## How to use

1. Copy `tokens.json`, `fonts/instrument_sans.ttf`, `fonts/instrument_serif.ttf`, and `fonts/OFL.txt` into your project.
2. Give your agent `DESIGN.md` (and optionally `screenshots/` for visual reference).
3. Ask it to follow `DESIGN.md` while replacing app-specific copy, screens, and icons.

## Reference screenshots

Screenshots are captured from VoxTether Android builds (a few labels and small details have evolved slightly since capture; `DESIGN.md` always describes the latest code):

| Home (idle) | Home (live, Bars) | Home (live, Dots) | Home (live, Ribbon) |
| --- | --- | --- | --- |
| ![](screenshots/home-idle.png) | ![](screenshots/home-live-bars.png) | ![](screenshots/home-live-dots.png) | ![](screenshots/home-live-ribbon.png) |

| Settings | Top bar scroll fade | Bottom sheet picker | Confirm dialog |
| --- | --- | --- | --- |
| ![](screenshots/settings.png) | ![](screenshots/settings-scroll-fade.png) | ![](screenshots/bottom-sheet-picker.png) | ![](screenshots/dialog-confirm.png) |

| Guide & segmented pill | Policy page |
| --- | --- |
| ![](screenshots/guide.png) | ![](screenshots/policy-page.png) |

## Licenses

- Fonts in `fonts/` (`Instrument Sans`, `Instrument Serif`) are licensed under the SIL Open Font License 1.1 (`fonts/OFL.txt`).
