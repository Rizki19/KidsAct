# UI and Print Specification

## Layout
One screen. Controls on the left and preview on the right (stacked on mobile).

```
+----------------------+--------------------------+
| 1. Activity          |  Name: ______  Date: ___ |
|  [Color][Puzzle][Trace]                         |
| 2. Age               |  Title                   |
|  [3-5][6-8][9-12]    |  Instruction             |
| 3. Type / Theme      |                          |
| [ ] Answer key       |      ACTIVITY AREA       |
| Paper: A4 / Letter   |                          |
| [New page] [Print]   |                          |
+----------------------+--------------------------+
```

## Behaviour
- Defaults: Coloring, age 3–5, so a page shows immediately
- Changing any option regenerates the preview
- If the current sub-type is not valid for a new age, pick the first valid one
- Large buttons (at least 44 px), friendly colours on screen only

## Printing
Use `window.print()` with `print.css`:

```css
@page { margin: 12mm; }
@media print {
  .controls { display: none; }
  .page { width: 100%; box-shadow: none; }
  .page svg { width: 100%; height: auto; max-height: 250mm; }
  .answer-key { break-before: page; }
}
```

- Set `@page { size: A4 }` or `size: letter` from the paper selector
- Tell the user they can choose "Save as PDF" in the print dialog
- Test in Chrome, Safari, Firefox, and on one phone
