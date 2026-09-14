# Software Architecture

## Baseline and scope

This document describes the validated standalone architecture referenced by firmware tag `v2.1-revA-final` and commit `8f6f2dc9a9aa507493003fda701efd953d3b13cd`. Source code is maintained in a separate private research repository and is intentionally absent here.

## Component responsibilities

| Component | Ownership |
| --- | --- |
| `main.cpp` | Initialization, mode transitions, priority service loop, and Manual coordination |
| `NavigationManager` | Non-blocking AUTO navigation, scanning, turn, retry, stuck-suspicion recovery, and hazard-recovery progression |
| `SafetyManager` | Hazard classification and motion authority |
| `SensorManager` | Scheduled acquisition, freshness/health qualification, and coherent sensor snapshots |
| `MotorController` | L298N direction and shared-PWM ownership |
| `DriveCommandHandler` | Manual command validation and Pivot/Spin dispatch |
| `ServoScanner` | LEFT/FRONT/RIGHT head positioning |
| `ImuManager` | MPU6050 sampling, health, motion/tilt state, and short-term gyro-Z evidence |
| `WebDashboard` | SoftAP/STA networking, HTTP endpoints, commands, and telemetry JSON |
| `PriorityWebServer` | Control-priority request handling |
| `DashboardPublisher` | Change-aware, rate-bounded telemetry publication |
| `DisplayManager` | Local OLED telemetry and warnings |
| `RadioManager` | Bounded nRF24 heartbeat and receive handling |

## Data and control flow

```mermaid
flowchart TB
    H[Human supervisor] <--> D[WebDashboard]
    D <--> P[PriorityWebServer]
    P <--> R[Request and control layer in main.cpp]
    R --> SAF[SafetyManager]
    R --> NAV[NavigationManager]
    R --> SEN[SensorManager]
    SEN --> SAF
    SEN --> NAV
    SAF --> ACT[MotorController and DriveCommandHandler]
    NAV --> ACT
    NAV <--> SER[ServoScanner]
    NAV <--> IMU[ImuManager]
    ACT --> ROBOT[Physical robot]
    ROBOT --> SEN
    SEN --> PUB[DashboardPublisher]
    PUB --> D
    SEN --> DISP[DisplayManager]
    R <--> RADIO[RadioManager]
```

The firmware is cooperative and state-machine driven. The architecture deliberately leaves service opportunities between maneuver steps so HTTP handling, STOP, mode changes, sensing, telemetry, and Manual deadman checks can continue. Components are not claimed to be independent RTOS tasks, and no hard-real-time or deterministic latency guarantee is made.

## Priority and authority

1. **STOP and mode changes:** retain immediate operational authority.
2. **Safety evidence:** active hazards and serious stale/fault conditions can block motion.
3. **Motion control:** Manual validity/deadman and current AUTO state determine requested actuation.
4. **Fresh sensing:** AUTO forward motion and post-maneuver continuation depend on current trustworthy evidence.
5. **Presentation/support:** telemetry publication, OLED updates, environmental sampling, and nRF24 work are rate bounded or deferred below urgent control work.

This is a priority-aware software design, not a certified safety architecture.

## Manual command lifecycle

The dashboard exposes forward, reverse, left, right, STOP, speed, and turn-mode controls. Pivot energizes only the outside motor side; Spin drives the sides in opposite directions. A held movement control refreshes approximately every 250 ms. The firmware stops active Manual movement after 750 ms without a valid refresh. Pointer/touch release, cancellation, visibility loss, page exit, STOP, mode changes, and safety events preserve explicit stop behavior.

Manual forward requests remain subject to fresh front-ultrasonic safety checks. The timing constants bound command validity but do not represent measured end-to-end network latency.

## Sensor evidence and freshness

`SensorManager` distinguishes finite ultrasonic data, clear/no-echo conditions, faults, and stale evidence. `NavigationManager` aggregates directional samples conservatively and asks for fresh sensing after maneuvers. A clear reading from one sensing zone does not automatically cancel an obstacle reported by another valid zone.

Environmental evidence feeds `SafetyManager`. Recoverable hazards keep the robot stopped while active; continuous clearance is then followed by a fresh scan before AUTO continuation. Nonrecoverable or serious fault conditions retain stop/re-arm authority.

## Telemetry, dashboard, display, and radio

`DashboardPublisher` publishes changed telemetry at bounded rates to the embedded web interface. The dashboard presents sensor, safety, navigation, network, radio, and system state. `DisplayManager` provides a compact local view. `RadioManager` maintains the secondary nRF24 path without making peer reachability a prerequisite for dashboard operation.

Wi-Fi/HTTP remains the primary interactive path. The dashboard is served locally by the ESP32-S3; there is no external application server or cloud-control dependency.

## Build footprint

The frozen clean-build record reports:

| Resource | Used / available | Reported proportion |
| --- | ---: | ---: |
| RAM | 53,524 / 327,680 bytes | 16.3% |
| Flash | 1,009,317 / 6,553,600 bytes | 15.4% |

These build figures do not establish runtime heap/stack margin, execution-time bounds, or a computational benchmark.
