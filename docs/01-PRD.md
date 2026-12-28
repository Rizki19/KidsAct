# Product Requirements

## Goal
Let adults create a printable, age-appropriate activity page in under a minute.

## Users
- Parents at home
- Preschool and primary school teachers

## Functional requirements
| ID | Requirement |
|---|---|
| F1 | Select one activity: Coloring, Puzzle, Tracing |
| F2 | Select one age range: 3–5, 6–8, 9–12 |
| F3 | Select a sub-type valid for that activity and age (e.g. Maze) |
| F4 | Show an on-screen preview that matches the printed page |
| F5 | "New page" creates a different variation |
| F6 | Print one page, with no app buttons or menus on paper |
| F7 | Puzzles offer an optional answer key on a second page |
| F8 | Paper size: A4 or Letter |

## Non-functional requirements
- Page generates in under 1 second
- All artwork is vector (SVG) so it prints sharply
- Black and white only, to save ink
- Works on desktop, tablet, and phone browsers
- No personal data collected; no ads or external links on the activity page
- Controls are keyboard accessible and labelled

## Out of scope (version 1)
Accounts, saving history, on-screen coloring, AI-generated images, multiple languages.

## Success criteria
- Every activity and age combination produces a correct, printable page
- Every puzzle is solvable
- Nothing is cut off when printed on A4 or Letter
