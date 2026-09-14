# Stage-4 CPS Integration Context

## Separation from the standalone baseline

PIKU 2.1 Rev A was first validated as a standalone ESP32-S3 mobile robot. It later participated in a separate Stage-4 experimental CPS layer with PIKU V2.0.1 and CPS Node V1. Stage-4 communication and coordination behavior is not part of the standalone Rev A paper baseline and is not copied into this repository as source code.

## Verified conceptual structure

```mermaid
flowchart TB
    H[Human supervisor / unified interface]
    H --> C[Communication layer]
    C --> N[CPS Node V1<br/>fixed node / coordinator]
    C --> V[PIKU V2.0.1<br/>mobile node]
    C --> A[PIKU 2.1 Rev A<br/>mobile node]
    N <--> E[Physical environment]
    V <--> E
    A <--> E
```

The verified later architecture used shared local Wi-Fi/HTTP as the primary communication context, with Node V1 providing coordinator/interface functions and the mobile robots retaining direct use. Each robot kept local motor safety and autonomous navigation; the coordinator did not replace embedded motion authority. SoftAP remained a local recovery/control route, and nRF24 remained a bounded secondary experimental path rather than an automatically selected primary controller.

## Research interpretation

Stage 4 demonstrates the progression from an independently operable mobile node toward a heterogeneous CPS research platform:

- **CPS Node V1:** fixed sensing/coordinator node.
- **PIKU V2.0.1:** earlier mobile node.
- **PIKU 2.1 Rev A:** later ESP32-S3 mobile node.
- **Human supervisor:** shared visibility and access through the communication layer.

The related records report qualitative functional prototype validation for the integrated platform. They do not add instrumented latency, accuracy, RF, or reliability measurements to the standalone Rev A baseline.

## Related repositories

Public physical-development records:

- [PIKU V2.0 Physical Development](https://github.com/hhh-habib/PIKU-V2.0-Physical-Development)
- [PIKU V2.0.1 Physical Development](https://github.com/hhh-habib/PIKU-V2.0.1-Physical-Development)
- [CPS Node V1 Physical Development](https://github.com/hhh-habib/CPS-Node-V1-Physical-Development)

The following exact repository identities were verified in the local research workspace but are private and therefore intentionally unlinked:

- `PIKU-2.1-Rev-A-Advanced-Firmware`
- `PIKU-2.1-Rev-A-Stage-4-CPS-Integration`
- `PIKU-V2.0.1-Stage-3-CPS-Integration`
- `CPS-Node-V1-Stage-4-Coordinator-Integration`

Firmware and later CPS-integration development are maintained in separate private research repositories.

## Non-claims

This context does not claim that standalone Rev A implemented centralized multi-node coordination, distributed intelligence, city-scale deployment, ROS 2, localization, mapping, or Edge AI. Those capabilities either belong to a distinct later integration record or remain future research.
