# PIKU 2.1 Rev A — Physical Development and Cyber-Physical Systems Research Platform

**ESP32-S3 Mobile Robotic CPS for Environmental Inspection, Priority-Aware Control, Reactive Navigation, and Human-Supervised Monitoring**

> **Repository status:** Private research documentation. Standalone PIKU 2.1 Rev A development is frozen at firmware tag `v2.1-revA-final`, commit `8f6f2dc9a9aa507493003fda701efd953d3b13cd`.

<p align="center">
  <img src="figures/robot/Piku2.1_Rev_A.jpeg" alt="PIKU 2.1 Rev A physical prototype" width="820">
</p>

<p align="center"><em>PIKU 2.1 Rev A standalone mobile robotic research prototype.</em></p>

## Overview

PIKU 2.1 Rev A is a physically validated, four-wheel mobile cyber-physical-systems (CPS) research prototype built around an ESP32-S3 DevKitC-1 N16R8. It combines local sensing, priority-aware embedded control, reactive obstacle recovery, environmental monitoring, and browser-based human supervision in one low-cost platform.

The repository is the publication-safe engineering record of the physical prototype. It documents the implemented architecture and its evidence boundaries; it does not contain the research manuscript, private firmware source, credentials, or later Stage-4 source code.

## Why PIKU 2.1 Rev A Was Developed

Rev A advances the earlier PIKU V2.0 and V2.0.1 mobile environmental-inspection platforms. It moves the mobile node to the ESP32-S3 N16R8, separates motor and logic/peripheral power domains, broadens sensing and diagnostics, adds MPU6050-assisted relative turning, and strengthens cooperative safety and autonomous recovery behavior. The goal was a more capable standalone experimental platform before multi-node integration—not a commercial robot or certified safety system.

## Position in the Research Platform

| Stage | Status | Role |
| --- | --- | --- |
| PIKU V1 | Implemented historical stage | Early mobile-robotics foundation |
| [PIKU V2.0](https://github.com/hhh-habib/PIKU-V2.0-Physical-Development) | Implemented historical stage | ESP32 environmental sensing, manual/AUTO operation, SoftAP supervision, directional ultrasonic inspection |
| [PIKU V2.0.1](https://github.com/hhh-habib/PIKU-V2.0.1-Physical-Development) | Implemented historical stage | Improved sensing, hazard behavior, dashboard, validation, and autonomous-operation refinement |
| **PIKU 2.1 Rev A** | **Implemented and validated** | ESP32-S3 standalone mobile node documented here |
| Stage-4 multi-node CPS integration | Implemented later research layer | CPS Node V1, PIKU V2.0.1, and PIKU 2.1 Rev A under shared human supervision |
| Higher-capability PIKU/CPS stages | Planned/future | Improved mechanics and power, perception, heterogeneous control, localization, mapping, ROS 2, Edge AI, and distributed decision support |

Firmware and later CPS-integration development are maintained in separate private research repositories. See the [research roadmap](docs/RESEARCH_PLATFORM_ROADMAP.md) and [Stage-4 context](docs/STAGE4_CPS_INTEGRATION_CONTEXT.md).

## Key Engineering Contributions

- Hardware/software co-design around a compact ESP32-S3 mobile node.
- Separate 6.2 V motor-driver and 5.2 V logic/peripheral rails with a shared ground reference.
- Multi-zone obstacle evidence from two reflective IR sensors and a servo-mounted HC-SR04.
- Cooperative, priority-aware control in which STOP and hazards retain authority over ordinary motion.
- Non-blocking reactive obstacle recovery with fresh scans and gyro-assisted relative turns.
- Local SoftAP/STA supervision, telemetry, diagnostics, OLED status, and a secondary bounded nRF24 path.
- Iterative physical validation with explicit separation between direct observations, retrospective estimates, configuration values, and unmeasured quantities.

The contribution is the integrated engineering architecture and validated research platform, not the invention of the individual commercial modules. Details are in [Engineering Contribution](docs/ENGINEERING_CONTRIBUTION.md).

## System Architecture

```mermaid
flowchart TB
    H[Human supervisor] <--> W[Local web dashboard]
    W <--> E[ESP32-S3 embedded state and priority control]
    ENV[Physical environment] --> S[Ultrasonic, IR, IMU, DHT22, MQ-2, flame sensing]
    S --> E
    E --> A[Motor driver, motors, and scanning servo]
    A --> ENV
    E --> O[SH1106 local display]
    E -. bounded secondary path .-> R[nRF24 radio]
```

The architecture is cyber-physical because sensed environmental state changes embedded decisions, those decisions actuate the robot, and the resulting physical change is sensed again. Human supervision remains connected through the local dashboard. Mermaid sources are retained in [`architecture_source/`](architecture_source/).

### Software Architecture

![PIKU 2.1 Rev A software architecture](figures/architecture/PIKU_2.1_Rev_A_Software_Architecture.png)

The software architecture summarizes the cooperative sensing, safety, navigation, control, communication, dashboard, and physical-actuation flow of the standalone Rev A prototype.

## Hardware Architecture

The platform uses an ESP32-S3 DevKitC-1 N16R8, four 6 V geared motors on a 4WD chassis, an L298N driver, SG90 scanning servo, HC-SR04, dual reflective IR sensors, MPU6050, DHT22, MQ-2, digital flame sensor, SH1106 OLED, and nRF24L01+PA+LNA through a regulated adapter.

Two implemented 47 kΩ/100 kΩ dividers condition the HC-SR04 ECHO and MQ-2 analog signals before the ESP32-S3 inputs. There is no physical buzzer, wheel encoder, compass, camera, STM32, or Raspberry Pi in Rev A. See [Hardware Architecture](docs/HARDWARE_ARCHITECTURE.md).

### Technical Blueprint

![PIKU 2.1 Rev A technical blueprint](figures/architecture/PIKU_2.1_Rev_A_Technical_Blueprint_Black.png)

The technical blueprint provides a compact visual overview of the physical prototype, major hardware interfaces, power architecture, and implementation layout.

## Power Architecture

```mermaid
flowchart TB
    B[3 x 18650 cells in 3S] --> P[3S 12.6 V charging/protection board]
    P --> SW[Master switch]
    SW --> B1[LM2596 #1<br/>6.2 V motor-driver rail]
    SW --> B2[LM2596 #2<br/>5.2 V logic/peripheral rail]
    B1 --> L[L298N<br/>motor-power branch only]
    L --> M[Four 6 V geared motors]
    B2 --> C[ESP32-S3 VIN]
    B2 --> F[SG90, HC-SR04, MQ-2,<br/>regulated nRF24 adapter]
    C --> V[ESP32-S3 3.3 V rail]
    V --> T[Dual IR, DHT22, flame module,<br/>MPU6050, SH1106 OLED]
```

All grounds are common. The L298N ENA and ENB jumpers are removed; ENA and ENB are physically tied and driven by shared GPIO18 PWM. The 5V-EN jumper remains installed, and the L298N has no external connection to the 5.2 V peripheral rail. See [Power and Interface Architecture](docs/POWER_AND_INTERFACE_ARCHITECTURE.md).

## Embedded Software Architecture

The frozen firmware uses cooperative subsystem servicing and state-machine progression. `main.cpp` coordinates modes and the priority service loop; `SafetyManager` owns safety authority; `NavigationManager` owns AUTO progression; `SensorManager` prepares coherent evidence; `MotorController` and `DriveCommandHandler` own motion output; and `PriorityWebServer`, `WebDashboard`, and `DashboardPublisher` support local supervision. `ServoScanner`, `ImuManager`, `DisplayManager`, and `RadioManager` provide bounded support services.

This architecture is not described as one RTOS task per component and makes no hard-real-time guarantee. See [Software Architecture](docs/SOFTWARE_ARCHITECTURE.md).

## Priority-Aware Control

The implemented priority model keeps safety and motion authority ahead of presentation work:

1. STOP retains immediate authority.
2. Active hazards interrupt ordinary autonomous behavior.
3. Manual movement remains valid only while command refresh and deadman conditions are satisfied.
4. AUTO decisions require fresh, trustworthy obstacle evidence.
5. Dashboard, display, environmental sampling, and radio services are cooperatively bounded below safety/motion work.

The design supports supervised research operation; it is not formal functional-safety certification.

## Autonomous Navigation and Recovery

The validated reactive sequence is:

`obstacle evidence → STOP → reverse preparation → reverse → settle → fresh LEFT/FRONT/RIGHT scan → select safe direction → gyro-assisted relative SPIN → STOP → fresh sensing → continue or re-evaluate`

LEFT and RIGHT low-mounted reflective IR sensors complement the higher servo-mounted ultrasonic scan. The MPU6050 assists short-term relative rotation. The configured target is 35°; observed physical turns were approximately 30–35°. This is reactive autonomous navigation and obstacle recovery—not SLAM, localization, mapping, absolute heading, trajectory tracking, or global path planning. See [Autonomous Navigation and Control](docs/AUTONOMOUS_NAVIGATION_AND_CONTROL.md).

## Sensor and Environmental Monitoring

| Evidence source | Implemented role | Boundary |
| --- | --- | --- |
| HC-SR04 on SG90 | Front ranging and LEFT/FRONT/RIGHT scans | `-1 / no echo` remains a no-valid-echo state, not a calibrated long distance |
| Left/right reflective IR | Low front-left and front-right obstacle zones | Target, angle, distance, and lighting sensitive; black targets were unreliable |
| MPU6050 | Motion state, tilt, and short-term gyro-Z turn integration | No compass, absolute heading, odometry, or localization |
| DHT22 | Temperature and humidity telemetry | No independent metrology calibration reported |
| MQ-2 | Relative gas/smoke ADC indication | Uncalibrated; no ppm or gas-identification claim |
| Flame module DO | Prototype optical hazard input | Not certified fire detection; optical susceptibility remains |

## Communication and Dashboard

The ESP32-S3 serves the dashboard locally. A supervisor can connect directly through SoftAP or through a provisioned 2.4 GHz STA/home network. This is not a cloud-control architecture: embedded control and safety remain on the ESP32-S3. Wi-Fi/HTTP is the primary interactive path; nRF24 is a bounded secondary experimental M2M path.

<table>
  <tr>
    <td align="center"><img src="figures/dashboard/Overview.png" alt="Overview dashboard view" width="360"><br><sub>Overview</sub></td>
    <td align="center"><img src="figures/dashboard/Control.png" alt="Control dashboard view" width="360"><br><sub>Control</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="figures/dashboard/Sensors.png" alt="Sensors dashboard view" width="360"><br><sub>Sensors</sub></td>
    <td align="center"><img src="figures/dashboard/Communication.png" alt="Communication dashboard view" width="360"><br><sub>Communication</sub></td>
  </tr>
  <tr>
    <td colspan="2" align="center"><img src="figures/dashboard/Systems.png" alt="Systems dashboard view" width="520"><br><sub>Systems</sub></td>
  </tr>
</table>

See [Communication and Dashboard](docs/COMMUNICATION_AND_DASHBOARD.md).

## Physical Prototype

<table>
  <tr>
    <td align="center"><img src="figures/robot/front_side.png" alt="PIKU front view" width="390"><br><sub>Front</sub></td>
    <td align="center"><img src="figures/robot/left_side.png" alt="PIKU left-side view" width="390"><br><sub>Left</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="figures/robot/rear_side.png" alt="PIKU rear view" width="390"><br><sub>Rear</sub></td>
    <td align="center"><img src="figures/robot/up.png" alt="PIKU top view" width="390"><br><sub>Top: controller, power converters, sensing, radio/display, wiring, and physical integration</sub></td>
  </tr>
</table>

The photographs show an exposed research prototype. Visible wiring and module placement are evidence of the tested physical integration, not a production enclosure.

## Experimental Validation

Evidence is reported with its original strength:

| Evidence class | Supported result |
| --- | --- |
| **Direct observation — 10 September baseline** | Final unified firmware exercised for approximately 30 minutes; SoftAP and STA had been physically demonstrated; reactive recovery and environmental paths operated in the tested prototype |
| **Direct observation — 14 September integrated run** | STA/AUTO operation at 80% commanded speed in an approximately 200 ft² room; repeated avoidance with no observed physical collision during that run; dashboard remained available; a flame stimulus interrupted motion, maintained the alarm, and allowed AUTO continuation after clearance |
| **Retrospective operator estimate** | Approximately 15–20 obstacle encounters in the principal room run; repeated approximately 20-, 25-, and 30-minute sessions; hazard path exercised more than 10 times; recovery observed at 80–100% commanded settings |
| **Configuration value** | 35° relative-turn target; 750 ms Manual deadman; configured ultrasonic thresholds |
| **Unmeasured quantity** | Formal collision probability, reliability, wheel speed, calibrated angular accuracy, RF/latency distributions, battery endurance, gas concentration, and calibrated long-range ultrasonic performance |

Frozen clean-build record: RAM 53,524 / 327,680 bytes (16.3%); flash 1,009,317 / 6,553,600 bytes (15.4%). Full boundaries are in [Testing and Validation](docs/TESTING_AND_VALIDATION.md).

## Prototype Hardware Cost

The author-estimated prototype component cost is **BDT 5,005**. This hardware-only estimate excludes labor, engineering development time, computer equipment, tools, shipping, fabrication overhead, and unlisted development resources. It is not a production BOM or commercial unit cost. See [Hardware BOM and Cost](docs/HARDWARE_BOM_AND_COST.md).

## Stage-4 CPS Integration Context

After standalone Rev A validation, the robot later participated in a separate Stage-4 research layer with PIKU V2.0.1 and [CPS Node V1](https://github.com/hhh-habib/CPS-Node-V1-Physical-Development). Stage 4 added a shared communication and supervision context while keeping motion control and safety local to each robot/node.

Stage-4 behavior is not part of the standalone Rev A paper baseline, and no Stage-4 source is included here. The relationship is documented in [Stage-4 CPS Integration Context](docs/STAGE4_CPS_INTEGRATION_CONTEXT.md).

## Research Platform Roadmap

Implemented stages progress from PIKU V1 through V2.0, V2.0.1, Rev A, and the later Stage-4 multi-node layer. Planned research may explore improved mechanics and power, camera perception, ESP32-S3/STM32 partitioning, richer communications, calibrated sensing, localization/mapping, Raspberry Pi-class computing, ROS 2, Edge AI, and distributed intelligent CPS research. Future items are not current capabilities.

See [Research Platform Roadmap](docs/RESEARCH_PLATFORM_ROADMAP.md).

## Current Limitations

Rev A uses an L298N with voltage loss, shared motor PWM, open-loop mobility, and no encoders, absolute heading, localization, mapping, or SLAM. Reflective IR is target-sensitive; MQ-2 is uncalibrated; the flame sensor is optically limited; networking observations are environment-specific; HTTP is unauthenticated; exposed wiring remains; and energy endurance, latency, and RF distributions were not formally characterized. See [Limitations and Evidence Boundaries](docs/LIMITATIONS_AND_EVIDENCE_BOUNDARIES.md).

## Repository Structure

```text
.
├── README.md
├── CHANGELOG.md
├── architecture_source/        # Auditable Mermaid sources
├── docs/                       # Engineering and evidence documentation
└── figures/
    ├── circuit/                # Simplified interconnection/power overview
    ├── dashboard/              # Five implemented dashboard views
    └── robot/                  # Selected physical prototype photographs
```

## Publication Status

Research manuscript preparation and supervisor/conference review are maintained separately. Formal publication metadata and citation information will be added after publication.

No manuscript or draft is distributed in this repository. No claim of acceptance, submission, or publication is made here.

## Researcher / Development Lead

**Md. Habibur Rahman Habib**

**First Author & Lead Developer / System Architect — Hardware and Embedded Software, PIKU 2.1 Rev A**

Department of Electrical and Electronic Engineering  
Independent University, Bangladesh

## Responsible Use

PIKU 2.1 Rev A is a supervised research prototype. Its MQ-2 and flame modules are not certified safety detectors, and its prototype electrical layout is not an industrial production reference. Operate with battery, polarity, voltage-divider, moving-part, and accessible power-cutoff precautions described in [Safety and Responsible Use](docs/SAFETY_AND_RESPONSIBLE_USE.md).

Before any future visibility change, complete the [Public Release Checklist](docs/PUBLIC_RELEASE_CHECKLIST.md). No open-source license is granted by this repository at this time.
