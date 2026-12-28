# Kids Activity Generator

A web app where a parent or teacher picks an **activity** and an **age range**, generates a worksheet, and prints it.

## Core flow
1. Choose an activity: Coloring, Puzzle, or Tracing
2. Choose an age range: 3–5, 6–8, or 9–12
3. Preview the generated page
4. Click **New page** for a variation, or **Print**

## Documents (read in this order)
| File | Contents |
|---|---|
| `01-PRD.md` | What to build and why |
| `02-ACTIVITY-SPECS.md` | Content and difficulty rules per age |
| `03-TECHNICAL-SPEC.md` | Stack, structure, data model |
| `04-UI-PRINT-SPEC.md` | Screens and print layout |
| `05-BUILD-PLAN.md` | Step-by-step tasks and tests |

## Using these with an AI coding tool
Put the files in a `docs/` folder and prompt:
> Read all files in `docs/`. Implement Phase 1 of `05-BUILD-PLAN.md`, then stop so I can review.

## Assumptions (change if needed)
- Browser-only app: no backend, login, or paid AI image service
- English content
- A4 paper by default, with a US Letter option
