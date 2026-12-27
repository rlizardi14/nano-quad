# 003: Soft start: rate-limit motor commands in firmware

**Date:** 2026-12-27 · **Status:** Accepted (verify in Milestone 6)

## Context
- **Winding resistance:** measured with a four-wire (Kelvin) setup. 0.300 A was forced through motor #1 with the rotor held, giving 0.09 V at its terminals, so R ≈ 0.30 Ω. This is a single rotor position, so the true minimum may be slightly lower.
- **Stall current per motor:** with no back-EMF at standstill, I_stall = V/R = 4.35/0.30 ≈ 14.5 A.
  - The AO3400A's 30 A pulsed rating gives a margin of 2.1.
  - The SS34's 75 A surge rating gives a margin of 5.2.
  - Both parts are fine individually.
- **All four motors starting at once:**
  - Each motor's path: 0.30 Ω motor + 0.048 Ω MOSFET = 0.348 Ω. Four in parallel ≈ 0.087 Ω.
  - Resistance shared by all four (battery, connector and pigtail): about 0.05 Ω, assumed until measured.
  - Total ≈ 0.137 Ω, so I ≈ 4.35/0.137 ≈ 32 A, and the board voltage drops to about 4.35 − 32 × 0.05 ≈ 2.75 V.
  - That's right at the Pololu S7V8F3's 2.7 V minimum input, so the ESP32 could brown out and reset at arm or on a throttle step.
- **Why the bulk capacitor doesn't help:** the 470 µF bulk capacitor can't carry the transient. Holding 30 A for 1 ms within a 1 V drop would need C = I·t/ΔV = 30,000 µF.

## Options
1. Bigger bulk capacitance. Impractical; see the calculation above.
2. Limit how fast motor commands can rise in firmware (soft start).
3. Start the motors one after another.

## Decision
Option 2: firmware limits how fast each motor command can rise, applied at arming and on throttle steps. Option 3 can be layered on if needed.

## Rationale
- Zero mass and zero cost.
- The motors spin up over tens of milliseconds anyway, which is their mechanical time constant τ, so a short ramp barely slows the response.

## How we'd know it was wrong
- Scope the battery and 3.3 V rails during arming and full-throttle steps in Milestone 6 (requirement E2). If the 3.3 V rail still dips toward brownout, the ramp is too fast or the shared resistance is higher than assumed. In that case, measure the battery's internal resistance.
- If the ramp slows attitude response noticeably on the 1-DOF rig (Milestone 7), apply it only at arming.
