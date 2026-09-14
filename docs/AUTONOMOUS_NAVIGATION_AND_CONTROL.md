# Autonomous Navigation and Control

## Classification

PIKU 2.1 Rev A implements **reactive autonomous navigation and obstacle-recovery behavior**. It does not implement SLAM, mapping, localization, global path planning, absolute heading, trajectory tracking, wheel odometry, or closed-loop wheel-speed control.

## Evidence sources

- Left reflective IR input: GPIO7, active LOW
- Right reflective IR input: GPIO8, active LOW
- Front/scanning HC-SR04: GPIO9 TRIG and divided GPIO10 ECHO
- Servo scan commands: left 170°, front 90°, right 10°
- MPU6050: short-term gyro-Z integration for relative turning

The low reflective sensors and higher ultrasonic scan cover different physical zones. Their evidence is complementary.

## Validated ordinary-obstacle sequence

```mermaid
flowchart LR
    O[Obstacle evidence] --> S[STOP]
    S --> RP[50 ms reverse preparation]
    RP --> R[220 ms controlled reverse]
    R --> SE[150 ms settle]
    SE --> SC[Fresh LEFT / FRONT / RIGHT scan]
    SC --> CH[Compare trustworthy safe directions]
    CH --> T[Gyro-assisted relative SPIN]
    T --> ST[STOP / settle]
    ST --> F[Fresh IR and front-ultrasonic evidence]
    F --> C{Clear and trustworthy?}
    C -->|yes| A[Continue AUTO]
    C -->|no| B[Remain stopped and re-evaluate/retry]
```

The pipeline is timestamp/state driven so it does not monopolize the service loop. Ordinary blocked situations can enter a stopped retry state and periodically rescan rather than permanently abandoning AUTO.

## Direction policy

- Left-IR evidence gives an initial right-escape preference.
- Right-IR evidence gives an initial left-escape preference.
- Both-IR or ultrasonic evidence triggers the shared reverse/scan/select/turn workflow.
- Fresh side-scan evidence can override an initial preference when the preferred side is unsafe.
- Clear/no-echo remains distinct from sensor fault or stale evidence.
- Post-turn forward motion requires current IR clearance and a fresh trustworthy front sample.

## Relative turn control

The configured relative target is **35°**, with a firmware tolerance of ±1° around the integrated target. At turn start, the firmware resets the relative-angle accumulator and uses a fresh stopped gyro-Z sample for short-term bias. Fresh angular-rate samples are integrated with a deadband. Timed fallback and a hard timeout remain available if IMU evidence becomes unusable.

Physical observations placed repeated avoidance spins at approximately **30–35°**. This was not a calibrated angular-accuracy experiment, so the ±1° firmware tolerance must not be presented as ±1° physical accuracy.

## Hazard interruption and recovery

Configured environmental hazards override ordinary AUTO motion:

`hazard detected → STOP → maintain alarm and monitoring → approximately 2 s continuously clear → fresh scan → continue AUTO if safe`

If the hazard reappears during the clear interval, the timer resets and the robot remains stopped. In the 14 September integrated room run, a flame stimulus interrupted AUTO, the dashboard maintained the alarm while the condition remained active, and AUTO continued after clearance. Exact detection, stop, dashboard-update, and clear-to-resume latencies were not measured.

## Manual control boundaries

Manual commands are supervised through the local dashboard and remain bounded by command freshness. Browser movement commands refresh approximately every 250 ms; a 750 ms deadman stops active movement when valid refreshes disappear. Forward motion remains subject to front safety evidence. These are configuration values, not measured response-time distributions.

## Key configuration values

| Configuration | Value | Interpretation |
| --- | ---: | --- |
| AUTO front obstacle | 20 cm | Software threshold, not calibrated sensor accuracy |
| General obstacle/caution | 25 cm | Software threshold |
| Manual forward STOP | 25 cm | Software threshold |
| Manual forward clear hysteresis | 30 cm | Software threshold |
| Near-obstacle threshold | 7 cm | Software threshold; distinct from observed IR behavior |
| HC-SR04 configured maximum | 350 cm | Request/range configuration, not a calibrated >350 cm result |
| Relative turn target | 35° | Configuration value |
| Observed turns | Approximately 30–35° | Approximate physical observation |

## Physical limitations

Motion is open loop at the wheels: no encoders, differential duty feedback, or odometry are present. Turn outcome depends on floor, traction, battery/load conditions, motor variation, and IMU behavior. Reflective IR performance varies with target material, color, geometry, and lighting; tested black targets were unreliable. Supervision and an accessible power cutoff remain necessary.
