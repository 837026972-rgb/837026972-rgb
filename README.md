# Rubik's Cube solver — make.fun bounty entry

Kociemba two-phase solver for the make.fun bounty **"Build the best Rubik's
Cube solver, 29 November 2026"** (`rubiks-cube-solver-01-run-20261129`).

## What it is

One self-contained TypeScript program, `bot/main.ts` (no dependencies, no
installs, nothing read except the harness inputs). Node 22 runs it as
`node /bot/main.ts`, no arguments.

Method: Herbert Kociemba's two-phase algorithm. Phase 1 brings the cube into
the subgroup `<U, D, R2, F2, L2, B2>` (edges and corners oriented, the four
middle-slice edges inside the slice); phase 2 solves inside that subgroup.
Unlike a first-solution two-phase search, this one enumerates every phase-1
depth up to 12 (the diameter of the phase-1 quotient) and keeps the **shortest**
total solution it finds, within a deterministic node budget. Short solutions
are everything here: the checker scores a solved cube as
`200 + 800 * min(1, par/moves)^2`, par being the scramble length less two.

Deterministic: the search counts nodes, never the clock. No randomness, no
wall-clock, no network, no environment reads except the two harness
directories below. Two runs write byte-identical outputs (verified).

## Protocol

- Input: `MAKEFUN_INPUT_DIR` (default `/input`) holds one directory per
  instance (`i001`, …), each with `cube.txt`, a 54-letter facelet string in
  Kociemba's order (faces U, R, F, D, L, B).
- Output: for each instance, `MAKEFUN_OUTPUT_DIR/<id>/solution.txt` holds the
  solving moves separated by single spaces plus a trailing newline (empty for
  an already-solved cube). Moves use the half-turn metric (`U`, `U2`, `U'`
  each count as one move).

## Local test

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/practice/input MAKEFUN_OUTPUT_DIR=out node bot/main.ts
```

Score the outputs with the kit's scorer (`program/scorer/score.ts`) against
the kit's practice reference.

## Measured results (local, Node 24, 1 CPU)

| set | score (of 1,000,000) | solution lengths | wall time |
| --- | --- | --- | --- |
| practice set (kit) | **662,198** | 16, 20, 20, 21, 19, 20, 20, 19, 20, 20 | 11.5 s |
| random 16–18-move scrambles, seed 12345 | 660,826 | 18–21 | 13.1 s |
| random 16–18-move scrambles, seed 777 | 680,034 | 18–21 | 13.2 s |

House baseline (`two-phase 1.0.0`, first solution of at most 22 moves) scores
**564,967** on the same practice set. This entry beats it by ~97,000 points.

## Honest notes

- The 843,270 seen at the top of the practice leaderboard is the practice-set
  optimum (164 moves over the ten cubes), reached there by entries that replay
  precomputed optimal solutions for the ten *public* practice cubes. The final
  ranking runs on a fresh set drawn after the deadline, where a practice cache
  scores ~0. This entry is a real solver: it scores ~660–680k on unseen cubes
  of the same distribution, which is what the final ranking measures.
- The bar that pays is the house baseline's score on the final set (~565k by
  the same measure as above). This entry clears it with room to spare.
- Ceiling of this approach: two-phase optimal on these cubes is ~19–20 moves;
  true optimal is ~16. A true optimal solver would score ~843k, but it needs
  pattern databases far too large to build inside a 60-second, 1-CPU, 1-MiB
  run. Two-phase optimal is the strongest practical approach in this box.
