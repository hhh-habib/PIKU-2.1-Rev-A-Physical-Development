# Safety and Responsible Use

## Prototype status

PIKU 2.1 Rev A is a supervised research prototype. It is not production equipment, a certified mobile platform, or a life-safety instrument.

## Sensor-use boundaries

- Do not use the MQ-2 module as a certified gas detector or convert its raw ADC output to ppm without a valid calibration method and reference conditions.
- Do not use the optical flame module as a certified fire detector. Lighting, reflections, object properties, geometry, and comparator adjustment can affect it.
- Do not base safety-critical decisions on prototype measurements or dashboard state.
- Do not treat the HC-SR04 no-echo state as a guaranteed clear distance.

## Operating-mode boundaries

**AUTO and recovery:** Ultrasonic `SensorFault` or `Stale` stops autonomous motion and enters stopped front-only `SONAR_REACQUIRE`. Two consecutive fresh trusted front results allow a fresh automatic AUTO decision. An IR trigger during recovery stops motion and permits only bounded timed reverse pulses; no rear sensor checks the reverse path.

**MANUAL:** Movement is operator-supervised. Unavailable sonar alone does not revoke Manual authority or certify a route. Fresh finite front sonar blocks Forward at 20 cm or less and clears the ultrasonic block at 25 cm or more; front IR independently guards Forward. Left, Right, and Backward remain supervised, and Manual Reverse has no rear verification. STOP, applicable dead-man/session rules, critical temperature, and known obstacles still constrain movement.

An intentional Manual flame/gas override acknowledges the hazard and bypasses only its local movement lock. Detection stays visible; override does not declare the environment safe or bypass other guards. A trusted `ClearNoEcho` is operationally OPEN but never proof of unlimited empty space.

## Electrical checks

- Verify battery, charging/protection-board, converter, controller, driver, and peripheral polarity before power-up.
- Verify both converter outputs before connecting loads: Buck #1 at 6.2 V for the L298N path only and Buck #2 at 5.2 V for ESP32-S3 VIN and documented 5 V-class peripherals.
- Confirm ENA/ENB jumper removal, the shared GPIO18 PWM connection, and the installed 5V-EN jumper.
- Confirm all subsystem grounds share a common reference.
- Confirm both 47 kΩ/100 kΩ dividers are present on HC-SR04 ECHO and MQ-2 AO.
- Keep the 5.2 V peripheral rail disconnected from the L298N external logic terminal in this Rev A implementation.
- Do not use the simplified circuit figure as an industrial production or construction-ready wiring specification.

## Battery and charging safety

- Use matched, suitable 18650 cells and a compatible 3S charging/protection board and charger.
- Inspect cells and wiring for damage, heat, swelling, shorts, or reversed polarity.
- Do not charge unattended or near flammable material.
- Keep an accessible master power cutoff.
- Stop testing when low-power instability appears; the project did not establish a formal discharge/endurance boundary.

## Motion and test-area safety

- Secure the chassis or raise the wheels for initial checks, uploads, and motor-direction tests.
- Keep hands, loose clothing, cables, and tools away from wheels and servo motion.
- Use a clear supervised area with a reachable power switch.
- Do not rely on reflective IR sensing for every target, especially dark or black materials.

## Flame and gas experiments

Use only controlled stimuli, ventilation, a nonflammable area, and appropriate extinguishing precautions. Keep flame and released gas away from batteries, plastics, wiring, the MQ-2 heater, and ignition sources. Never perform unattended hazard tests.

## Network use

The local HTTP dashboard is unauthenticated. Operate only on trusted, supervised networks; do not expose it directly to untrusted networks or the public Internet. Keep Wi-Fi credentials and private configuration out of documentation and screenshots.
