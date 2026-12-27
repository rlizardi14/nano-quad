# 002: No hardware change for T/W until thrust-stand data

**Date:** 2026-10-30 · **Status:** Accepted

## Context
The Milestone 0 mass budget gives an all-up weight (AUW) of 72.3 g nominal (58.5–97.8 g). Using the only available thrust figure, 27 gf per motor from a single buyer review, the thrust-to-weight ratio is 1.49 nominal, below the 2.0 target in every case.

Reaching T/W = 2 needs either:
- AUW ≤ 54 g (a subtotal ≤ 47 g, about 16 g lighter), or
- ≥ 36 gf per motor.

## Options
| Option | Saving | Cost |
|---|---|---|
| Remove header pins | ~3 g | Almost none |
| Lighter frame (12.5 → ~8 g) | ~4.5 g | Stiffness and durability |
| Custom PCB instead of perfboard | ~3 g | Effort; already a Milestone 9 stretch goal |
| Smaller battery | A few grams | Flight time |
| Bigger props | More thrust | 75 mm props leave only 6 mm tip clearance; higher motor load |

The mass levers together save about 10 g, short of the 16 g needed.

## Decision
Change nothing yet. Measure thrust on the stand in Milestone 3, then decide.

## Rationale
The least reliable input, the 27 gf figure, is also the cheapest to measure. Changing hardware based on it would be guessing.

## How we'd know it was wrong
The thrust stand shows T_max well below about 36 gf per motor. Then a hardware change is required: lighter build, different motors or props, or a revised P1 requirement, recorded in a new decision.
