# Testing and Validation

## Evidence policy

PIKU 2.1 Rev A is a physically validated functional research prototype. This record is not a certification report or a statistical reliability study. Results retain one of four explicit classes:

- **DIRECT OBSERVATION:** reported from physical operation of the robot.
- **RETROSPECTIVE OPERATOR ESTIMATE:** reported after operation without a contemporaneous trial-by-trial log.
- **CONFIGURATION VALUE:** verified in the frozen implementation; not itself a measured physical result.
- **UNMEASURED QUANTITY:** no suitable instrumented record exists.

The validated standalone firmware identity is tag `v2.1-revA-final`, commit `8f6f2dc9a9aa507493003fda701efd953d3b13cd`.

## A. 10 September baseline validation

| Item | Evidence class | Supported statement |
| --- | --- | --- |
| Final integrated operation | **DIRECT OBSERVATION** | Final unified AUTO-recovery firmware was physically exercised for approximately 30 minutes |
| Useful battery period | **DIRECT OBSERVATION** | Control, telemetry, sensing, and AUTO remained functional; low power later caused robot/network disconnect |
| SoftAP and STA | **DIRECT OBSERVATION** | Both local network paths were physically demonstrated across the final test history |
| Practical STA use | **DIRECT OBSERVATION / APPROXIMATE** | Stable practical control was observed within approximately 30 ft / 9 m in the tested environment |
| Reactive recovery | **DIRECT OBSERVATION** | STOP → short reverse → fresh L/F/R scan → safe-side selection → SPIN → fresh re-evaluation was exercised |
| Relative turn target | **CONFIGURATION VALUE** | 35° |
| Relative turn outcome | **DIRECT OBSERVATION / APPROXIMATE** | Repeated avoidance spins were approximately 30–35° |
| IR behavior | **DIRECT OBSERVATION / APPROXIMATE** | Representative obstacles were detected around approximately 7 cm in the tested setup; tested black objects were unreliable |
| Environmental paths | **DIRECT OBSERVATION** | Flame, MQ-2, temperature, and approximately two-second continuously-clear recovery behavior operated in the tested configuration |
| Flame shroud session | **DIRECT OBSERVATION** | No false hazard alarm was observed in the final approximately 30-minute shrouded session |

Battery voltage/current, state of charge, turn-angle distribution, network latency, RF distribution, and calibrated sensor accuracy were not instrumented. The approximately 30-minute observation is not a formal battery-endurance claim.

## B. 14 September integrated STA room run

| Item | Evidence class | Supported statement |
| --- | --- | --- |
| Environment | **DIRECT OBSERVATION / APPROXIMATE** | Indoor room of approximately 200 ft² |
| Network and mode | **DIRECT OBSERVATION** | STA/Home Wi-Fi and AUTO |
| Command setting | **CONFIGURATION VALUE** | 80% commanded speed; not measured wheel velocity |
| Navigation | **DIRECT OBSERVATION** | Repeated obstacle avoidance and continued AUTO operation occurred during the run |
| Collision observation | **DIRECT OBSERVATION** | No physical collision was observed during that reported room run |
| Dashboard | **DIRECT OBSERVATION** | The local web dashboard remained available during STA/AUTO operation |
| Integrated hazard sequence | **DIRECT OBSERVATION** | Flame stimulus → motion interruption → persistent dashboard alarm while active → hazard clear → configured recovery → AUTO continuation |

This was an integrated physical demonstration, not an instrumented navigation-accuracy, collision-rate, RF, or safety-certification experiment. It does not establish guaranteed collision-free navigation, maximum navigable area, or a 100% success rate.

## C. Retrospective operational observations

These observations were reported after the principal run and were not logged as predefined controlled trial rows.

| Observation | Evidence class | Supported value and boundary |
| --- | --- | --- |
| Principal room-run encounters | **RETROSPECTIVE OPERATOR ESTIMATE** | Approximately 15–20 obstacle encounters/avoidance events; no observed physical collision in that reported run |
| Repeated operating sessions | **RETROSPECTIVE OPERATOR ESTIMATE** | Approximately 20-, 25-, and 30-minute sessions; not a battery-endurance characterization |
| Hazard-path exercises | **RETROSPECTIVE OPERATOR ESTIMATE** | More than 10 times across development/validation with reported detect → stop → alarm → clear → recovery → AUTO continuation sequence; not 10/10 |
| Command settings | **RETROSPECTIVE OPERATOR ESTIMATE** | Successful recovery behavior observed at 80–100% commanded settings; not measured wheel speed |
| MQ-2 startup behavior | **RETROSPECTIVE OPERATOR ESTIMATE** | Raw uncalibrated ADC above approximately 1600 near startup and below approximately 1000 after about one minute in the observed ambient condition |
| HC-SR04 no echo | **RETROSPECTIVE OPERATOR ESTIMATE** | `-1 / no echo` in distant-clear scenes, including scenes estimated beyond roughly 350 cm; not a calibrated distance measurement |

A planned controlled record contained 15 obstacle, 10 flame, and 10 relative-turn trial templates, but **zero rows were executed/logged as that predefined dataset**. No `15/15`, `10/10`, `30/35`, percentage success, or combined statistic is claimed.

## Configuration values versus observations

| Topic | Configuration value | Physical evidence boundary |
| --- | --- | --- |
| AUTO obstacle threshold | 20 cm | Exact 20 cm performance was not instrumented |
| General caution / Manual stop | 25 cm | Software threshold, not sensor-accuracy result |
| Manual clear hysteresis | 30 cm | Software threshold |
| Near-obstacle threshold | 7 cm | Separate from the approximate IR target observation |
| Servo scan | 170° / 90° / 10° | Commands, not calibrated field-of-view angles |
| Relative turn | 35° target | Approximately 30–35° observed without calibrated repeatability distribution |
| Manual refresh/deadman | Approximately 250 ms / 750 ms | Does not measure network or release-to-stop latency |
| Hazard clear | Approximately 2 s continuously clear | Physical sequence observed; exact timing not instrumented |

## Sensor-specific evidence

### MQ-2

The analog path responded qualitatively and crossed configured relative thresholds during tests. Raw values are uncalibrated. No ppm concentration, gas identification, selectivity, or formal warm-up specification is supported.

### Flame sensor

The final hardware uses the 3.3 V digital output on GPIO6, active HIGH, with a black optical shroud. Earlier unshielded operation showed optical false triggering from sunlight and some colored objects. The shroud improved the tested configuration, but no future false-alarm immunity, calibrated range, or certified fire-detection claim is supported.

### Reflective IR

Detection depends on reflectivity, material, angle, geometry, distance, lighting, and sensor adjustment. Representative obstacles were observed around approximately 7 cm; tested black targets were not reliably detected.

### HC-SR04

`-1 / no echo` is maintained as a distinct no-valid-echo state. It must not be converted into a fabricated long distance or claimed as a calibrated measurement beyond 350 cm.

## Firmware build verification

| Result | Frozen record |
| --- | ---: |
| Clean build | PASS, zero unexpected compiler warnings reported |
| RAM | 53,524 / 327,680 bytes (16.3%) |
| Flash | 1,009,317 / 6,553,600 bytes (15.4%) |

Build size does not prove runtime timing, heap/stack margin, or reliability.

## Explicitly unmeasured or unvalidated

- Collision probability and obstacle-avoidance success rate
- Formal battery endurance, discharge curve, capacity, or efficiency
- Wheel speed derived from commanded PWM percentage
- Calibrated relative-turn accuracy or repeatability distribution
- End-to-end command/STOP latency, jitter, packet loss, or RF coverage distribution
- Calibrated gas concentration, selectivity, or flame-detection accuracy/range
- Calibrated ultrasonic performance beyond the configured maximum
- Mapping, localization, odometry, SLAM, or trajectory accuracy

## Conclusion

The records support coordinated sensing, local supervision, reactive recovery, environmental interruption, and AUTO continuation in the tested prototype. They support a functional research-prototype designation—not industrial readiness, formal reliability, safety certification, or quantified navigation accuracy.
