# rubiks-cube-solver

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Node.js 22](https://img.shields.io/badge/Node.js-22-green.svg)](https://nodejs.org)
[![No dependencies](https://img.shields.io/badge/dependencies-none-blue.svg)](package.json)

A fast, deterministic Rubik's Cube solver in a single TypeScript file — built for
[make.fun's "Build the best Rubik's Cube solver, 29 November 2026"](https://make.fun/c/rubiks-cube-solver-01-run-20261129)
($175 pot). It solves a set of 10 scrambled 3×3×3 cubes in ~19 seconds on one CPU,
well inside the 60-second wall budget, with no dependencies and no network access.

## How it works

1. **Kociemba's two-phase algorithm** — phase 1 drives the cube into the subgroup
   ⟨U, D, R2, F2, L2, B2⟩ (oriented corners/edges, slice edges in the slice), phase 2
   solves inside it, both by iterative deepening over precomputed pruning tables
   (corner twist, edge flip, slice, corner/edge permutation). The coordinates,
   move tables and search follow Herbert Kociemba's algorithm as cubejs 1.3.2
   implements it — see [NOTICE](NOTICE).
2. **Solve twice, keep the shorter** — every cube is solved as itself and as its
   inverse (inverting that solution solves the original). The two searches find
   different lengths; the best of both wins.
3. **Budgeted improvement** — a first-solution pass (≤ 22 moves) guarantees an
   answer; an exhaustive pass (≤ 20 moves, fixed node budget) then hunts for
   shorter ones; cubes still stuck at 22 get a ≤ 21 rescue pass.
4. **Deterministic** — every budget is a node count, never the clock, so two runs
   write byte-identical outputs. Every solution is replayed and verified before
   it is written.

## Run it

```sh
node main.ts            # reads /input/<id>/cube.txt, writes /output/<id>/solution.txt
```

Local run on the kit's practice set:

```sh
MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

No install step, no dependencies — plain Node 22.

## Benchmark (kit practice set, 10 cubes, 1 CPU)

| cube | scramble | par | solved in | points |
|------|----------|-----|-----------|--------|
| i001 | 16 | 14 | 16 | 812.5 |
| i002 | 17 | 15 | 18 | 755.6 |
| i003 | 16 | 14 | 18 | 684.0 |
| i004 | 16 | 14 | 21 | 555.6 |
| i005 | 18 | 16 | 19 | 767.3 |
| i006 | 16 | 14 | 19 | 634.3 |
| i007 | 16 | 14 | 20 | 592.0 |
| i008 | 17 | 15 | 19 | 698.6 |
| i009 | 18 | 16 | 20 | 712.0 |
| i010 | 17 | 15 | 20 | 650.0 |

**Total score 686,184 / 1,000,000** (mean 686.2 per cube), all 10 answered, in
~19 s on one CPU. The house baseline (make.fun's own two-phase 1.0.0, first
solution ≤ 22 moves) scores 564,967 on the same set.

Solutions are scored against par (scramble length − 2): a solved cube earns
200 + 800·min(1, par/moves)², so shorter is strictly better — this solver's
edge over the baseline is entirely shorter solutions (16–21 moves vs 21–22).

## Files

- `main.ts` — the whole solver (cube model, two-phase search, driver)
- `NOTICE` — attribution for the Kociemba / cubejs lineage
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).
