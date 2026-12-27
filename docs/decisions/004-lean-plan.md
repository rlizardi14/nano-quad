# 004: Lean plan: 9 milestones become 7, redundant tests cut

**Date:** 2026-12-27 · **Status:** Accepted

## Context
Every step in the plan was reviewed against one test: does it make the drone fly controllably, or answer a question nothing else in the plan answers?

## Decision
**Cut:**
- **Bifilar pendulum.** Inertia is predicted from SolidWorks mass properties, using measured part masses.
- **IR rotor-speed sensor.** The motor time constant τ is identified on the 1-DOF rig from gyro data.
- **Arm FEA.** The hand calculation sizes the arm and the IMU tap test verifies it.
- **Drop-test requirement.**
- **Protractor jig.** A phone inclinometer is the reference instead.
- **Weighing small parts individually.** The assembled driver board gets weighed instead.
- **M2 hardware kit and spare motor set.**
- **Per-session repo logs and monthly reviews.**
- **3-DOF gimbal and pre-flight stretch goals.**

**Merged:** the rig needs the integrated drone, so bench integration moves before it. Model identification, control design and tuning become one rig milestone.

| # | Milestone |
|---|---|
| 1 | Sensing |
| 2 | Link and telemetry |
| 3 | Motor drive + thrust stand: T/W go/no-go, then Order B |
| 4 | Frame |
| 5 | Bench integration (no props) |
| 6 | 1-DOF rig: predict (CAD inertia + thrust slope) → identify (open-loop pulses) → design → closed-loop steps vs. prediction |
| 7 | Flight |

## Rationale
- Each cut item was either a second measurement of the same quantity, or a quantity the rig measures directly.
- The predict-then-measure comparison survives:
  - The prediction comes from CAD inertia, the thrust-stand slope and the arm length.
  - The measurement comes from rig identification and the closed-loop response.
- Projected cost falls from about $94 to about $81.

## How we'd know it was wrong
Rig identification turns out too noisy to fit τ and the gain, for example because the pivot friction is too high or the pulses are too short. In that case, add back the cheapest independent measurement that fixes it.
