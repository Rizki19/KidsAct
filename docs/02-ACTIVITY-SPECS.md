# Activity Specifications

## Difficulty matrix
| Activity | Age 3–5 | Age 6–8 | Age 9–12 |
|---|---|---|---|
| Coloring | 1 big object | Scene with 4–8 objects | Detailed mandala or pattern |
| Puzzle | Maze, shadow matching | Maze, word search, 4×4 sudoku | Maze, word search, 6×6 and 9×9 sudoku |
| Tracing | Lines, shapes, capitals, 0–9 | Lowercase, short words | Cursive words and sentences |

## Coloring
| Age | Stroke width | Smallest area | Method |
|---|---|---|---|
| 3–5 | 5–6 px | about 2 cm wide | One SVG from the library, centred |
| 6–8 | 3 px | about 1 cm | Background plus randomly placed objects, no awkward overlaps |
| 9–12 | 1.5 px | about 4 mm | Mandala: random shapes repeated 8, 12, or 16 times around a centre |

- Shapes are closed, with white fill and black stroke
- Starter library: 12 objects (cat, fish, apple, sun, car, house, tree, flower, star, boat, butterfly, balloon)
- Use original or CC0 artwork only, and record each source in `CREDITS.md`
- Themes: animals, nature, vehicles

## Puzzles
### Maze (recursive backtracker algorithm)
| Age | Grid |
|---|---|
| 3–5 | 6×6 |
| 6–8 | 12×12 |
| 9–12 | 20×20 |

Mark Start and Finish. The answer key draws the solution path.

### Shadow matching (3–5)
Four objects on the left, their solid silhouettes shuffled on the right. The child draws lines.

### Word search
| Age | Grid | Words | Directions |
|---|---|---|---|
| 6–8 | 10×10 | 6 | Right, down |
| 9–12 | 15×15 | 12 | All 8, including backwards |

Word lists are stored in JSON by theme. Filler letters must not create offensive words (check against a blocklist). Each listed word should appear exactly once.

### Sudoku
- 6–8: 4×4 with 6–8 blanks
- 9–12: 6×6 (easier) or 9×9 (harder)
- Every puzzle must have exactly one solution (verify with a solver)

## Tracing
| Age | Content | Letter height | Rows per page | Guides |
|---|---|---|---|---|
| 3–5 | Straight, zigzag, wavy lines; shapes; A–Z; 0–9 | 3 cm | 4–5 | Start dot and stroke arrows |
| 6–8 | a–z; 3–5 letter words | 1.8 cm | 7 | Top, middle, base lines |
| 9–12 | Cursive words and sentences | 1 cm | 10 | Base and x-height lines |

- Ages 3–8: store single-stroke SVG paths for letters and numbers, drawn dashed (outline fonts give unwanted double lines)
- Ages 9–12: use an openly licensed handwriting font (e.g. Playwrite from Google Fonts) in light grey
- Each row: one solid model, then dashed or grey copies, then blank space for free writing
