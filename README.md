# PIKU 2.1 Rev A — Physical Development

PIKU 2.1 Rev A is a four-wheel ESP32-S3 environmental-inspection research robot. This repository documents the built prototype, its standalone control behavior, and the limits of its evidence. Firmware lives in the separate Advanced Firmware repository.

![PIKU 2.1 Rev A physical prototype](figures/robot/Piku2.1_Rev_A.jpeg)

**Current status:** Physically validated standalone research prototype — 2026-10-01. The project owner reported a supervised functional PASS for V3.2. This is not a quantified performance benchmark or safety certification.

| Frozen firmware reference | Identity |
| --- | --- |
| Executable source | `41281d8325d88c70e074e008a2550a1164102132` |
| Final master merge | `93a44eff1445fb675fdf737645988436b1883cbc` |
| Release tag | `revA-standalone-v3.2-physical-validated-20261001` |

The earlier `v2.1-revA-final` release remains part of project history. V3.2 is the current standalone behavior reference. The firmware still reports `2.1.0-revA-stage2` internally; that version string was not changed for V3.2.

## Why this platform exists

Rev A combines mobile sensing, local safety decisions, reactive navigation, and browser-based human supervision in a low-cost CPS research prototype. It extends earlier PIKU stages with an ESP32-S3, separate motor and peripheral power rails, more diagnostics, and MPU6050-assisted relative turns. It is a platform for supervised experiments, not a commercial inspection product.

## Hardware at a glance

| Subsystem | Implemented hardware and role |
| --- | --- |
| Controller and drive | ESP32-S3 N16R8, L298N, four geared motors on a 4WD chassis |
| Obstacle sensing | Servo-mounted HC-SR04 scans left/front/right; two low front IR sensors provide local close-obstacle evidence |
| Motion evidence | MPU6050 supports short-term relative turns, without absolute heading or odometry |
| Environment | DHT22, relative/uncalibrated MQ-2, and optical flame module |
| Supervision | ESP32-S3-served dashboard, SH1106 OLED, and secondary experimental nRF24 path |
| Power | Separate 6.2 V motor-driver and 5.2 V logic/peripheral rails with common ground |

See [hardware architecture](docs/HARDWARE_ARCHITECTURE.md), [power/interfaces](docs/POWER_AND_INTERFACE_ARCHITECTURE.md), and the [author-estimated BOM](docs/HARDWARE_BOM_AND_COST.md). The hardware design did not change in V3.2.

## How the software controls motion

The firmware services sensing, browser commands, safety, Manual or AUTO control, telemetry, display, and radio in a cooperative loop. Safety and operator STOP take priority over ordinary motion. `NavigationManager` handles normal AUTO, boxed-in recovery, and sonar reacquisition; `MotorController` applies the resulting drive action. These are state-machine responsibilities, not independent real-time tasks. See [software architecture](docs/SOFTWARE_ARCHITECTURE.md).

### Manual: operator-supervised

The dashboard offers Forward, Backward, Left, Right, STOP, speed, and Pivot/Spin turning. A held command is refreshed; release, STOP, mode change, an applicable lost control session, or the 750 ms command timeout stops motion.

Fresh finite FRONT sonar at **20 cm or less** blocks Forward; **25 cm or more** clears that ultrasonic block. Between 20 and 25 cm the previous block state remains. Trusted `ClearNoEcho` does not create a sonar-only block. `SensorFault` or `Stale` also does not, by itself, disable Manual movement. Front IR remains an independent immediate Forward guard. Backward and turning are operator-supervised; there is no rear obstacle sensor or verified rear clearance.

An intentional Manual flame/gas override bypasses **only** the local flame/gas movement lock. Detection remains visible. STOP, dead-man/session rules, critical temperature, known obstacles, and other higher-priority conditions still apply. Override is not a declaration of safety.

### AUTO: normal reactive navigation

Normal AUTO reacts to current front sonar and IR evidence. A finite front obstacle at or below **20 cm** starts ordinary avoidance:

**obstacle → stop → bounded short reverse → left/front/right scan → usable side → approximately 35° gyro-assisted turn → fresh decision**

A trusted `ClearNoEcho` is operationally OPEN for path selection. If no path is safe, AUTO remains stopped and retries within its bounds. This is local reactive behavior; it does not map the room or plan a global route.

### Boxed-in Recovery V3.2

A trusted complete scan is immediately boxed-in only when **left, front, and right are each finite and strictly below 30 cm**. Any trusted `ClearNoEcho` prevents that classification. Recovery obtains a usable heading, then hands control straight back to normal AUTO:

**trusted scan → choose and lock left or right → approximately 25° turn → stop → front check**

A finite front result **at least 30 cm**, or `ClearNoEcho`, ends recovery immediately. If front remains blocked, only the locked side is checked before another same-side increment. A selected-side finite result **7 cm or less** vetoes the pivot. A mission allows at most **seven** recovery turns. Failure stops the robot and applies about **2,500 ms** cooldown before a fresh mission. These are prototype control constants.

Either front IR sensor can interrupt recovery motion. The robot stops, commands a **200 ms** backward pulse, stops and checks IR, and repeats only while IR stays active, up to **five pulses per mission**. IR does not choose or change the locked side. Once IR clears, recovery checks front and continues on that same side only if needed. Reverse is timed; rear clearance is not sensor verified. See [autonomous navigation and control](docs/AUTONOMOUS_NAVIGATION_AND_CONTROL.md).

## Sensor faults and automatic resume

| Sonar state | Meaning | Dashboard |
| --- | --- | --- |
| `DistanceValid` | Trusted finite range | VALID with centimetres |
| `ClearNoEcho` | No useful return; operationally OPEN | OPEN |
| `SensorFault` | Untrusted fault | FAULT |
| `Stale` | Old, untrusted result | STALE |

`ClearNoEcho` is not a measured long distance. In AUTO or recovery, `SensorFault` or `Stale` stops motors, cancels the active gyro turn, recovery commitment, and IR backoff, and discards stale movement. `SONAR_REACQUIRE` then samples front only with motors off: no spin, reverse, or repeated full scan. STOP, web control, and hazard handling stay active. Two consecutive fresh trusted front results, finite or `ClearNoEcho`, cause a fresh AUTO decision and automatic resume. No reboot or second AUTO click is needed. The approximately **1,000 ms** fast observation window is diagnostic; a continuing fault keeps the robot stopped with lightweight retry.

The HC-SR04 cannot perfectly distinguish a disconnected LOW echo line from a genuine no-return. OPEN is an operational decision, not proof of unlimited empty space.

## Hazards, dashboard, and communication

Flame and gas detection can stop AUTO and remain visible on the dashboard; a recoverable hazard requires continuous clearance before a fresh AUTO decision. Critical temperature retains separate stop authority. The browser dashboard is served on the robot through direct SoftAP or provisioned STA/Home Wi-Fi. The Control page puts mode, turn mode, speed, override when applicable, alarms, movement/STOP, and servo controls ahead of diagnostics. `/ping` heartbeat and `/data` telemetry serve distinct roles. nRF24 is secondary experimental communication, not the browser control path. Use the unauthenticated HTTP dashboard on a trusted, supervised network. See [communication and dashboard](docs/COMMUNICATION_AND_DASHBOARD.md) and [responsible use](docs/SAFETY_AND_RESPONSIBLE_USE.md).

## Validation and limits

The frozen V3.2 source passed the PlatformIO build, **10/10 native C++ tests**, **3/3 Python tests**, and dashboard JavaScript parsing. Build use was **58,740 / 327,680 bytes RAM** and **1,038,217 / 6,553,600 bytes flash**. The project owner separately reported a supervised functional physical PASS for the final behavior. [Testing and validation](docs/TESTING_AND_VALIDATION.md) separates these results from older dated observations.

Exact latency distributions, turn-angle error distributions, reverse displacement, RF reliability statistics, and formal safety benchmarks were not instrumented. IR coverage is local, MQ-2 is not a calibrated gas-concentration instrument, and the robot lacks rear sensing and encoders. See [limitations and evidence boundaries](docs/LIMITATIONS_AND_EVIDENCE_BOUNDARIES.md).

## Documentation map and next stage

| Read this for | Document |
| --- | --- |
| Responsibilities and control priority | [Software architecture](docs/SOFTWARE_ARCHITECTURE.md) |
| Normal AUTO, boxed recovery, fault reacquisition | [Autonomous navigation and control](docs/AUTONOMOUS_NAVIGATION_AND_CONTROL.md) |
| Software checks, owner-reported physical result, historical evidence | [Testing and validation](docs/TESTING_AND_VALIDATION.md) |
| Engineering contribution and research positioning | [Engineering contribution](docs/ENGINEERING_CONTRIBUTION.md) and [roadmap](docs/RESEARCH_PLATFORM_ROADMAP.md) |
| Next software migration | [Stage 4 CPS integration context](docs/STAGE4_CPS_INTEGRATION_CONTEXT.md) |
| Release history and disclosure checks | [Changelog](CHANGELOG.md) and [public release checklist](docs/PUBLIC_RELEASE_CHECKLIST.md) |

The existing software architecture and dashboard screenshots were created before V3.2; where they show older control or sonar labels, treat those portions as **historical/outdated figures**. The text documents and frozen firmware define current behavior. Figures were not edited for this synchronization.

**Next software-development stage:** migrate the frozen standalone V3.2 behavior into the separate Stage 4 CPS integration without replacing its coordinator, registration, radio, lease, endpoint, telemetry, Wi-Fi, or Node V1 architecture. Stage 4 has **not** yet been shown to contain V3.2 behavior. No Stage 4 migration is performed here.

This repository contains project documentation and figures, not the frozen firmware source or credentials. Its prototype hardware cost is author-estimated at **BDT 5,005**, excluding labor and development overhead. No open-source license or safety certification is implied.