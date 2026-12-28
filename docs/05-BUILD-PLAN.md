# Build Plan

## Phase 1: Skeleton and printing
- [ ] Create the Vite React TypeScript project
- [ ] Build pickers, preview, page frame, and print styles
- [ ] Add seeded random and generator registry
- [ ] Done when a placeholder page prints cleanly on A4 and Letter

## Phase 2: Puzzles
- [ ] Maze with answer key
- [ ] Word search
- [ ] Sudoku with uniqueness check
- [ ] Shadow matching

## Phase 3: Tracing
- [ ] Lines and shapes
- [ ] Letter and number stroke data
- [ ] Words and cursive sentences

## Phase 4: Coloring
- [ ] Mandala generator
- [ ] SVG object library and credits
- [ ] Single-object and scene generators

## Phase 5: Polish and release
- [ ] Mobile layout and accessibility check
- [ ] Deploy to static hosting

## Tests
| Area | Check |
|---|---|
| Random | Same seed gives the same result |
| Maze | Finish is reachable from Start, for 100 seeds |
| Word search | All listed words are present in allowed directions |
| Sudoku | Exactly one solution |
| Registry | Every activity and age has at least one generator |
| Print | Manual check: one page, nothing cut off, no controls |
