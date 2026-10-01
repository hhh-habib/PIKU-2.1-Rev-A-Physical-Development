# Limitations and Evidence Boundaries

## Mobility and obstacle coverage

- The L298N loses voltage, and its two enable inputs share PWM. Rev A has no independent left/right duty control, wheel encoders, odometry, absolute heading, closed-loop wheel-speed measurement, localization, mapping, or global path planning.
- The MPU6050 supports short-term relative turning; surface, traction, load, battery state, and motor variation still affect the physical turn. V3.2 turn-angle error and repeatability distributions were not statistically characterized.
- There is **no rear obstacle sensor**. Normal avoidance and recovery reverse actions are time-based, and no encoder confirms reverse distance or rear clearance.
- Front IR supplies local immediate close-obstacle evidence. It does not cover the robot's full swept volume, and response varies with material, color, angle, geometry, adjustment, and lighting. Tested black targets were unreliable in earlier observations.
- Servo scan commands do not establish calibrated field-of-view angles. The HC-SR04 does not prove collision-free space around the whole chassis.

## Sonar and environmental sensing

- `DistanceValid` is a trusted finite range. `ClearNoEcho` is operationally treated as OPEN, but is **not** a measured distant range or proof of infinite empty space. An HC-SR04 disconnected LOW echo line cannot be perfectly distinguished from a genuine no-return.
- `SensorFault` and `Stale` are untrusted. AUTO/recovery stop and reacquire front evidence; Manual may remain operator-supervised when sonar is unavailable. That authority does not certify movement as safe.
- MQ-2 gives a relative uncalibrated output, not industrial calibrated gas concentration, gas identity, or certified detection.
- The optical flame module is susceptible to scene/lighting effects. Its shroud improved an earlier tested setup but does not establish false-alarm immunity or certified fire detection.
- DHT22 was not independently calibrated for metrology.

## Communications and physical build

- The local HTTP dashboard is unauthenticated and should be used on a trusted, supervised network.
- Earlier SoftAP/STA range and responsiveness observations depend on the environment. No formal response-latency distribution, packet-loss, jitter, throughput, interference, RF-coverage, or nRF24 reliability statistic was benchmarked for V3.2.
- Prototype wiring and mechanics are exposed and not production hardened. Battery energy endurance was not characterized with voltage/current logging.
- The final tested hardware had no added motor suppression/bulk-capacitor network. The circuit figure is a simplified system overview, not a certified construction schematic.

## What the validation supports

The frozen source passed software build and host checks. The project owner **reported** a supervised functional physical PASS for the final V3.2 robot. This confirms tested functions qualitatively; it does not supply exact latency, turn-angle error, reverse displacement, RF reliability, obstacle-avoidance success percentages, or formal safety metrics. Earlier September room-run observations and retrospective estimates remain historical evidence, not V3.2 instrumented measurements.

PIKU 2.1 Rev A is a **research prototype**, not certified industrial safety equipment or a life-safety detector. A planned controlled repeatability record had no completed trial rows; no percentage success or confidence interval is derived from it. See [testing and validation](TESTING_AND_VALIDATION.md).