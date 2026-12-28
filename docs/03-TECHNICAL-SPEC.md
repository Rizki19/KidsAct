# Technical Specification

## Stack
React, TypeScript, Vite, plain CSS, Vitest. Static hosting (Netlify, Vercel, or GitHub Pages).

## Folder structure
```
src/
  app/            App.tsx, state
  components/     ActivityPicker, AgePicker, Options, Preview, Toolbar, PageFrame
  generators/
    coloring/     single.tsx, scene.tsx, mandala.tsx
    puzzle/       maze.ts, wordSearch.ts, sudoku.ts, matching.ts
    tracing/      lines.ts, letters.ts, cursive.ts
    registry.ts
  assets/         shapes/, strokes.json, words.json
  lib/            random.ts (seeded)
  styles/         app.css, print.css
```

## Data model
```ts
type Activity = 'coloring' | 'puzzle' | 'tracing';
type AgeRange = '3-5' | '6-8' | '9-12';
type Paper = 'A4' | 'Letter';

interface GenerateRequest {
  activity: Activity;
  age: AgeRange;
  subtype: string;
  theme?: string;
  seed: number;
}

interface GeneratedPage {
  title: string;
  instruction: string;
  content: React.ReactNode;    // SVG
  answerKey?: React.ReactNode;
}

interface Generator {
  id: string;                  // e.g. 'maze'
  label: string;
  activity: Activity;
  ages: AgeRange[];
  generate(req: GenerateRequest): GeneratedPage;
}
```

## Key rules
- `registry.ts` lists all generators. The UI builds its sub-type menu from it, so adding an activity needs no UI changes.
- Generators are pure functions. Use the seeded random function, never `Math.random()`, inside them.
- The same request always produces the same page. "New page" changes only the seed.
- Draw inside a fixed `viewBox` of 180×250 units (1 unit = 1 mm), which fits both A4 and Letter. Convert the pixel stroke widths in the activity specs to mm at 96 dpi.
- Keep the request in the URL query string so a page can be bookmarked.

## Errors
If generation fails (e.g. a word cannot be placed), retry with a derived seed up to 20 times, then show a friendly message.
