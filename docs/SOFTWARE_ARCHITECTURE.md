# Software Architecture

## Scope and control picture

This is the research-facing explanation of the **frozen standalone V3.2** system: executable source `41281d8325d88c70e074e008a2550a1164102132`, release tag `revA-standalone-v3.2-physical-validated-20261001`. The source is in the Advanced Firmware repository. The earlier `v2.1-revA-final` baseline is historical.

The ESP32-S3 uses one cooperative service loop and state-machine phases. The browser requests actions, but embedded safety and motor control retain authority.

```text
Sensors and browser commands
          ↓
Safety decisions and operator STOP
          ↓
Mode control: Manual or AUTO
          ↓
Manual held command | AUTO normal navigation / locked recovery / sonar reacquisition
          ↓
MotorController → L298N → wheels
```

STOP, mode changes, active hazards, known obstacle guards, and applicable control-session/dead-man rules are evaluated around motion work. Presentation and auxiliary services continue in bounded opportunities. This architecture has no hard-real-time latency or certified functional-safety claim.

## Responsibilities

| Actual component | Responsibility |
| --- | --- |
| `main.cpp` | Initialization, cooperative loop, mode transitions, Manual command lifecycle, and service priority |
| `SensorManager` | Scheduled sensing, freshness/health qualification, and coherent snapshots |
| `SafetyManager` | Environmental hazards, obstacle evidence, and motion authority |
| `DriveCommandHandler` / `MotorController` | Manual command dispatch and final L298N direction/shared-PWM output |
| `NavigationManager` | AUTO decisions, normal avoidance, boxed recovery, hazard continuation, and `SONAR_REACQUIRE` |
| `ServoScanner` / `ImuManager` | Directional ultrasonic head and short-term gyro-assisted relative turns |
| `PriorityWebServer` / `WebDashboard` | Priority HTTP control, embedded dashboard, commands, and telemetry endpoints |
| `DashboardPublisher` | Changed, rate-bounded telemetry publication |
| `DisplayManager` / `RadioManager` | Local OLED status and bounded secondary nRF24 service |

These names describe source components, not one independent RTOS task per row. `NavigationManager` uses phases and timestamps so STOP, sensing, web requests, and hazards can be serviced between maneuver steps.

## Sensor meaning and decision priority

| Ultrasonic state | Decision meaning |
| --- | --- |
| `DistanceValid` | Fresh trusted finite range; compare centimetres with the applicable threshold |
| `ClearNoEcho` | Trusted no useful return; operationally OPEN without inventing a distance |
| `SensorFault` | Untrusted fault |
| `Stale` | Old/untrusted sample |

IR sensors watch low front zones; the servo-mounted HC-SR04 watches another zone. One sensor's open result does not erase a known obstacle from another. The HC-SR04 no-return state is not proof of infinite empty space.

Explicit STOP and mode transitions preempt ordinary motion. Critical temperature and other higher-priority safety conditions remain authoritative. Flame/gas detection interrupts AUTO; an intentional Manual override bypasses only its local flame/gas movement lock while preserving visibility and all independent stops. Sonar Fault/Stale stops **AUTO and recovery**, but by itself does not remove operator-supervised Manual movement authority.

## Manual control

The browser provides Forward, Backward, Left, Right, STOP, speed, and Pivot/Spin mode. Held controls refresh periodically; release, STOP, mode change, an applicable lost session, or the **750 ms** command timeout stops motion. These timing settings are firmware constants, not measured network latency.

Fresh finite FRONT sonar **≤20 cm** blocks Forward, **≥25 cm** clears the ultrasonic block, and **20–25 cm** retains the prior latch. `ClearNoEcho` does not create a sonar-only block. `SensorFault` or `Stale` does not create a sonar-only Manual block. Front IR independently guards Forward, and known side/turn obstacles and higher-priority safety gates still apply. Backward is operator-supervised; there is no rear sensor.

## AUTO control

Normal reactive navigation uses current front and IR evidence. A front obstacle starts a bounded reverse, trusted left/front/right scan, usable-side choice, approximately **35°** gyro-assisted turn, then a fresh decision. The MPU6050 supplies relative turn evidence, not an absolute heading or odometry.

A trusted complete scan with finite **left <30 cm, front <30 cm, right <30 cm** enters boxed recovery immediately. Any trusted `ClearNoEcho` prevents fully boxed classification. Recovery chooses and locks LEFT or RIGHT, turns approximately **25°** at a time, and checks front after every stopped increment. Front **≥30 cm** or `ClearNoEcho` hands control immediately to normal AUTO. If still blocked, only the locked side is inspected before another increment. A finite selected-side **≤7 cm** vetoes a pivot. Recovery is limited to **seven turns** and a failed mission has about **2,500 ms** cooldown.

IR in recovery is an immediate close-obstacle guard, not a direction selector. An IR trigger stops motion; reverse clearance uses at most **five 200 ms pulses**, with a stop/IR check after each. Clearing IR retains the chosen side and leads to a fresh front check. Reverse is timed and has no rear-clearance verification.

`SensorFault` or `Stale` in AUTO/recovery stops motors, cancels the turn, recovery commitment, and IR backoff, discards stale movement, and enters `SONAR_REACQUIRE`. The robot remains stopped with front-only sampling, no spin, reverse, or full repeated scan. Two consecutive fresh trusted FRONT results, finite or `ClearNoEcho`, trigger a fresh normal AUTO decision automatically. The approximately **1,000 ms** fast observation window does not authorize blind movement. A continuing fault keeps motors off while STOP, web, and hazard service continue.

See [autonomous navigation and control](AUTONOMOUS_NAVIGATION_AND_CONTROL.md) for the maneuver sequence and limits.

## Dashboard, communications, and evidence

`WebDashboard` serves local SoftAP and provisioned STA/Home Wi-Fi access. The browser uses `/ping` for heartbeat and `/data` for telemetry. Ultrasonic display labels are VALID with centimetres, OPEN, FAULT, and STALE. `DashboardPublisher`, OLED, and nRF24 service do not replace embedded motor authority. nRF24 remains a secondary experimental path.

The V3.2 build used **58,740 / 327,680 bytes RAM** and **1,038,217 / 6,553,600 bytes flash**. Those figures do not measure runtime timing or stack margin. The [testing record](TESTING_AND_VALIDATION.md) separates software verification from owner-reported supervised physical validation.

The existing [software architecture image](../figures/architecture/PIKU_2.1_Rev_A_Software_Architecture.png) predates V3.2. It is a **historical/outdated figure** for detailed recovery and sonar reacquisition; this text and the frozen source govern current behavior.