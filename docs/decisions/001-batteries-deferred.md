# 001: Defer batteries; test from the bench supply

**Date:** 2026-10-30 · **Status:** Accepted

## Context
Testing through Milestone 6 (bench integration) needs a 1S power source. One motor at full throttle draws about 2–3 A; four draw about 8–10 A.

## Options
1. Buy batteries and a charger in the first order.
2. Use the existing 0–30 V / 0–10 A bench supply, which has a working current limit, and buy batteries later.

## Decision
Option 2. Batteries, charger, BT2.0 pigtail and the regulator move to Order B, after the thrust stand (Milestone 3) confirms the motor and prop choice.

## Rationale
- The supply can run all four motors.
- Its current limit makes first power-ups safe.
- Choosing battery capacity before measuring real current draw would be a guess.

## How we'd know it was wrong
- The supply has almost no internal resistance, so it hides the voltage sag a real 1S pack shows under load. A battery sag test is still required before flight (Milestone 6).
- If integration problems only show up on battery, this decision delayed finding them.

## Superseded detail
The original plan also used the load cell as a precision scale instead of buying one. A 0.01 g jewelry scale was bought in December 2026, so the load cell is now used only for the thrust stand.
