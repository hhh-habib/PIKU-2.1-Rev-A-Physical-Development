# Engineering Contribution

## Contribution boundary

PIKU 2.1 Rev A does not claim invention of the ESP32-S3, L298N, HC-SR04, MPU6050, MQ-2, DHT22, flame sensor, SH1106, nRF24, LM2596, or other commercial modules.

The engineering contribution lies in their evidence-bounded integration as a reusable mobile CPS research platform:

1. **Hardware/software co-design** that aligns sensing zones, actuation, interfaces, firmware ownership, and human supervision.
2. **Power-domain organization** with separate 6.2 V motor-driver and 5.2 V logic/peripheral rails plus the controller's 3.3 V sensor/display rail.
3. **Physical subsystem integration** on a compact 4WD prototype with common-ground and signal-conditioning requirements documented for reproducibility.
4. **Priority-aware embedded control** that preserves STOP and hazard authority while cooperatively servicing motion, sensing, networking, display, and radio work.
5. **Multi-sensor evidence handling** that keeps low-zone reflective IR and higher scanning ultrasonic evidence distinct and freshness-aware.
6. **Reactive navigation** that separates approximately 35° normal avoidance from locked-side approximately 25° boxed recovery, with bounded IR close-obstacle backoff and a direct return to normal AUTO.
7. **Human-supervised local networking** through an ESP32-S3-served SoftAP/STA dashboard without transferring embedded control to a cloud service.
8. **Iterative physical validation** with direct observations, retrospective estimates, configuration values, and unmeasured quantities explicitly separated.
9. **Explicit sensor-state policy** distinguishing finite distance, operationally OPEN no-echo, fault, and stale data; autonomous fault reacquisition resumes from fresh front evidence without reusing interrupted motion.
10. **Operator-supervised Manual policy** with 20/25 cm Forward hysteresis, independent IR guard, and narrowly scoped flame/gas override.
11. **Research-platform continuity** from earlier PIKU stages to an existing Stage 4 integration architecture whose V3.2 migration remains next.

## Novelty and performance restraint

The repository makes no claim of component-level invention, formal optimality, certified safety, calibrated sensing, hard-real-time behavior, or controlled performance superiority over earlier PIKU stages. Improvements are architectural and functional within the documented prototype and test evidence.
