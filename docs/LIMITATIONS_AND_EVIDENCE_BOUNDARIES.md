# Limitations and Evidence Boundaries

## Mobility and control

- The L298N introduces voltage loss between the 6.2 V driver supply and the motors.
- ENA and ENB share one PWM signal; independent left/right speed duty is unavailable.
- There are no wheel encoders, odometry, absolute heading, or closed-loop wheel-speed measurements.
- Mobility is open loop and depends on surface, traction, motor variation, load, and battery state.
- The MPU6050 supports short-term relative turning only.
- There is no localization, mapping, SLAM, trajectory tracking, or global path planning.

## Sensing

- Reflective IR response is target-, angle-, distance-, geometry-, adjustment-, and lighting-sensitive; tested black targets were unreliable.
- MQ-2 output is raw/relative and uncalibrated; it is not ppm, gas identification, or certified detection.
- The low-cost flame sensor is optically sensitive. A black shroud improved the tested configuration but does not eliminate future false alarms.
- DHT22 performance was not independently calibrated for metrology.
- HC-SR04 `-1 / no echo` means no valid echo, not a fabricated distance or calibrated >350 cm measurement.
- Servo commands are not a calibrated scan field-of-view measurement.

## Communication and software

- SoftAP/STA distance and responsiveness observations are environment-specific.
- No formal latency, packet-loss, jitter, throughput, RSSI, interference, or RF-coverage distribution was measured.
- The local HTTP interface is unauthenticated and relies on a trusted supervised network.
- Cooperative priority handling is not a hard-real-time guarantee or functional-safety certification.
- nRF24 is a secondary experimental path; no long-range or multi-agent performance claim is made for standalone Rev A.

## Physical and electrical platform

- Prototype wiring and mechanics are exposed and are not production-hardened.
- Battery energy endurance was not formally characterized with voltage/current logging.
- The final tested prototype had no added motor suppression/bulk capacitor network; that fact is not a general recommendation for future designs.
- The circuit figure is a simplified interconnection/power overview, not a certified or construction-ready schematic.

## Evidence boundaries

- The 10 September baseline and 14 September room run are functional prototype observations.
- The estimated 15–20 obstacle events, repeated 20/25/30-minute sessions, more than 10 hazard exercises, and 80–100% command-setting observations are retrospective, not a predefined trial dataset.
- No exact success percentage, confidence interval, formal collision-free reliability, battery endurance, measured wheel speed, calibrated turn accuracy, calibrated gas concentration, or certified detection performance is supported.
- A planned 35-trial repeatability protocol had no completed controlled trial rows; it must not be described as executed.

These boundaries are part of the result, not omissions to be silently removed in future summaries.
