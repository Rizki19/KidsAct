# 06 — Dino UI & Design Specification

A design specification for the **Kids Activity Studio** (`ActivityStudio.html`), combining the **PlayPrint** warm tangerine & studio-paper color palette with a kid-friendly **Dinosaur** theme.

---

## 1. Visual Direction & Dino Theme

The studio feels like a bright, inviting dinosaur activity desk for parents, teachers, and kids—warm, tactile, and playful on screen while keeping the printed worksheet strictly black-and-white vector SVG to save ink.

### Dino Age Personas
| Age Range | Dino Persona | Visual & Difficulty Cue |
|---|---|---|
| `3–5` | **Hatchling** | Big rounded shapes, 5–6 px strokes, 6×6 mazes, 3 cm tracing |
| `6–8` | **Jr. Dino** | Themed scenes, 12×12 mazes, 10×10 word search, 4×4 sudoku |
| `9–12` | **T-Rex Pro** | 16-pt mandalas, 20×20 mazes, 15×15 word search, 6×6 & 9×9 sudoku, cursive |

### Dino Content & Motifs
- **Screen Chrome:** Use friendly dino footprints (`pets` icon), egg badges, and warm mascot illustrations (`dino_hero_mascot.jpg`, `dino_builder_trio.jpg`) in the studio header and empty/helper states.
- **Worksheet Content (Print):** Keep all worksheet SVGs pure `#000000` strokes on `#FFFFFF` paper. Extend the starter object library and word banks with dinosaur items (`trex`, `triceratops`, `stegosaurus`, `dino_egg`, `volcano`, `fern`) under a `dinosaurs` theme.

---

## 2. Color Palette (PlayPrint Tokens)

All UI surfaces and controls use the **PlayPrint** light-mode palette (with optional dark-mode counterparts):

| Role | Token | Hex | Usage |
|---|---|---|---|
| **Primary** | `light-primary` | `#A43700` | Print CTA, active activity button, active toggle |
| **Primary Container** | `light-primary-container` | `#CD4700` | Hover state for primary buttons |
| **On Primary** | `light-on-primary` | `#FFFFFF` | Text & icons on primary surfaces |
| **Secondary Container** | `light-secondary-container` | `#FEA619` | Active age-range badge, dino highlights |
| **On Secondary Container** | `light-on-secondary-container` | `#684000` | Text on marigold highlights |
| **Tertiary** | `light-tertiary` | `#005AB7` | Secondary accents & educator callouts |
| **Background / Surface** | `light-surface` | `#FFF8F6` | Warm studio-paper canvas background |
| **Card / Paper** | `light-surface-container-lowest` | `#FFFFFF` | Control rail card & printable worksheet sheet |
| **Control Fill** | `light-surface-container-low` | `#FFF1EC` | Resting picker buttons, toggle track, code blocks |
| **Hover Fill** | `light-surface-container` | `#FFE9E2` | Hover state for unselected buttons |
| **Ink** | `light-on-surface` | `#271813` | Primary headings and body copy |
| **Muted Ink** | `light-on-surface-variant` | `#5A4138` | Helper copy, subtitles, section labels |
| **Border** | `light-outline-variant` | `#E3BFB2` | 1 px squircle card & button borders |

> **Print Rule:** Regardless of on-screen theme, the printable `.print-sheet` SVG always renders `#000000` strokes and `#FFFFFF` fills (with `#999999` / `#B0B0B0` dashed/light-grey tracing guides).

---

## 3. Typography & Shape System

### Font Families
- **Display & Headings (`Nunito`, 700/800):** Rounded, friendly letterforms for titles, picker buttons, and worksheet headers.
- **Body & Labels (`Lato`, 400/700):** Crisp, high-legibility UI instructions and form labels.
- **Monospace (`Spline Sans Mono`, 500):** Tabular page seed (`Page #101`), paper specs (`A4 · B&W Vector`), and word-search grids.
- **Cursive Tracing (`Playwrite US Trad`, 300/400):** Used exclusively inside age 9–12 cursive tracing worksheets.

### Type Scale
| Token | Size / Line Height | Weight | Role |
|---|---|---|---|
| `display-lg` | `36px / 42px` (`28px` mobile) | 800 | Hero & studio display titles |
| `headline-lg` | `24px / 30px` | 800 | App header & section headings |
| `headline-md` | `20px / 26px` | 700 | Card & panel headings |
| `title-md` | `16px / 22px` | 700 | Picker titles & preview summary |
| `body-md` | `14px / 20px` | 400 | Helper copy & descriptions |
| `label-lg` | `15px / 20px` | 700 | Button labels (44 px+ targets) |
| `label-sm` | `12px / 16px` | 700 | Uppercase section eyebrows |

### Shapes & Elevation
- **Cards & Preview Stage:** `16px` (`rounded-lg`) or `24px` (`rounded-xl`), `1px` `light-outline-variant` border, subtle `shadow-sm`.
- **Buttons & Pickers:** `12px` (`rounded-md`), minimum `44px` height for kid- and touch-friendly tapping.
- **Paper Sheet:** `4px` (`rounded-sm`) on screen with `shadow-md`; `0px` and `shadow-none` on `@media print`.

---

## 4. Studio Page Layout & Controls

Desktop (`>= 1024px`) uses a **12-column split studio**:

```
+-------------------------------------------------------------------+
| [Dino Icon] PlayPrint — Printable kids' worksheets   [A4 · B&W]   |
+-------------------------------------------------------------------+
| LEFT RAIL (4–5 cols)         | RIGHT PREVIEW STAGE (7–8 cols)     |
|                              |                                    |
| 1. Choose activity           |  Preview: Coloring · Ages 3–5 #101 |
|  [Coloring][Puzzle][Tracing] |  +------------------------------+  |
| 2. Age range                 |  | Name: _______  Date: ______  |  |
|  [3–5][6–8][9–12]            |  |                              |  |
| 3. Type & theme              |  |        Title & Prompt        |  |
|  [Activity type ▼]           |  |                              |  |
|  [Theme ▼]                   |  |     180 × 250 mm Vector      |  |
| [ ] Include answer key       |  |        Worksheet SVG         |  |
| 4. Paper size                |  |                              |  |
|  [A4] [US Letter]            |  +------------------------------+  |
| [New page] [Print]           |  (+ Page 2 Answer Key if enabled)  |
+-------------------------------------------------------------------+
```

- **Mobile (`< 1024px`):** Stacks vertically with the control rail first and the live worksheet preview directly below.
- **Accessibility:** Radiogroups (`role="radiogroup"` + `aria-checked`) for Activity, Age, and Paper Size; `role="switch"` for Answer Key; visible `focus-visible:ring-2` outlines on all controls.
- **Print Behavior:** `@media print` hides `.no-print` header/controls, sets `@page { size: A4; margin: 12mm; }` (or `letter`), and forces `break-before: page` on the optional Answer Key sheet.
