# Autonomous Navigation and Control

## What AUTO does

V3.2 performs **reactive** navigation: it acts on current front IR and ultrasonic evidence, scans around a local obstacle, and chooses a usable direction. It does not perform SLAM, mapping, localization, global route planning, odometry, or certified collision avoidance. Its current behavior is defined by frozen firmware source `41281d8325d88c70e074e008a2550a1164102132`.

The HC-SR04 on the servo samples FRONT and scans LEFT/FRONT/RIGHT. Two low front IR modules supply immediate local obstacle evidence. The MPU6050 supports short-term relative turns. These sensors cover different zones; an open sonar result does not cancel an active IR guard.

## Sonar evidence used by navigation

| State | Interpretation |
| --- | --- |
| `DistanceValid` | Trusted finite distance |
| `ClearNoEcho` | Trusted no useful return; operationally OPEN |
| `SensorFault` | Untrusted sensor fault |
| `Stale` | Old/untrusted result |

`ClearNoEcho` is useful for choosing a path but is neither a measured long distance nor proof of unbounded free space. Fault and Stale are not usable path evidence.

## Normal obstacle avoidance

A finite FRONT reading at or below **20 cm**, or current IR obstacle evidence, interrupts ordinary AUTO motion. The normal maneuver is:

```text
NORMAL → obstacle → STOP → bounded short reverse
       → trusted LEFT/FRONT/RIGHT scan → usable/open side
       → approximately 35° gyro-assisted turn → STOP → fresh AUTO decision
```

The scanner uses its physical left/front/right orientations, and side-scan evidence may override an initial IR-based preference if that side is unsafe. A trusted `ClearNoEcho` can be selected as OPEN. If neither path is usable, the robot stays stopped and follows bounded retry/reassessment. Ordinary turns use an approximately **35°** target; the recovery increments below use a different target.

The maneuver is phase and timestamp driven so STOP, mode changes, hazards, and web servicing can interrupt it. The MPU6050 provides short-term relative rotation, with bounded fallback/timeout behavior. No physical turn-angle distribution was measured for V3.2. Earlier approximately 30–35° observations belong to the September firmware history, not this release's measured accuracy.

## Immediate boxed-in recognition

A **trusted complete** directional scan enters boxed recovery immediately only if:

| LEFT | FRONT | RIGHT |
| --- | --- | --- |
| finite **<30 cm** | finite **<30 cm** | finite **<30 cm** |

All three conditions must hold. If any trusted direction is `ClearNoEcho`, the robot is not classified as fully boxed-in. Fault or stale data is not substituted for a finite boxed result. Less obvious stuck/oscillation evidence may also lead to recovery through the existing history policy.

## Locked-side Recovery V3.2

Recovery exists to find a usable heading, not to run a second forward-navigation routine. It uses the completed scan when trustworthy, chooses LEFT or RIGHT, and **locks that choice for the mission**.

```text
BOXED → choose and lock side → ~25° increment → STOP → FRONT check
                                                ├─ ≥30 cm or OPEN → NORMAL AUTO
                                                └─ blocked → locked-side check → next ~25° if safe
```

A fresh finite FRONT distance **≥30 cm** or `ClearNoEcho` ends recovery immediately and normal AUTO makes the next movement decision. A still-blocked front causes an inspection of **only the locked side**. The robot does not alternate LEFT and RIGHT after every turn, repeat a full scan after every increment, or perform a recovery-only forward trial.

A finite selected-side result **≤7 cm** is a hard pivot veto. At most **seven** same-side increments are allowed. If a mission cannot obtain a usable heading, it stops and waits about **2,500 ms** before a new scan/mission. A new mission may choose a new side; the current mission never swaps its lock. The 30 cm, 7 cm, seven-turn, and cooldown values are prototype control constants.

## IR interruption during recovery

Either IR input acts as an immediate local close-obstacle guard. It does **not** select the escape direction. If IR triggers during a recovery turn, the current motion stops and the active gyro target is discarded while the chosen side stays locked.

```text
IR trigger → STOP → 200 ms backward pulse → STOP / IR check
                                     ├─ IR active → next bounded 200 ms pulse
                                     └─ IR clear → front check → same-side recovery if needed
```

The limit is **five reverse pulses per mission**. STOP, mode change, hazard, or sonar fault can preempt the backoff. Reverse is time-based: there is no rear obstacle sensor or encoder-confirmed reverse distance. IR reports local obstacle evidence, not full swept-volume clearance.

## Sonar fault and automatic reacquisition

In AUTO or recovery, `SensorFault` or `Stale` causes an autonomous stop. The firmware cancels the current gyro turn, locked recovery commitment, IR backoff, and pending stale movement, then enters `SONAR_REACQUIRE`. `ClearNoEcho` does not enter this fault path.

```text
FAULT / STALE → motors OFF → cancel maneuver → SONAR_REACQUIRE
             → front-only samples while stopped
             → two consecutive fresh trusted FRONT results
             → fresh normal AUTO decision → automatic resume
```

A trusted result can be finite `DistanceValid` or `ClearNoEcho`. During reacquisition there is **no spin, reverse, or repeated full scan**. STOP, web control, and hazard service remain active. The approximately **1,000 ms** fast observation window affects diagnostic status, not permission to move. Persistent faults leave the robot stopped with lightweight front retries. Recovery of sensing requires neither a reboot nor a second AUTO click.

## Hazard and Manual boundaries

Flame/gas hazards interrupt AUTO motion. Recoverable hazards require about **two seconds continuously clear**, then a fresh decision; recurring hazards reset that interval. Critical temperature retains separate stop authority. Exact detection-to-stop or resume latency was not instrumented.

Manual remains operator-supervised. Fresh finite FRONT sonar **≤20 cm** blocks Forward, **≥25 cm** clears its ultrasonic block, and the interval between retains the previous state. `ClearNoEcho`, `SensorFault`, and `Stale` do not impose a sonar-only Manual movement block. Front IR independently guards Forward. Backward has no rear-clearance verification. Manual flame/gas override bypasses only that local hazard movement lock, subject to STOP, dead-man/session, temperature, known obstacles, and other higher-priority conditions.

## Evidence boundary

The project owner reported a supervised functional physical PASS for V3.2 normal avoidance, boxed recovery, IR backoff, fault reacquisition, and return to AUTO. The normal **35°** and recovery **25°** targets, thresholds, and pulse/cooldown values are verified firmware constants, not calibrated physical distributions. See [testing and validation](TESTING_AND_VALIDATION.md).