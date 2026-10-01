# Stage 4 CPS Integration Context

## Current status and source of truth

The standalone PIKU 2.1 Rev A **V3.2** release is frozen at executable source `41281d8325d88c70e074e008a2550a1164102132` and tag `revA-standalone-v3.2-physical-validated-20261001`. The project owner reported supervised functional physical validation on 2026-10-01. This is the **behavior source of truth for the next Stage 4 migration**.

An earlier Stage 4 multi-node integration exists as a separate research layer. Its earlier integration history and qualitative observations are preserved, but they do **not** establish that Stage 4 already contains V3.2. Migrating V3.2 behavior into that integration is the **next software-development stage**. This Physical Development documentation does not perform or validate that migration.

## What Stage 4 must inherit from standalone V3.2

| Behavior to migrate | Frozen standalone rule |
| --- | --- |
| Manual authority | Operator-supervised movement; sonar Fault/Stale alone does not disable Manual, while IR, STOP, session/dead-man, known obstacle, and higher-priority guards remain |
| Manual Forward sonar | Finite **≤20 cm** block, **≥25 cm** clear, and hysteresis between |
| Manual hazard override | Bypasses only local flame/gas movement lock; detection stays visible |
| Normal AUTO | Reactive obstacle handling, directional scan, usable side, approximately **35°** turn |
| Boxed recovery | Trusted finite LEFT/FRONT/RIGHT each **<30 cm**; choose and lock one side; approximately **25°** increments; front **≥30 cm** or `ClearNoEcho` returns immediately to normal AUTO |
| Recovery bounds | Selected-side finite **≤7 cm** veto; at most **seven** turns; about **2,500 ms** failed-mission cooldown |
| IR recovery backoff | Any IR trigger stops motion; at most **five 200 ms** reverse pulses with IR checks; chosen side remains locked |
| Sonar semantics | `DistanceValid` finite, `ClearNoEcho` operationally OPEN, `SensorFault` and `Stale` untrusted |
| Autonomous fault handling | Fault/Stale cancels movement and recovery, enters stopped front-only `SONAR_REACQUIRE`, and resumes normal AUTO automatically after two fresh trusted front results |
| Dashboard meaning | Ultrasonic VALID / OPEN / FAULT / STALE labels and current operational control layout where applicable |

The constants are prototype settings. The standalone physical PASS does not prove Stage 4 integration behavior or end-to-end CPS latency.

## What Stage 4 architecture must preserve

The integration has its own communication and coordination contract. A behavior migration must retain and regression-check:

- `CoordinatorRegistrar` and Node V1 discovery/registration;
- Stage 4 robot identity and the Node V1 control path;
- the nRF24 protocol and radio/control lease;
- CPS endpoints and the existing telemetry contract;
- last-known-good (LKG) and static Wi-Fi behavior;
- each robot's local motor and safety authority under the coordinator.

CPS Node V1 is a fixed coordinator/sensing node; PIKU V2.0.1 and Rev A are mobile participants. Shared local Wi-Fi/HTTP provides human supervision. SoftAP remains a local access/recovery route and nRF24 a bounded secondary path. Coordinator functions do not replace local motion safety.

## Evidence and boundary

The earlier Stage 4 research layer was qualitatively exercised with the three participants. Those historical observations do not add measured latency, accuracy, RF reliability, or V3.2 migration verification. The standalone V3.2 behavior is documented in [software architecture](SOFTWARE_ARCHITECTURE.md), [autonomous navigation](AUTONOMOUS_NAVIGATION_AND_CONTROL.md), and [testing](TESTING_AND_VALIDATION.md).

Related research repositories include `PIKU-2.1-Rev-A-Advanced-Firmware`, `PIKU-2.1-Rev-A-Stage-4-CPS-Integration`, `PIKU-V2.0.1-Stage-3-CPS-Integration`, and `CPS-Node-V1-Stage-4-Coordinator-Integration`. No Stage 4 source, multi-node performance result, distributed-intelligence claim, or migrated V3.2 implementation is asserted here.