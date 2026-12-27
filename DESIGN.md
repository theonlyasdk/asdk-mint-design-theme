# VoxTether Android Design System

This document captures the full visual and motion design system of the VoxTether Android app (v0.4.5, Jetpack Compose / Material 3) in plain, exact terms. Hand this file to another agent when building a new app so it looks, feels, and moves the same way. Replace only app-specific words, screens, icons, and illustrations.

Extracted from the VoxTether Android app (`tokens.json`, `fonts/`, `drawables/`, and VoxTether's Compose UI source).

To get a 100% match in another project, copy these four files alongside your app code if possible:
- `tokens.json`
- `fonts/instrument_sans.ttf`
- `fonts/instrument_serif.ttf`
- `fonts/OFL.txt` (required font license)

Reference captures are in `screenshots/`. Note that a few screenshots are from slightly earlier builds (for example, older hero text, circular back button, or `Disconnect desktop` button); `DESIGN.md` reflects the exact latest code.

---

## 1. Overall Look and Design Choices

- Calm, minimal, editorial utility look: soft mint-white paper in light mode, deep pine-charcoal in dark mode, pure black option for OLED screens.
- Flat depth model: no drop shadows on cards, rows, or the bottom dock, and no Material 3 tonal elevation tint (`surfaceTint = Transparent`). Depth comes only from stepping between `background`, `surface`, `alternate`, and `border`.
- One brand hue family (forest green in light mode, soft mint in dark mode), paired with one teal "live/active" hue and one muted/soft red for errors and destructive actions.
- High-contrast font pairing: tall, refined serif (`Instrument Serif`, regular weight only) for titles and headlines; clean neutral sans (`Instrument Sans`) for everything else.
- Outlined icons only. Every icon in the app uses `Icons.Outlined.*` or `Icons.AutoMirrored.Outlined.*` (never filled, rounded, sharp, or two-tone).
- Rounded geometry everywhere: pill buttons (`24dp` radius, morphing softer on press), pill bottom dock (`100dp`), rounded grouped cards (`18dp` outer radius with `2dp` gaps between rows), large rounded sheets and dialogs (`32dp`).
- Soft tactile motion: spring physics for presses, morphs, sliding tabs, and page pushes; short fades for text swaps; live 60fps smooth canvas visualizers.
- Edge-to-edge layout with transparent status bar and navigation bar, respecting `WindowInsets.safeDrawing`.
- Floating transparent top app bar: scrollable content slides underneath a painted vertical background fade instead of hitting a hard header bar or divider line.
- Single hub screen with a centered hero block and a pinned floating pill dock at the bottom. Subpages slide in from the right in a stack with Android predictive back support.
- Plain, quiet copy: sentence case, short sentences, calm tone, tabular figures (`tnum`) on all changing numbers so text never jitters horizontally.
- Respects system reduce-motion settings (`MotionDurationScale.scaleFactor == 0f`) for continuous animations.

---

## 2. Colors

### Core Palette Tokens

| Token | Light | Dark | Dark + OLED | Typical use |
| --- | --- | --- | --- | --- |
| `background` | `#F2F8F5` | `#111715` | `#000000` | Screen background, sheet background, gap between grouped rows, scroll fade |
| `surface` | `#FFFFFF` | `#1C2421` | `#1A221F` | Cards, grouped setting rows, floating dock, segmented tab track |
| `alternate` | `#E4EFEA` | `#28332F` | `#28332F` | Dialog containers, error/muted containers, code blocks, subtle fills |
| `border` | `#D2E2DA` | `#36443E` | `#36443E` | Dock `1dp` border, horizontal dividers |
| `ink` | `#172921` | `#F0F6F2` | `#F0F6F2` | Primary text, primary icons, text on container tints |
| `muted` | `#52675D` | `#A6B6AE` | `#A6B6AE` | Secondary text, subtitles, section headers, outlines, inactive icons |
| `accent` | `#08684D` | `#89E6BF` | `#89E6BF` | Primary buttons, active tab pill, hero icon, selected checkmarks, links, primary headings in docs |
| `accentContainer` | `#D3EEE2` | `#244638` | `#244638` | Tonal buttons, unmuted mute button, selected quality row, guide icon circles |
| `danger` | `#A4262C` | `#FFABA9` | `#FFABA9` | Errors, destructive button fill, muted state text/icon, delete icon, 0 dBFS peak warning |
| `live` | `#006960` | `#63D9CC` | `#63D9CC` | Active stream status text, secondary gradient color in waveforms |
| `onInk` | `#FFFFFF` | `#0D241B` | `#0D241B` | Text/icons on `accent`, `live`, and `danger` solid fills |

Important OLED detail: in Dark + OLED mode, only `background` (and `surfaceContainerLowest`) turns `#000000`, and `surface` (and `surfaceContainer`, `surfaceContainerLow`) shifts slightly darker from `#1C2421` to `#1A221F` so cards still separate cleanly from black without harsh contrast. `alternate` (`#28332F`) and `border` (`#36443E`) stay unchanged.

### Material 3 ColorScheme Mapping

Apply this exact mapping on top of `lightColorScheme()` or `darkColorScheme()`:

| Material 3 slot | Maps to token | Light | Dark | Dark + OLED |
| --- | --- | --- | --- | --- |
| `primary` | `accent` | `#08684D` | `#89E6BF` | `#89E6BF` |
| `onPrimary` | `onInk` | `#FFFFFF` | `#0D241B` | `#0D241B` |
| `primaryContainer` | `accentContainer` | `#D3EEE2` | `#244638` | `#244638` |
| `onPrimaryContainer` | `ink` | `#172921` | `#F0F6F2` | `#F0F6F2` |
| `secondary` | `accent` | `#08684D` | `#89E6BF` | `#89E6BF` |
| `onSecondary` | `onInk` | `#FFFFFF` | `#0D241B` | `#0D241B` |
| `secondaryContainer` | `accentContainer` | `#D3EEE2` | `#244638` | `#244638` |
| `onSecondaryContainer` | `ink` | `#172921` | `#F0F6F2` | `#F0F6F2` |
| `tertiary` | `live` | `#006960` | `#63D9CC` | `#63D9CC` |
| `onTertiary` | `onInk` | `#FFFFFF` | `#0D241B` | `#0D241B` |
| `tertiaryContainer` | `alternate` | `#E4EFEA` | `#28332F` | `#28332F` |
| `onTertiaryContainer` | `live` | `#006960` | `#63D9CC` | `#63D9CC` |
| `background` | `background` | `#F2F8F5` | `#111715` | `#000000` |
| `onBackground` | `ink` | `#172921` | `#F0F6F2` | `#F0F6F2` |
| `surface` | `surface` | `#FFFFFF` | `#1C2421` | `#1A221F` |
| `onSurface` | `ink` | `#172921` | `#F0F6F2` | `#F0F6F2` |
| `surfaceVariant` | `alternate` | `#E4EFEA` | `#28332F` | `#28332F` |
| `onSurfaceVariant` | `muted` | `#52675D` | `#A6B6AE` | `#A6B6AE` |
| `outline` | `muted` | `#52675D` | `#A6B6AE` | `#A6B6AE` |
| `outlineVariant` | `border` | `#D2E2DA` | `#36443E` | `#36443E` |
| `error` | `danger` | `#A4262C` | `#FFABA9` | `#FFABA9` |
| `onError` | `onInk` | `#FFFFFF` | `#0D241B` | `#0D241B` |
| `errorContainer` | `alternate` | `#E4EFEA` | `#28332F` | `#28332F` |
| `onErrorContainer` | `danger` | `#A4262C` | `#FFABA9` | `#FFABA9` |
| `surfaceTint` | transparent | `Transparent` | `Transparent` | `Transparent` |
| `surfaceContainerLowest` | `background` | `#F2F8F5` | `#111715` | `#000000` |
| `surfaceContainerLow` | `surface` | `#FFFFFF` | `#1C2421` | `#1A221F` |
| `surfaceContainer` | `surface` | `#FFFFFF` | `#1C2421` | `#1A221F` |
| `surfaceContainerHigh` | `alternate` | `#E4EFEA` | `#28332F` | `#28332F` |
| `surfaceContainerHighest` | `alternate` | `#E4EFEA` | `#28332F` | `#28332F` |

Notice how `primary` and `secondary` intentionally share `accent` and `accentContainer`. Because `AlertDialog` reads `surfaceContainerHigh` in Material 3, dialogs automatically render on `alternate` (`#E4EFEA` light / `#28332F` dark), slightly lifted above `surface` and `background`.

### Semi-Transparent Overlays and Asset Colors

- Armed dock left transport chip background: `surfaceVariant` at `0.55` alpha (`#E4EFEA` light / `#28332F` dark).
- Update dialog release notes box: `surfaceVariant` at `0.50` alpha.
- Markdown quote left bar: `primary` at `0.60` alpha.
- `pageScroll` top fade gradient (from `background` alpha `1.00` down to `0.00`): see Section 4.
- System window startup background (`res/values/styles.xml` and `res/values-night/styles.xml`): `#F2F8F5` light (`windowLightStatusBar = true`), `#111715` dark (`windowLightStatusBar = false`).
- Launcher adaptive icon background (`launcher.xml`): `#09251E` (deep forest green).
- Brand waveform icon stroke (`waveform.xml`): `#89E6BF` (dark-mode mint).
- Monochrome icon and notification stop icon: `#FFFFFF`.
- Guide illustration (`connection_guide.png`) palette: dark forest background `#0F1815` / `#101815`, botanical leaf green `#253E2D`, pale sage-cream highlights `#C1CFA5`.

### Theme Modes and System Bars

- Three user-selectable modes stored under preference `"theme"`: `"system"` (default), `"light"`, `"dark"`.
- Separate boolean toggle `"oled"` (default `false`) enables pure black background when dark mode is active.
- Summary label format: `"System"`, `"Light"`, `"Dark"`, or `"System · OLED"` / `"Dark · OLED"` (never append `· OLED` when light mode is forced).
- System bars use `enableEdgeToEdge(...)` with fully transparent status bar and navigation bar; switch between `SystemBarStyle.dark(TRANSPARENT)` and `SystemBarStyle.light(TRANSPARENT, TRANSPARENT)` whenever `dark` changes.

---

## 3. Fonts and Typography

### Font Files

Both fonts are open-source (SIL Open Font License 1.1, see `fonts/OFL.txt`).

- `instrument_serif.ttf` (70 KB): **static Regular (400) font**. Never bold it (no faux bold). Used only for display headlines, top app bar titles, bottom sheet titles, and document/policy section headings.
- `instrument_sans.ttf` (194 KB): **variable font** with two axes:
  - `wdth`: `75.0` to `100.0` (default `100.0`)
  - `wght`: `400.0` to `700.0` (default `400.0`)
  - Note: in VoxTether Android, Compose loads `Font("instrument_sans.ttf", context.assets)` as one font entry. In a new app, if you want guaranteed crisp 500 (Medium) and 600 (SemiBold) weights across all Android versions and web/iOS builds, explicitly bind the `wght` variation axis (e.g., Compose `FontVariation.Settings(FontVariation.weight(500))`, or CSS `@font-face` with `font-weight: 400 700`).

If you ever cannot bundle the TTF files, keep the pairing rule: high-contrast condensed editorial serif for `headlineLarge` and `titleLarge`, clean geometric-humanist sans for UI text.

### Type Scale

All explicitly overridden slots use `letterSpacing = 0.sp`:

| Slot | Font family | Size | Line height | Weight | Where used |
| --- | --- | --- | --- | --- | --- |
| `headlineLarge` | Instrument Serif | `40sp` | `49sp` | Regular (400) | Home hero status headline (`Ready to stream`, `You’re live`, etc.) |
| `titleLarge` | Instrument Serif | `24sp` | M3 default (`28sp`, not overridden) | Regular (400) | Top bar app/page title, bottom sheet titles, policy section headings |
| `titleMedium` | Instrument Sans | `16sp` | `22sp` | Medium (500) | Guide step titles, quality option titles, update version comparison, markdown h1/h2 (with SemiBold) |
| `titleSmall` | Instrument Sans | `15sp` | `20sp` | Medium (500) | Markdown h3/h4 (with SemiBold) |
| `bodyLarge` | Instrument Sans | `16sp` | `22sp` | Regular (400) | Default Material text, policy body paragraphs, settings row main labels |
| `bodyMedium` | Instrument Sans | `16sp` | `21sp` | Regular (400) | Guide step descriptions, mic peak row (`Mic peak` / `-19 dBFS`) |
| `bodySmall` | Instrument Sans | `15sp` | `19sp` | Regular (400) | Default `MarkdownText` body text |
| `labelLarge` | Instrument Sans | `15sp` | `20sp` | Regular (400) | Section headers, row descriptions, button text, stream card metrics, quality specs, helper text |
| `labelMedium` | Instrument Sans | `13sp` | `18sp` | Regular (400) | Markdown code blocks (with `FontFamily.Monospace`) |
| `labelSmall` | Instrument Sans | `12sp` | `16sp` | Regular (400) | Small labels |

One-off typography overrides in the app:
- Connection guide headline: `headlineLarge.copy(fontSize = 33.sp, lineHeight = 39.sp)` (Instrument Serif, centered).
- Segmented tab labels (`Wi-Fi` / `USB`) and dock transport label: `labelLarge.copy(fontWeight = FontWeight.Medium)`.
- Update dialog target version (`vX.Y.Z`): `titleMedium.copy(fontWeight = FontWeight.SemiBold, fontFeatureSettings = "tnum")`.
- Markdown headings: h1/h2 use `titleMedium` + `SemiBold`; h3/h4 use `titleSmall` + `SemiBold`.
- Markdown inline code and fenced code blocks use `FontFamily.Monospace`.

Un-overridden Material 3 slots (important quirk):
- `displayLarge`, `displayMedium`, `displaySmall`, `headlineMedium`, and `headlineSmall` are NOT overridden in VoxTether's `Typography(...)`, so they inherit Material 3's default system sans-serif.
- Because Compose `AlertDialog` uses `headlineSmall` for its `title` slot, dialog titles currently render in system sans-serif (`24sp` Regular), NOT Instrument Serif. Decide intentionally whether to keep that (100% match to VoxTether) or override `headlineSmall` with Instrument Serif.

### Numeric and Punctuation Details

- Always set `fontFeatureSettings = "tnum"` (tabular numbers) on numbers that change or line up: mic peak (`-19 dBFS`), audio format summary, latency (`Connection latency 19 ms`), version labels, download size, and download speed.
- Use typographic punctuation:
  - Curly apostrophe: `’` (e.g., `You’re live`, `Couldn’t`, `Don’t show again`)
  - Middle dot separator with spaces: ` · ` (e.g., `48 kHz · 16-bit · Stereo`)
  - Ellipsis character: `…` (e.g., `Looking for clients…`, `Checking for updates…`)
  - True minus sign for negative numbers: `−∞`
  - En-dash for missing values: `–` (e.g., `Connection latency – ms`)
  - Arrow in instructions: `→` (e.g., `Connection → Wi-Fi`)

---

## 4. Spacing, Dimensions, and Layout

### Base Spacing Tokens (`tokens.json`)

| Token | Value | Use |
| --- | --- | --- |
| `small` | `8dp` | Standard tight spacing |
| `medium` | `16dp` | Card internal padding, bottom sheet horizontal padding |
| `large` | `18dp` | Screen horizontal page padding, bottom padding of sheets/guide |
| `xlarge` | `32dp` | Large spacing token (available in `tokens.json`) |

### Exact Hardcoded Dimensions

- **Screen horizontal padding** (all pages inside `PageStack`): `18dp`
- **Floating top bar height** (`AppBarHeight`): `62dp`
- **Top bar icon buttons**: `48dp × 48dp` touch target (with matching `48dp` trailing `Spacer` on subpages so titles stay dead-center)
- **Scroll viewport top padding** (`pageScroll()`): `AppBarHeight + 10dp` = `72dp`
- **Scroll top fade height**: `AppBarHeight + 20dp` = `82dp`
  - Vertical gradient stops (using `background` color):
    - `0.00` → alpha `1.00`
    - `0.32` → alpha `0.97`
    - `0.55` → alpha `0.88`
    - `0.80` → alpha `0.32`
    - `1.00` → alpha `0.00`
  - Draw this fade inside `onDrawWithContent` *after* `drawContent()` on the scrolling content itself, while the top bar sits above it at `zIndex(1f)`. This dissolves scrolling text smoothly while keeping icons and the title crisp.
- **Page bottom padding**:
  - Settings, App theme, Technical details: `24dp`
  - Policy / long-form pages: `28dp`
  - Connection guide: `18dp`
  - Modal bottom sheet inner column: `16dp` horizontal, `18dp` bottom
- **Home screen hero block**: vertical padding `28dp`, vertically centered (`Arrangement.Center`), horizontally centered (`Alignment.CenterHorizontally`)
  - Status icon box: `56dp × 56dp` (waveform icon is `56dp`; searching spinner is `27dp` with `2dp` stroke)
  - Gap icon → headline: `14dp`
  - Gap headline → subtitle: `8dp`
  - Subtitle max width: `285dp`
  - Gap subtitle → quality text button: `24dp`
  - Gap before Wi-Fi action button: `8dp`
  - Scan message padding: `12dp`
  - Gap before live stream card: `20dp`
- **Live stream card** (`Surface`, `shapes.medium`):
  - Internal padding: `16dp`
  - Status text row height: `24dp`
  - Gap → waveform: `8dp`
  - Live waveform height: `112dp`
  - Peak row height: `24dp`
  - Gap → metrics: `8dp`
  - Format summary row height: `22dp`
  - Latency row height: `22dp`
  - Gap → mute button: `8dp`
- **Floating bottom dock (`HostingDock`)**:
  - Outer vertical margin: `14dp` top and bottom
  - Inner padding: `7dp` all sides
  - Border: `1dp` `outlineVariant`
  - Gap between left and right buttons: `8dp`
  - Minimum button height: `48dp`
  - Left button width (idle): `40%` of `(totalWidth - 8dp)`
  - Left button width (armed): `48dp` square icon-only circle/pill
  - Left button icon size: `20dp`
  - Left button horizontal padding: `12dp * labelReveal`
- **Buttons (`ActionButton`, `MuteButton`)**:
  - Min height: `48dp`
  - Content padding: `12dp` horizontal, `9dp` vertical
  - Leading icon size: `18dp`, gap before label: `8dp`
  - Single-line label (`maxLines = 1`, `softWrap = false`, `overflow = Ellipsis`)
  - Dialog stacked buttons: `8dp` gap (standard pairing/update dialogs) or `2dp` gap (split-pill scanner/forget dialogs)
- **Grouped rows (`RowGroup` / `SettingsRow`)**:
  - Gap between rows: `2dp` (lets `background` peek through as crisp separators)
  - Section title padding: `start = 12dp`, `top = 16dp`, `bottom = 8dp`
  - Row min height: `56dp`
  - Row padding: `14dp` horizontal, `12dp` vertical
  - Gap between leading icon, text column, trailing slot: `12dp`
  - Leading icon size: `21dp`
  - Quality sheet group spacing (between active streaming box and options): `14dp`
  - Visualization picker row: `12dp` vertical / `14dp` horizontal padding, `10dp` gap above `52dp`-tall waveform preview
- **Connection guide**:
  - Hero illustration: max width `510dp`, full width, aspect ratio `2.4:1` (`1942 × 809`)
  - Headline vertical padding: `12dp`
  - Segmented tab track: `5dp` inner padding, `46dp` inner height (`56dp` total height), `4dp` gap between the two equal tabs, tab icon `19dp`, gap `8dp`
  - Gap below tabs: `10dp`
  - Step row vertical padding: `11dp`, horizontal gap `14dp`
  - Step icon badge: `40dp` circle with `9dp` icon padding (icon is `22dp`)
  - Step title → description gap: `3dp`
  - Conditional tonal button ("Open USB settings"): standard M3 `FilledTonalButton` (pill, `18dp` icon, `8dp` gap), full width with `start = 54dp` indent (lines up with step text)
  - Primary bottom button: standard M3 `Button` (pill, `24dp` icon, `8dp` gap), `top = 12dp`, min height `50dp`
- **Policy / document pages**:
  - Heading row: `top = 18dp`, `bottom = 6dp`, icon `21dp`, gap `9dp`
- **Dialogs**:
  - Scanner camera preview: full width, `aspectRatio(1f)` square
  - Scanner text column spacing: `14dp`
  - Version mismatch text spacing: `12dp`; checkbox row `4dp` vertical padding, `8dp` gap
  - Update dialog text spacing: `10dp`; checking spinner box `24dp` vertical padding; version arrow `16dp` with `8dp` gap; release notes max height `220dp` with `12dp` padding
  - Markdown block spacing: `6dp`; bullet/numbered indent `12dp` per level (max 3); bullet gap `8dp`; numbered gap `6dp`; heading extra top padding `4dp` (except first block); quote bar width `3dp`, gap `8dp`, vertical padding `2dp`; code block padding `10dp`

---

## 5. Corner Radii and Shapes

### Material 3 Shapes Mapping (`tokens.json`)

| Slot | Token | Radius | Where used |
| --- | --- | --- | --- |
| `small` | `field` | `13dp` | Waveform box clip, checkbox row ripple clip, update release notes box |
| `medium` | `card` | `18dp` | `RowGroup` outer clip, live stream card, connection guide illustration |
| `large` | `card` | `18dp` | Large card surfaces |
| `extraLarge` | `sheet` | `32dp` | `ModalBottomSheet` top corners, `AlertDialog` container corners |
| (dock) | `pill` | `100dp` | Outer `HostingDock` capsule |

### Exact Component Corner Overrides

| Component | Default / resting | Alternate / pressed |
| --- | --- | --- |
| `HostingDock` outer capsule | `100dp` | Same |
| `ActionButton` (standard pill) | `24dp` all corners | `16dp` all corners while pressed |
| Split-pill top button (`2dp` gap pair) | top `22dp`, bottom `4dp` | top `16dp`, bottom `6dp` while pressed |
| Split-pill bottom button (`2dp` gap pair) | top `4dp`, bottom `22dp` | top `6dp`, bottom `16dp` while pressed |
| Dock left transport pill | `24dp` (idle) | `16dp` while pressed (idle only) |
| `MuteButton` | `24dp` (unmuted) | `16dp` (muted), `14dp` while pressed |
| Segmented tab track & thumb | Full pill (`CircleShape`) | Same |
| Guide step icon badge | Circle (`CircleShape`) | Same |
| QR camera preview box | `20dp` | Same |
| Markdown code block | `8dp` | Same |
| Markdown quote vertical bar | `2dp` | Same |
| `RowGroup` inner row seams | `0dp` (clipped only at outer `18dp` box) | Same |

---

## 6. Icons and Custom Graphics

### Icon Rule

Use Material **Outlined** icons everywhere: `Icons.Outlined.*` and `Icons.AutoMirrored.Outlined.*` for directional icons (`ArrowBack`, `ArrowForward`, `HelpOutline`, `OpenInNew`). Never mix in Filled, Rounded, Sharp, or TwoTone icons.

Standard sizes:
- Hero icon: `56dp` (`primary` tint)
- Top bar icons: `24dp` (default)
- Guide step icon inside `40dp` circle: `22dp` (`primary` tint)
- List rows, policy headings, picker rows: `21dp` (`onSurface`, or `primary` for policy headings and active quality row, `error` for delete trailing icon)
- Dock transport pill icon: `20dp`
- Segmented tab icon: `19dp`
- Action and mute button icons: `18dp` (note: guide bottom button uses default `24dp` check icon)
- Switch thumb icons (`Check` when on, `Close` when off): `14dp`
- Update dialog version arrow: `16dp` (`onSurfaceVariant`)

### Custom Vector Drawables (Verbatim)

Brand waveform mark (`waveform.xml`, `24×24` viewport, 7 vertical rounded bars):
```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp" android:height="24dp"
    android:viewportWidth="24" android:viewportHeight="24">
    <path
        android:pathData="M2,11v2 M5.3,7v10 M8.6,3v18 M12,8v8 M15.4,5v14 M18.7,9v6 M22,11v2"
        android:strokeColor="#89E6BF"
        android:strokeWidth="2.1"
        android:strokeLineCap="round"
        android:strokeLineJoin="round"
        android:fillColor="#00000000"/>
</vector>
```

Monochrome waveform mark (`waveform_monochrome.xml`): same path, `strokeColor="#FFFFFFFF"`.

Stop icon (`stop.xml`, `24×24` viewport, rounded square for notifications):
```xml
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="24dp" android:height="24dp"
    android:viewportWidth="24" android:viewportHeight="24">
    <path
        android:fillColor="#FFFFFFFF"
        android:pathData="M7,6h10a1,1 0,0 1,1 1v10a1,1 0,0 1,-1 1H7a1,1 0,0 1,-1 -1V7a1,1 0,0 1,1 -1z"/>
</vector>
```

Adaptive launcher icon (`launcher.xml`):
- Background: solid `#09251E`
- Foreground: `waveform.xml` with `28%` inset
- Monochrome: `waveform_monochrome.xml` with `28%` inset

### Illustration Style (`connection_guide.png`)

The app uses one decorative banner illustration (`1942 × 809`, aspect `2.4:1`, clipped to `18dp` rounded corners, max width `510dp`). Its visual style matches the palette:
- Woodblock / editorial risograph print look with subtle stippled dot shading and crisp ink outlines.
- Flat dark forest background (`#0F1815` / `#101815`).
- Deep botanical green fills (`#253E2D`) for leaves and shadows.
- Pale sage-cream highlights (`#C1CFA5`) for devices, small stars/sparkles, musical notes, and leaves.
- Balanced left-to-right composition (phone on left, waveform flow across middle, laptop on right, leafy sprigs framing both ends).

Keep any new illustrations in this same 3-color editorial botanical print style.

### Foreground Notification

Uses `IMPORTANCE_LOW`, small icon `waveform.xml`, title `"VoxTether"`, short status line, ongoing flag, tap-to-open intent, and one `"Stop"` action using `stop.xml`.

---

## 7. Animations and Motion

### Timing Note

`tokens.json` declares a general motion token: `duration: 220ms`, `easing: cubic-bezier(0.2, 0, 0, 1)`.
In the Android Kotlin code, `tween(...)` calls do not pass a custom easing parameter, so Compose uses its default `FastOutSlowInEasing` (`cubic-bezier(0.4, 0, 0.2, 1)`). If you build in CSS/web or another framework, use springs matching the constants below for interactive motion and `cubic-bezier(0.2, 0, 0, 1)` (or `cubic-bezier(0.4, 0, 0.2, 1)`) for simple fades and color tweens.

### Spring Presets Used Across the App

Jetpack Compose constants translated to exact numbers (so you can recreate them in Flutter, SwiftUI, React Native, or CSS spring libraries):

| Name used in code | Damping ratio | Stiffness | Feel | Where used |
| --- | --- | --- | --- | --- |
| `spring(NoBouncy, 420f)` | `1.0` | `420` | Crisp, zero bounce | `PageStack` push, pop, and predictive-back cancel |
| `spring(NoBouncy, MediumLow)` | `1.0` | `400` | Smooth settle, zero bounce | Hero `animateContentSize`, `AnimatedVisibility` expand/shrink, guide horizontal slide-in, default `spring()` color morphs |
| `spring(NoBouncy, Medium)` | `1.0` | `1500` | Fast, firm, zero bounce | Button row `animateContentSize`, button label swap `SizeTransform`, sending CTA expand/shrink |
| `spring(0.88f, MediumLow)` | `0.88` | `400` | Barely perceptible overshoot | `HostingDock` idle-to-armed morph, `ConnectionGuide` sliding tab pill |
| `spring(MediumBouncy, Medium)` | `0.5` | `1500` | Playful quick bounce | Press scale (`0.95`), corner radius morph on press/mute, icon swap scale-in pop (`0.78 -> 1.0` or `0.8 -> 1.0`) |

### Every Animation in the App

#### Page navigation (`PageStack.kt`)
- New page starts at `offset = 1.0` (100% width to the right) and animates to `0.0` with `spring(1.0, 420)`.
- Page underneath reacts live to the top page (`cover = 1.0 - top.offset`):
  - `translationX = width * (page.offset - cover * 0.25)` (slides left by up to 25% of screen width)
  - `alpha = 1.0 - cover * 0.35` (dims smoothly to `0.65` opacity)
- Back navigation uses Android `PredictiveBackHandler`:
  - While dragging, snaps top page `offset` to gesture `progress` (`0..1`).
  - On commit, animates `offset` to `1.0` with `spring(1.0, 420)`, then removes page from stack.
  - On cancel, animates `offset` back to `0.0` with `spring(1.0, 420)`.
- Every page paints opaque `background` and swallows all pointer events (even in empty space) so taps never bleed through to covered pages. Covered pages clear accessibility semantics.

#### Press & Morph Buttons (`ActionButton`)
- Press scale: `1.0` → `0.95` using `spring(0.5, 1500)`.
- Top corner radius: `topCorner` (default `24dp`) → `pressedTopCorner` (default `16dp`) using `spring(0.5, 1500)`.
- Bottom corner radius: `bottomCorner` (default `24dp`) → `pressedBottomCorner` (default `16dp`) using `spring(0.5, 1500)`.
- Colors (`container`, `content`, `disabledContainer`, `disabledContent`): `tween(220)`.
- Inner row width: `animateContentSize(spring(1.0, 1500))`.
- Icon swap (`AnimatedContent`): enter `fadeIn(180ms) + scaleIn(0.78, spring(0.5, 1500))`, exit `fadeOut(120ms) + scaleOut(0.78)`, `SizeTransform(clip = false)`.
- Label swap (`AnimatedContent`): enter `fadeIn(200ms) + scaleIn(0.94, spring(1.0, 1500))`, exit `fadeOut(130ms) + scaleOut(0.94)`, `SizeTransform(clip = false, spring(1.0, 1500))`.
- Keeps Material 3 ripple effect in addition to scale and corner morph.

#### `MuteButton`
- Press scale: `1.0` → `0.95` using `spring(0.5, 1500)`.
- Corner radius: `24dp` (unmuted) → `16dp` (muted) → `14dp` (pressed), using `spring(0.5, 1500)`.
- Background color: `secondaryContainer` ↔ `errorContainer`, `spring(1.0, 400)`.
- Content color: `onSecondaryContainer` ↔ `onErrorContainer`, `spring(1.0, 400)`.
- Icon swap and label swap: identical specs to `ActionButton`.
- Keeps Material 3 ripple effect.

#### `HostingDock`
- `armedMorph`: `0.0` (idle) ↔ `1.0` (armed) using `spring(0.88, 400)`.
- `HostingDock` left transport button width interpolates smoothly from `40%` of `(totalWidth - 8dp)` down to `48dp` (minimum width clamped at `46dp` so the `0.88`-damped spring can slightly undershoot without clipping or overlapping).
- Left label reveal: `alpha = (1.0 - armedMorph * 1.65).coerceIn(0, 1)`. Width of the label wrapper also collapses proportionally (`placeable.width * labelReveal`) with `clipToBounds()`, disappearing completely before the circle finishes shrinking.
- Left button press scale (`1.0 -> 0.95`) and corner morph (`24dp -> 16dp`): active only when idle (`!armed`), using `spring(0.5, 1500)`.
- Left button background: `Transparent` (idle) ↔ `surfaceVariant` at `0.55` alpha (armed), `spring(1.0, 400)`.
- Left button foreground: `primary` (idle) ↔ `onSurface` (armed), `spring(1.0, 400)`.
- Left icon swap (`Wifi` ↔ `Usb`): `fadeIn(180ms) + scaleIn(0.78, spring(0.5, 1500))` / `fadeOut(120ms) + scaleOut(0.78)`.
- Left label swap (`"Wi-Fi"` ↔ `"USB"`): vertical slide `fadeIn(180ms) + slideInVertically { it / 4 }` / `fadeOut(120ms) + slideOutVertically { -it / 4 }`.
- Right button is a primary-colored `ActionButton` whose icon, label, and width animate smoothly via the specs above.

#### Home Hero & Stream Card
- Outer hero `Column`: `animateContentSize(spring(1.0, 400))`.
- Hero status icon (`56dp` waveform ↔ `27dp` spinner): `fadeIn(200ms) + scaleIn(0.8, spring(0.5, 1500))` / `fadeOut(140ms) + scaleOut(0.8)`.
- Hero headline swap: `fadeIn(200ms)` / `fadeOut(140ms)`, `SizeTransform(clip = false)`.
- Hero subtitle swap: `fadeIn(200ms)` / `fadeOut(140ms)`, `SizeTransform(clip = false)`.
- Quality button & Wi-Fi CTA block visibility: `fadeIn(200ms) + expandVertically(spring(1.0, 400))` / `fadeOut(140ms) + shrinkVertically(spring(1.0, 400))`.
- Sending state hides Wi-Fi CTA: `fadeIn(180ms) + expandVertically(spring(1.0, 1500))` / `fadeOut(120ms) + shrinkVertically(spring(1.0, 1500))`.
- Live stream card appearance/disappearance: `fadeIn(220ms) + expandVertically(spring(1.0, 400)) + scaleIn(0.96)` / `fadeOut(160ms) + shrinkVertically(spring(1.0, 400)) + scaleOut(0.96)`.
- Stream card status text color (`tertiary` ↔ `error` when muted): `tween(200)`.
- Contextual USB bar visibility: `fadeIn(200ms) + expandVertically(spring(1.0, 400))` / `fadeOut(140ms) + shrinkVertically(spring(1.0, 400))`.
- Contextual USB bar state swap (4 states): `fadeIn(180ms)` / `fadeOut(120ms)`, `SizeTransform(clip = false)`.

#### Segmented Tab Control & Guide Content (`ConnectionGuide.kt`)
- Sliding `primary` pill indicator (`sliderProgress` `0.0 -> 1.0`): `spring(0.88, 400)`.
- Individual tab press scale (`1.0 -> 0.95`): `spring(0.5, 1500)`.
- Tab icon + text tint (`onPrimary` when selected, `onSurface` otherwise): `tween(200)`.
- Ripple is explicitly disabled on tabs (`indication = null`) because the sliding pill and press scale give feedback.
- Content switch between tabs (`AnimatedContent`):
  - Going right (`direction = +1`) enters from `+12%` width, exits to `-8%` width. Going left reverses.
  - Enter: `fadeIn(220ms) + slideInHorizontally(spring(1.0, 400), +12% * dir)`.
  - Exit: `fadeOut(140ms) + slideOutHorizontally(tween(160), -8% * dir)`.
  - `SizeTransform(clip = false)`.

#### Bottom Sheets (`VoxBottomSheet`)
- Always `skipPartiallyExpanded = true` (opens directly to full height, never stops halfway).
- Uses `ModalBottomSheet` with `containerColor = background`, default M3 drag handle, and `32dp` top corners.
- Selecting an option runs `closeWith { action() }`, which awaits `sheetState.hide()` before calling the action (so the close animation plays cleanly instead of popping out instantly).
- Overscroll glow/stretch is turned off inside sheets (`LocalOverscrollFactory provides null`, `overscrollEffect = null`).
- A custom `NestedScrollConnection` consumes leftover upward scroll (`available.y < 0f`) and upward fling velocity so scrolling to the bottom of a long list inside the sheet stays locked instead of fighting the sheet.

#### Haptics & Ripples
- Long-pressing the live waveform triggers `HapticFeedbackType.LongPress` and opens the Visualization picker sheet. Its `combinedClickable` disables ripple (`indication = null`).
- All normal rows (`SettingsRow`), checkboxes, `ActionButton`, `MuteButton`, and `IconButton` keep standard Material 3 ripple.

#### Reduce Motion
- Checks `coroutineContext[MotionDurationScale]?.scaleFactor == 0f`.
- When enabled: live waveform canvas is hidden (peak readout row remains visible); preview waveform canvases in the picker freeze in a clean static sine curve instead of animating.

---

## 8. Component Blueprints

### Floating Top Bar
- `Row`, height `62dp`, full width inside `18dp` horizontal screen padding, `zIndex(1f)`.
- Home screen: Help icon button (`Icons.AutoMirrored.Outlined.HelpOutline`) left, centered `"VoxTether"` (`titleLarge`, Instrument Serif), Settings icon button (`Icons.Outlined.Tune`) right.
- Subpages: Back icon button (`Icons.AutoMirrored.Outlined.ArrowBack`, `48dp`), centered page name (`titleLarge`, Instrument Serif), `48dp` empty `Spacer` right.
- No background fill, no elevation, no divider line. Content scrolls under the `pageScroll()` fade.

### Home Screen Layout
- Full-height column:
  1. Scrollable centered hero area (`weight(1f)`): `56dp` waveform/spinner, `headlineLarge` status, `bodyLarge` muted subtitle (`maxWidth = 285dp`), subtle text button for quality profile (hidden when armed), contextual tonal action button (e.g., `"Start hosting"` / `"Scan PC QR code"` on Wi-Fi), and expanding live stream card (`Surface` on `surface`, `18dp` radius) when connected and streaming.
  2. Optional contextual USB action bar right above the dock.
  3. Pinned `HostingDock` at the bottom (`14dp` vertical margin).

### Floating `HostingDock`
- Full-width `Surface` capsule (`100dp` radius, `surface` color, `1dp` `outlineVariant` border, `7dp` inner padding).
- Two side-by-side controls separated by `8dp`:
  - Left: transport selector chip (`Wi-Fi` / `USB`) showing icon + label in idle (`40%` width, transparent bg, `primary` text/icon), shrinking to `48dp` icon-only chip when armed (disabled, `surfaceVariant` 55% bg, `onSurface` icon).
  - Right: primary `ActionButton` filling remaining width (`primary` bg, `onPrimary` text/icon).

### `ActionButton` Variants
All use `minHeight = 48dp`, `12dp` horizontal / `9dp` vertical padding, `18dp` icon, `8dp` gap, single-line text, press scale `0.95`, corner morph.
- Primary: `ButtonDefaults.buttonColors()` → `primary` bg, `onPrimary` fg (used for main dock button, `Approve`, `Continue`, `Download & install`, `Install Now`, `Open Settings`, `Retry`).
- Tonal: `ButtonDefaults.filledTonalButtonColors()` → `secondaryContainer` bg, `onSecondaryContainer` fg (used for Wi-Fi hero action, scanner buttons, `Cancel` in Forget dialog).
- Text (default of `ActionButton`): `ButtonDefaults.textButtonColors()` → transparent bg, `primary` fg (used for `Decline`, `Close`, `Later`; pass `contentColor = onSurfaceVariant` for quiet secondary actions like quality selector and `USB troubleshooting`).
- Destructive: `containerColor = error`, `contentColor = onError` (used for `Forget all`).
- Stacked split-pill pair (`2dp` vertical gap): top button `22/4` (`16/6` pressed), bottom button `4/22` (`6/16` pressed). Used in Scanner dialog and Forget confirmation dialog.

### `RowGroup`, `Section`, and `SettingsRow`
- `Section`: muted `labelLarge` title (`start = 12dp`, `top = 16dp`, `bottom = 8dp`), followed by `RowGroup`.
- `RowGroup`: `Column` filling width, clipped to `18dp` (`shapes.medium`), `verticalArrangement = spacedBy(2.dp)`.
- `SettingsRow`: full width, `minHeight = 56dp`, `surface` background, `14dp` horizontal / `12dp` vertical padding, `12dp` horizontal spacing:
  - Leading `21dp` outlined icon (default `onSurface` color)
  - `Column(weight(1f))`: main label (`bodyLarge`, `onSurface`), optional description (`labelLarge`, `onSurfaceVariant`)
  - Trailing slot: chevron (`ChevronRight`), external link (`OpenInNew`), checkmark (`Check`, `primary` tint), delete icon (`DeleteOutline`, `error` tint), `Switch`, or empty `{}`.
- Tappable rows apply `Modifier.clickable` before padding so the full row area is clickable and ripples edge-to-edge; read-only rows have no click handler.
- Note: `QualitySheet` rows omit `heightIn(min = 56.dp)` and rely on `14dp/12dp` padding around two lines of text.

### `Switch`
- Standard Material 3 `Switch` using the theme colors, always with `thumbContent` showing a `14dp` outlined icon:
  - On: `Icons.Outlined.Check`
  - Off: `Icons.Outlined.Close`

### Bottom Sheets (`VoxBottomSheet`)
- `ChoiceSheet`: centered serif `titleLarge` (`bottom = 18dp`) + `RowGroup` of `SettingsRow` items; selected row gets a trailing `Icons.Outlined.Check` (`primary` tint).
- `QualitySheet`: optional top `RowGroup` showing live active stream row (`primary` icon + `"Streaming · <profile>"` in `primary` + live spec in `onSurfaceVariant`), `14dp` gap, then `RowGroup` of radio-selectable options. Selected option swaps row background to `primaryContainer`, icon tint to `primary`, and shows trailing `Check`.
- `VisualizationSheet`: centered serif title + `RowGroup` where each row stacks `(21dp icon, label, optional Check)` over a `52dp`-tall live animated `SampleWaveformCanvas` (`10dp` gap).

### `AlertDialog` Patterns
- Inherits M3 container color `surfaceContainerHigh` (`alternate`: `#E4EFEA` light / `#28332F` dark) and `extraLarge` shape (`32dp`).
- Simple approval dialog (`Pair with this computer?`): title + body text + two stacked full-width `ActionButton`s with `8dp` gap (`Approve` primary, `Decline` text).
- Destructive confirmation dialog (`Forget paired computers?`): `error`-tinted icon + centered title + centered muted body + stacked **split-pill** button pair (`2dp` gap): `Forget all` (destructive) on top, `Cancel` (tonal) on bottom.
- Warning dialog with checkbox (`Version mismatch`): `primary`-tinted warning icon + title + text + clickable checkbox row (`shapes.small` clip, `8dp` gap) + full-width primary `Continue` button.
- Camera scanner dialog: `primary`-tinted QR icon + centered title + centered muted instruction + `1:1` square camera preview clipped to `20dp` + optional centered `error` message + stacked **split-pill** tonal pair (`2dp` gap): `Open QR image` on top, `Cancel` on bottom.
- Rich update dialog: `primary`-tinted icon + centered title + state content (centered spinner, status text, or version comparison `vOld → vNew` with `tnum`, size line, scrollable release notes box on `surfaceVariant` 50% with `13dp` radius and `220dp` max height, determinate/indeterminate linear progress bar with left size and right speed in `tnum`, optional helper/error line) + stacked full-width buttons (`8dp` gap, primary CTA + text `Later`).

### `ConnectionGuide` Screen
- Centered scrolling column inside `PageStack` (`bottom = 18dp`).
- Rounded `18dp` banner illustration (`maxWidth = 510dp`, `2.4:1`).
- Centered serif headline (`33sp`, lineHeight `39sp`, `vertical = 12dp`).
- Custom pill segmented control (`Surface`, `CircleShape`, `surface` bg, `5dp` padding, `46dp` inner height, `4dp` gap) with animated `primary` pill sliding under two equal tabs (`Wi-Fi`, `USB`).
- Animated step list below: each `GuideStep` has a `40dp` `primaryContainer` circle badge with `primary` `22dp` outlined icon, `14dp` gap, `titleMedium` title, `3dp` gap, `bodyMedium` muted description. Optional full-width `FilledTonalButton` indented `54dp` from start.
- Full-width primary `Button` at bottom (`top = 12dp`, `minHeight = 50dp`, check icon + `"Back to VoxTether"`).

### `MarkdownText` (used inside Update Dialog)
- Column with `6dp` vertical spacing between blocks.
- `#` / `##`: `titleMedium` SemiBold, `onSurface`.
- `###` / `####`: `titleSmall` SemiBold, `primary`.
- Paragraph: `bodySmall`, `onSurfaceVariant` (inline bold uses `SemiBold` + `onSurface`).
- Bullet list: `•` in `primary`, `8dp` gap, `12dp` left indent per nesting level (max 3).
- Numbered list: `N.` in `primary`, `6dp` gap, `12dp` left indent per level (max 3).
- Quote: `3dp` wide `primary` (`0.60` alpha) bar with `2dp` corner radius, `8dp` gap.
- Code block: `Surface` with `surfaceContainerHighest` bg, `8dp` radius, `10dp` padding, `labelMedium` `Monospace`, `onSurface`.
- Horizontal rule: `HorizontalDivider` in `outlineVariant`, `2dp` vertical padding.
- Inline styles: `**bold**` / `__bold__` (`SemiBold` + `strongColor`), `*italic*` / `_italic_` (`Italic`), `~~strike~~` (`LineThrough`), `` `code` `` (`Monospace` + `surfaceContainerHighest` bg + `strongColor`), `[label](url)` (`linkColor = primary`, underlined).

---

## 9. Waveform Visualizer System (6 Styles)

All visualizers draw 48 data points (`WAVEFORM_COUNT = 48`) clipped to bounds, blending between `tertiary` (`live`) at the outer edges and `primary` (`accent`) in the center.

### Shared Math
- dB normalization: `dbNormalized(sample) = ((60 + 20 * log10(max(sample, 0.001))) / 60).coerceIn(0, 1)`
- Edge taper (`EDGE_ENVELOPE`, smoothstep over the outer 9 points on each end):
  `edge = min(min(i, 47 - i) / 9, 1); envelope[i] = edge * edge * (3 - 2 * edge)`
- Left-to-right alpha ramp:
  - `COLUMN_ALPHA[i] = 0.48 + 0.52 * i / 47`
  - `EQUALIZER_ALPHA[i] = 0.46 + 0.54 * i / 47`
- Column color tint: `weight = 1 - abs((i / 47) * 2 - 1); tint = lerp(tertiary, primary, weight)`
- Horizontal gradient brush: `[tertiary, primary, tertiary]`
- Layout metrics: `step = width / 48`, `mid = height * 0.5`, `maxHalfHeight = mid * 0.88`, `heights[i] = levels[i] * maxHalfHeight * EDGE_ENVELOPE[i]`, `columnCentersX[i] = step * (i + 0.5)`

### Animation Smoothing (Live vs Preview)
- **Live** (`112dp` tall, `13dp` rounded clip):
  - `dt` clamped to `0.001..0.05s`.
  - Linear blend between previous and incoming sample packet over `30ms`.
  - Asymmetric exponential smoothing: attack `1 - exp(-dt * 28)`, decay `1 - exp(-dt * 12)`.
  - Peak-hold falls linearly at `dt * 0.22`.
  - Peak readout row below: max of last 6 samples in dBFS (`20 * log10(max)` rounded, or `"−∞"` if 0). Text turns `error` when `"0"`, otherwise `primary`.
- **Preview** (`52dp` tall, used in `VisualizationSheet`):
  - `elapsed += dt * 3.2`
  - `wave = 0.45 + 0.28 * sin(phaseA - elapsed) + 0.18 * sin(phaseB + elapsed * 1.4) + 0.10 * cos(phaseC - elapsed * 0.8)`
  - Phases across `0..47`: `2.1`, `4.7`, and `7.3` full cycles (`2π`).
  - `env = wave.coerceIn(0.08, 0.95)`, `level = 0.3 + 0.7 * env`.
  - Peak-hold falls `0.008` per frame.

### The 6 Styles

1. **Bars** (`Icons.Outlined.GraphicEq`): centered vertical rounded lines (`StrokeCap.Round`) per column. Subtle halo behind each bar at width `step * 1.65`, alpha `(h / mid) * 0.13`. Foreground bar width `step * 0.58`, alpha `COLUMN_ALPHA[i]`.
2. **Dots** (`Icons.Outlined.Grain`): stacked circles centered vertically per column, radius `step * 0.32`, spacing `step`, count `round(h / step)` mirrored above and below center, alpha `COLUMN_ALPHA[i]`.
3. **Ribbon** (`Icons.Outlined.Waves`): mirrored top and bottom smooth cubic Bézier path (`cubicTo(x, mid + sign * heights[i - 1], x, y, x + step * 0.5, y)` per point) filled with horizontal gradient at `0.16` alpha, then stroked at `1.6dp` with the same gradient.
4. **Equalizer** (`Icons.Outlined.Equalizer`): mirrored rounded rectangular LED segments. Width `step * 0.66`, segment height `max(step * 0.62, 3dp)`, gap `max(step * 0.28, 1.5dp)`, `pitch = segHeight + segGap`, count `floor(h / pitch)`, corner radius `barWidth * 0.35`. Center bar at `0.65 * alpha`, outer segments at `EQUALIZER_ALPHA[i]`. Floating `2dp` peak-hold cap in `primary` at `0.9 * alpha` when `holdOffset > pitch * 0.9` (same corner radius).
5. **Horizon** (`Icons.Outlined.Timeline`): single-sided smooth cubic curve rising from baseline `height * 0.90` up to `height * 0.80` above baseline (drawn across `columnCentersX[0..47]`). Gradient fill at `0.22` alpha, rounded `2dp` gradient stroke, and full-width `1dp` baseline rule at `0.25` alpha.
6. **Pulse** (`Icons.Outlined.RadioButtonChecked`): radial visualizer centered in box (`maxRadius = min(width, height) * 0.44`). Uses average of last 12 samples as `energy`. Draws: outer `tertiary` ring (`2dp` stroke, `0.34..1.0` radius, `0.14..0.30` alpha), mid `primary` disc (`0.22..0.70` radius, `0.22..0.50` alpha), core `primary` disc (`max(4dp, 0.14..0.38 * maxRadius)`, `0.72..1.0` alpha), plus 48 radial rounded spokes starting at `coreRadius + 3dp`, width `step * 0.288` clamped `1.5dp..3.2dp`, length `15%..100%` of remaining room, color `lerp(tertiary, primary, level)`, alpha `0.35..1.0`.

---

## 10. Screen & Overlay Map

Screens inside `PageStack`:
- **Home** (`""`): hero status, optional actions, live stream card, contextual USB bar, pinned `HostingDock`, Help & Settings buttons in top bar.
- **Settings**: grouped `RowGroup` sections (`Audio quality`, `Display`, `Paired devices`, `Credits`, `About`) with chevrons, switches, external link icons, and one red delete icon.
- **App theme**: `Theme` radio rows (`System`, `Light`, `Dark`) + `Dark mode` OLED switch.
- **Technical details**: read-only grouped rows (`App`, `Active stream`, `Audio hardware`).
- **Connection help**: illustrated onboarding guide with animated `Wi-Fi` / `USB` segmented pill.
- **Privacy Policy / Terms of Service**: icon-headed `titleLarge` serif headings in `primary` + `bodyLarge` paragraphs.

Overlays:
- `ChoiceSheet` (Connection mode, Microphone picker)
- `QualitySheet` (active stream banner + profile radio list)
- `VisualizationSheet` (6 live animated preview rows)
- Pairing approval `AlertDialog` (`8dp` button gap)
- Version mismatch `AlertDialog` (checkbox + single primary button)
- Forget confirmation `AlertDialog` (destructive split-pill `2dp` gap)
- QR scanner `AlertDialog` (square camera + tonal split-pill `2dp` gap)
- Update `AlertDialog` (rich status/notes/progress + `8dp` button gap)

---

## 11. Copy and Tone Rules

- Short, direct, calm sentences. No hype, no exclamation marks, no all-caps labels.
- Sentence case for headlines, buttons, row titles, and section headers (except proper nouns and `"Keep Screen On"`).
- Always explain what happens in plain words: e.g., `"Capture one channel and play it through both sides."`, `"Keep the display awake while hosting."`, `"Each computer will need a new pairing code."`.
- Hero status headlines are 2–3 words max: `"Ready to stream"`, `"Looking for clients…"`, `"Connected"`, `"You’re live"`, `"Permission needed"`, `"Connection error"`.
- Byte formatting example (`formatBytes`): `<1024 B` as `"512 B"`, `<100 KB` as `"42.3 KB"`, `<1024 KB` as `"380 KB"`, `<1024 MB` as `"12.4 MB"`, else `"1.23 GB"`.

---

## 12. Raw Token JSON (`tokens.json`)

```json
{
  "light": {
    "background": "#F2F8F5",
    "surface": "#FFFFFF",
    "alternate": "#E4EFEA",
    "border": "#D2E2DA",
    "ink": "#172921",
    "muted": "#52675D",
    "accent": "#08684D",
    "accentContainer": "#D3EEE2",
    "danger": "#A4262C",
    "live": "#006960",
    "onInk": "#FFFFFF"
  },
  "dark": {
    "background": "#111715",
    "surface": "#1C2421",
    "alternate": "#28332F",
    "border": "#36443E",
    "ink": "#F0F6F2",
    "muted": "#A6B6AE",
    "accent": "#89E6BF",
    "accentContainer": "#244638",
    "danger": "#FFABA9",
    "live": "#63D9CC",
    "onInk": "#0D241B"
  },
  "radius": {
    "pill": 100,
    "card": 18,
    "sheet": 32,
    "field": 13
  },
  "space": {
    "small": 8,
    "medium": 16,
    "large": 18,
    "xlarge": 32
  },
  "type": {
    "headline": 40,
    "title": 24,
    "body": 16,
    "label": 15
  },
  "motion": {
    "duration": 220,
    "easing": "cubic-bezier(0.2,0,0,1)"
  }
}
```

---

## 13. Known Quirks (Worth Knowing Before Copying)

- `AlertDialog` titles use system sans-serif (`headlineSmall` is not overridden in `Typography`), while top bars and bottom sheets use Instrument Serif (`titleLarge`).
- `AlertDialog` uses `alternate` (`surfaceContainerHigh`) instead of `surface`, and stays `#28332F` even when Dark + OLED is enabled.
- `instrument_sans.ttf` is loaded as a single variable font entry without explicit `variationSettings` in Compose; bind the `wght` axis explicitly in new apps if you need consistent 500/600 weights everywhere.
- `tokens.json` specifies `cubic-bezier(0.2, 0, 0, 1)` for `motion.easing`, while Android `tween()` calls omit easing and fall back to `cubic-bezier(0.4, 0, 0.2, 1)`.
- `drawables/connection_guide.png` always has a dark forest background (`#0F1815`); in light mode it sits as a framed dark `18dp` rounded card.
- Every `ActionButton` always reserves an icon + `8dp` spacer + single-line label.
- When system reduce-motion is on, `LiveWaveform` hides the animated canvas completely and shows only the `"Mic peak"` row.
- `SettingsRow` has no built-in icon tint override; `QualitySheet`, `PolicyContent`, and `ConnectionGuide` apply `primary` tint manually, and the Forget row applies `error` tint only to its trailing trash icon.

---

## 14. Quick Checklist for Building a New App in This Style

1. Set up Light, Dark, and Dark + OLED color schemes using the exact hex codes in Section 2, with `surfaceTint = Transparent` and no drop shadows.
2. Bundle `instrument_sans.ttf` (variable, bind `wght` axis 400–700) and `instrument_serif.ttf` (static 400, never bold) plus `OFL.txt`.
3. Apply the typography scale in Section 3 with `letterSpacing = 0` and `tnum` on dynamic numbers.
4. Use `Icons.Outlined.*` / `Icons.AutoMirrored.Outlined.*` exclusively.
5. Enable edge-to-edge transparent system bars synced with dark/light theme and use `safeDrawing` insets.
6. Use `18dp` page horizontal padding, a floating `62dp` top bar with centered serif title, and the 5-stop `82dp` vertical background fade (`pageScroll()`).
7. Group list items in `RowGroup` (`18dp` outer clip, `2dp` vertical gaps between `surface` rows, `56dp` min row height, `14dp/12dp` padding).
8. Build buttons with the `ActionButton` press morph (scale `0.95`, corner `24 -> 16dp`, spring `0.5 / 1500`, animated icon/label swaps), and use the `2dp` split-pill pair (`22/4` and `4/22`) for 2-button stacked dialogs.
9. Use `Switch` with `14dp` `Check` / `Close` thumb icons.
10. Push subpages with `PageStack` parallax (`-25%` X shift, `0.65` alpha, spring `1.0 / 420`) and predictive back gesture support.
11. Open bottom sheets fully expanded (`skipPartiallyExpanded = true`) on `background` with `32dp` top corners, no overscroll, and await close before firing row actions.
12. Keep copy calm, short, sentence-case, with curly apostrophes (`’`), middle dots (`·`), true minus (`−`), and ellipsis (`…`).
