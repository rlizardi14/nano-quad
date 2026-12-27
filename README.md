# Nano Quad: DIY 1S Brushed Quadcopter

A ~115 mm, ~70 g quadcopter that I'm designing and building from scratch on a ~$100 budget. It uses a custom
ESP32-C3 flight controller, discrete MOSFET motor drivers, an ESP-NOW radio link, a 3D-printed PETG frame,
and model-based attitude control.

I'm not using an off-the-shelf flight controller or firmware like Betaflight. I'm building each subsystem
(sensing, motor drive, power, structure, control) myself and testing it before integration. That makes this
a full mechatronics project, not a kit build.

> **Status:** Milestone 0 (requirements and power budget) is complete: mass budget, thrust-to-weight, hover power,
> flight time, peak and stall current ([results below](#milestone-0-results)) and written
> [requirements](docs/requirements.md) with acceptance criteria. Milestone 1 (sensing) is next. The first-round
> hardware is in hand: ESP32-C3 boards, MPU-6050 IMUs, 8520 motors, 65 mm props, MOSFET motor-driver parts and
> the load cell for the thrust stand. Battery and power parts come after the motors are characterized.
> Progress is tracked in the [milestone table](#status) and the [engineering log](docs/log/).

## Approach: predict, then measure

I model every subsystem before I build it, and I check every model against an experiment:

| Model | Validated by |
|---|---|
| Motor thrust and current vs. PWM duty | Load-cell thrust stand (HX711, 1 kg cell) |
| Motor time constant τ (expected ~30–80 ms) | Open-loop pulse response on the 1-DOF rig (gyro) |
| Arm natural frequency (target well above control bandwidth) | Cantilever calc, IMU tap test |
| Airframe moments of inertia | SolidWorks mass properties (prediction) vs. 1-DOF rig identification |
| Attitude dynamics and controller gains | Closed-loop steps on the 1-DOF rig vs. simulation, before free flight |
| Mass budget | Component weigh-in on a 0.01 g scale |

Each log entry follows the same format: **Goal → Prediction → Method → Result → Changes**.

## System architecture

```mermaid
flowchart LR
    GS["Ground station<br/>laptop + ESP32-C3, CSV logging"] -- ESP-NOW --> FC
    subgraph Drone
        BAT["1S LiPo<br/>~450 mAh"] --> REG["3.3 V buck-boost"]
        REG --> FC["Flight controller<br/>ESP32-C3 SuperMini"]
        IMU["MPU-6050 IMU"] -- I²C --> FC
        FC -- PWM x4 --> DRV["4x AO3400A MOSFET<br/>low-side drivers + SS34 flyback"]
        BAT --> DRV
        DRV --> MOT["4x 8520 coreless motors<br/>65 mm props"]
    end
    FC -- telemetry --> GS
```

## Key specifications

| | Target / choice | Rationale |
|---|---|---|
| Frame | ~115 mm, 3D-printed PETG, 10–15 g | In-house printing; TPU prop guards |
| Propulsion | 8520 coreless brushed motors, 65 mm props | Light, cheap, simple low-side drive |
| Motor driver | AO3400A N-MOSFET + SS34 Schottky per motor | Logic-level gate (R_DS(on) spec'd at 2.5 V) works from 3.3 V GPIO |
| Flight controller | ESP32-C3 SuperMini | RISC-V, built-in radio, USB-C, ~$4 |
| IMU | MPU-6050 (GY-521) | 6-axis, I²C, well documented |
| Link | ESP-NOW | Low-latency peer-to-peer, no router or receiver module |
| All-up weight (est.) | 72 g nominal (58–98 g range), incl. 15 % margin | See [Milestone 0 results](#milestone-0-results) |
| Thrust-to-weight | Target ≥ 2.0 | Leaves ~50 % throttle headroom for attitude corrections as the battery sags |

Full acceptance criteria: [`docs/requirements.md`](docs/requirements.md).

## Key design decisions

| Decision | Why |
|---|---|
| 3.3 V **buck-boost** regulator, not an LDO | A 1S pack sags toward 3.3 V under motor load; an LDO drops out and browns out the ESP32 mid-flight |
| **Low-side AO3400A** switches with Schottky flyback diodes and gate pull-downs | Standard brushed-motor topology; ~0.2 W per FET at full throttle with 3.3 V gate drive, to be verified on the bench |
| Motor gates kept **off ESP32-C3 strapping pins** (GPIO 2, 8, 9) and USB pins | A pull-down on GPIO9 forces download mode, and a floating gate at boot can spin a motor |
| PWM at **≥ 20 kHz** | Avoids audible whine and torque ripple |
| **Soft start:** rate-limit motor commands in firmware | Measured winding resistance (0.30 Ω) means ~14.5 A stall per motor; four hard starts at once would pull the regulator input to its 2.7 V limit |
| **Cascaded control:** outer angle loop, inner rate PID on gyro | Standard multirotor structure; each loop can be tuned separately |
| **Anti-aliasing:** MPU-6050 DLPF ~42–98 Hz, IMU soft-mounted | Props spin at ~300–500 Hz; unfiltered vibration would fold into the control band |
| **ESP-NOW** with a laptop ground station first, handheld remote later | Cheap and fully owned link; logging comes before tuning, because you can't tune what you can't measure |
| **PETG** frame, not PLA | Warm motors in press-fit mounts make PLA creep |
| Tune on a **1-DOF rig** before free flight | Lowest-risk way to compare measured step responses against the model |
| Bench supply (0–30 V, 10 A) for all testing through bench integration; **batteries deferred** | Runs all four motors without a pack |
| **Lean 7-milestone plan** | Every test must answer a question nothing else answers; inertia from CAD, τ from the rig ([decision 004](docs/decisions/004-lean-plan.md)) |
| **Wait for thrust-stand data** before changing hardware to fix T/W | The 27 gf thrust figure is one unverified review; trimming parts alone saves ~10 g of the ~16 g needed |

Full write-ups go in [`docs/decisions/`](docs/decisions/).

## Milestone 0 results

All numbers are predictions. Each one gets checked against measurements in later milestones.

**Mass budget.** Every flying part has a nominal mass, a low–high range and a source (listing, datasheet, CAD or
estimate). A 15 % growth margin is added on top. Battery, motors and frame make up ~45 g of the ~63 g subtotal.

| Case | All-up weight | T/W at 27 gf/motor | Hover current | Hover time (80 % of 450 mAh) | Hover C-rate |
|---|---|---|---|---|---|
| Low | 58.5 g | 1.85 | 3.3 A | 6.6 min | 7.3C |
| Nominal | 72.3 g | 1.49 | 4.5 A | 4.8 min | 10.0C |
| High (with prop guards) | 97.8 g | 1.10 | 7.1 A | 3.0 min | 15.8C |

**Hover power (momentum theory).** At nominal weight each rotor needs 0.177 N of thrust. Over a 65 mm disk that
gives an induced velocity of 4.72 m/s and an ideal power of 0.84 W per rotor. Assuming figure of merit 0.4 and
motor efficiency 0.5, the total electrical power is 16.7 W, or 4.5 A at 3.7 V.

**Peak and stall current.** Full throttle scales as I_max = I_hover·(T_max/T_hover)^1.5 = 8.25 A total
(2.06 A per motor). Substituting I_hover ∝ T_hover^1.5 shows I_max depends only on T_max, FM·η and voltage, not on
mass. Winding resistance measured with a four-wire (Kelvin) setup: 0.30 Ω, giving ~14.5 A stall per motor at 4.35 V.

| Part | Rating | Margin at 8.25 A total / 2.06 A per motor |
|---|---|---|
| BT2.0 connector | 9 A continuous, 15 A burst | **1.09** (smallest), 1.82 burst |
| Battery (30C, 450 mAh) | 13.5 A | 1.64 |
| AO3400A | 4.7 A at 70 °C, 30 A pulsed | 2.3; ~0.2 W, ~25–40 °C rise |
| SS34 | 3 A average, 75 A surge | ≥ 1.46 |

**What the numbers say.**
- **Thrust-to-weight is the main risk.** At the one available thrust figure (27 gf per motor), T/W is below 2 in
  every case. Reaching T/W = 2 needs either ≥ 36 gf per motor or a subtotal of ≤ 47 g, about 16 g lighter.
  Removing header pins, a lighter frame and a custom PCB together save only ~10 g.
- **The connector sets the current ceiling.** Full-throttle bursts are fine; sustained full throttle is tight.
  Motors that reach 36 gf would draw ~12.7 A, over the connector's continuous rating but inside its burst rating.
- **Flight time depends as much on FM·η as on mass.** The thrust stand measures that product directly as
  grams of thrust per electrical watt.
- **Decision:** keep the hardware as is until Milestone 3 measures real thrust and efficiency. Order B (battery and
  power parts) waits for that data.

## Status

| # | Milestone | Status |
|---|-----------|--------|
| 0 | Requirements & power budget | Done |
| 1 | Sensing: IMU driver, calibration, complementary filter | Next |
| 2 | Link & telemetry: ESP-NOW, failsafe, CSV logging | Hardware received |
| 3 | Motor drive & thrust stand: T/W go/no-go | Hardware received |
| 4 | Frame: SolidWorks → print → tap test | Not started |
| 5 | Bench integration (no props) | Not started |
| 6 | 1-DOF rig: identify, design, tune, compare to model | Not started |
| 7 | Guarded flight | Not started |

## Budget

The full bill of materials, mass budget and cost tracking are in [`docs/Nano_Drone_BOM.xlsx`](docs/Nano_Drone_BOM.xlsx).
First-round parts cost $32.32; with the remaining test-rig, battery and power parts the projected total is ~$81
against a $100 budget. Battery and power parts (Order B) are deferred until the motor characterization confirms the
current draw.

## Skills this project covers

- **Embedded systems:** ESP32-C3 firmware (Arduino core for ESP32), PWM, I²C, wireless protocol
- **Electronics:** MOSFET motor-driver design, power regulation, decoupling, scope-based debugging
- **Controls:** sensor fusion for attitude estimation, system identification, PID / model-based control
- **Mechanical design:** SolidWorks CAD, design for 3D printing, mass and inertia budgeting
- **Test and validation:** thrust stand, system identification on a 1-DOF rig, data logging and analysis in Python

## Repository layout

| Folder | Contents |
|---|---|
| [`firmware/`](firmware/) | Flight-controller and ground-station sketches (Arduino IDE 2, ESP32-C3) |
| [`electronics/`](electronics/) | Schematics, wiring diagrams, later KiCad PCB |
| [`cad/`](cad/) | SolidWorks source + STEP/STL exports (Git LFS) |
| [`analysis/`](analysis/) | Python scripts/notebooks: sensor analysis, motor-map fitting, control design |
| [`data/`](data/) | Raw CSV test logs (never hand-edited) |
| [`docs/log/`](docs/log/) | Dated engineering log |
| [`docs/decisions/`](docs/decisions/) | Design decision records: alternatives, rationale, outcome |

## Author

**Ricardo Lizardi-Nazario**, Mechanical Engineering (CS minor), Auburn University
[LinkedIn](https://www.linkedin.com/in/ricardo-lizardi)

Licensed under the [MIT License](LICENSE).
