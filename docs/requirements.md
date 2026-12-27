# Nano Quad: Requirements (v0.2, 2026-12-27)

Each requirement has a number to test against, the reason for it, and how and when it gets verified.
**Status:** Met · Predicted to meet · Predicted to miss · Not assessed.
Values marked *(prov.)* are provisional and get finalized at the milestone named.
Milestones refer to the 7-milestone plan (see [decision 004](decisions/004-lean-plan.md)).

**v0.2 changes:**
- Removed the drop-test requirement.
- C3 is now verified with a phone inclinometer.
- Milestones renumbered to the 7-milestone plan.

## Performance
| ID | Requirement | Why | Verify (milestone) | Status |
|---|---|---|---|---|
| P1 | Thrust-to-weight ratio **≥ 2.0** at 3.7 V, flight configuration | Leaves about 50% throttle headroom for attitude corrections as the pack sags (max thrust falls roughly with V²) | Thrust stand T_max (M3) × weighed AUW (M5) | Predicted to miss: 1.49 (27 gf unverified) |
| P2 | All-up weight **≤ 72 g** without guards; hard ceiling = 4·T_max / 2 | Nominal mass budget; the ceiling follows from P1 | Jewelry scale (M4, M5) | Predicted to meet: 72.3 g nominal |
| P3 | Hover endurance **≥ 4 min** *(prov., finalize after M3)* | A useful test-flight length | Thrust-stand gf/W → prediction (M3); timed tethered hover (M7) | Predicted to meet: 4.8 min nominal; FM·η unknown |

## Control and estimation
| ID | Requirement | Why | Verify | Status |
|---|---|---|---|---|
| C1 | Control loop at a fixed rate **≥ 250 Hz**, timing jitter ≤ 10% | Keeps added delay small: φ = ω_c·T_d ≈ 9° at 40 rad/s | Timestamped log (M5) | Not assessed |
| C2 | Gyro anti-aliasing: MPU DLPF **≤ 98 Hz**, or sampling at ≥ 1 kHz with a digital filter | Props run at about 300–500 Hz, which would alias into the control band | Config (M1); gyro spectrum with props spinning (M6) | Not assessed |
| C3 | Static attitude estimate within **±2°** of reference; drift **≤ 1°/min** at rest | Attitude hold can't be more accurate than the estimate it's based on | Phone inclinometer at 3 angles; 1 min still log (M1) | Not assessed |
| C4 | 1-DOF roll step (10°): overshoot **≤ 20%**, 2% settling **≤ 0.5 s** *(prov., finalize from the identified model in M6)* | Defines "stable and responsive"; checks the model | Rig log vs. simulation (M6) | Not assessed |
| C5 | Hover attitude error **≤ 5° RMS** in roll and pitch over 30 s, still air | Practical flight-quality bar | Flight log (M7) | Not assessed |

## Link and safety
| ID | Requirement | Why | Verify | Status |
|---|---|---|---|---|
| S1 | **Failsafe:** motors off within **250 ms** of the last valid packet | A lost link must never leave motors running | Unplug the ground station during a bench run (M2, M5) | Not assessed |
| S2 | **Arming:** no motor output at power-up or reset; requires an arm command with throttle at minimum | Gate pull-downs plus firmware logic; a floating gate can spin a motor | Scope on gates through power cycles (M5) | Not assessed |
| S3 | Command link **≥ 50 Hz**; packet loss **≤ 5%** at **15 m** line of sight | Indoor test area plus margin | Sequence-number log, one range walk (M2) | Not assessed |
| S4 | Telemetry to CSV at **≥ 50 Hz**: attitude, setpoints, motor commands, battery voltage | Tuning and documentation both depend on logs | Log file (M2) | Not assessed |

## Electrical
| ID | Requirement | Why | Verify | Status |
|---|---|---|---|---|
| E1 | Total current **≤ 9 A continuous**, ≤ 15 A bursts | BT2.0 rating, the smallest margin in the power path | Bench supply current at full throttle (M3 one motor, M5 all four) | Predicted to meet: 8.25 A predicted (margin 1.09) |
| E2 | **Soft start (decision 003):** motor-command rise rate limited so the 3.3 V rail never drops below the brownout point and no reset occurs at arm or on a throttle step | 4 simultaneous stalls ≈ 32 A, pulling the regulator input to ≈ 2.75 V (S7V8F3 minimum is 2.7 V) | Scope on battery and 3.3 V rails during arm and throttle steps (M5) | Not assessed |
| E3 | Motor PWM **≥ 20 kHz** | No audible whine, less torque ripple | Scope (M3) | Not assessed |
| E4 | Battery voltage measured within **±50 mV**; low-voltage warning at **3.5 V under load** | Protects the pack; P1 margin shrinks as voltage sags | ADC vs. multimeter (M5) | Not assessed |

## Mechanical
| ID | Requirement | Why | Verify | Status |
|---|---|---|---|---|
| M1 | Arm first natural frequency **≥ 80 Hz** | Keeps arm vibration away from the control bandwidth | Cantilever calc + IMU tap test (M4) | Predicted to meet: ~80 Hz with 4 mm arm (calc) |
| M2 | Prop tip-to-tip clearance **≥ 10 mm** | 65 mm props on a 115 mm diagonal leave 16 mm | CAD (M4) | Predicted to meet: 16 mm |

## Constraints
- Total cost **≤ $100** (about $81 projected).
- 1S battery, brushed 8520 motors, ESP32-C3 own firmware, 3D-printed PETG frame.
- Motor gates kept off GPIO 2, 8, 9, 18 and 19.
- Props go on only for the thrust stand (M3), the rig (M6) and flight (M7), never on the integration bench (M5).
- Safety glasses for any spin test. LiPo charged in the bag.
