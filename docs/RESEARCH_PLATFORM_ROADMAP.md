# Research Platform Roadmap

## Implemented and validated progression

```mermaid
flowchart TB
    subgraph IV[IMPLEMENTED / VALIDATED]
      V1[PIKU V1<br/>early mobile-robotics foundation] --> V20[PIKU V2.0<br/>ESP32 environmental-inspection robot]
      V20 --> V201[PIKU V2.0.1<br/>matured sensing, hazards, dashboard, AUTO]
      V201 --> A[PIKU 2.1 Rev A<br/>ESP32-S3 standalone prototype]
      A --> S4[Earlier Stage 4 integration<br/>V3.2 migration still pending]
    end

    subgraph PF[PLANNED / FUTURE RESEARCH]
      MIG[Next: migrate frozen standalone V3.2 behavior into Stage 4] --> FULL[PIKU 2.1 full architecture]
      FULL --> MP[Improved mechanical and power platform]
      MP --> PER[Camera perception / calibrated sensing]
      PER --> SPLIT[ESP32-S3 + STM32 split / richer communications]
      SPLIT --> LOC[Localization and mapping]
      LOC --> STACK[Raspberry Pi-class compute / ROS 2 / Edge AI]
      STACK --> DIST[Distributed intelligent monitoring and decision-support CPS]
    end

    S4 -. next software stage .-> MIG
```

## Historical relationship

- **PIKU V1** established an early mobile-robotics base.
- **[PIKU V2.0](https://github.com/hhh-habib/PIKU-V2.0-Physical-Development)** introduced an ESP32 mobile environmental-inspection platform with environmental sensing, manual/autonomous operation, local web supervision, and directional ultrasonic inspection.
- **[PIKU V2.0.1](https://github.com/hhh-habib/PIKU-V2.0.1-Physical-Development)** matured sensing, hazard behavior, dashboard visibility, physical validation, and autonomous operation.
- **PIKU 2.1 Rev A** moved the mobile node to ESP32-S3 N16R8, reorganized power domains, expanded sensing/diagnostics, added MPU6050-assisted relative turning, strengthened priority-aware software, improved AUTO recovery, and retained SoftAP/STA supervision. Its frozen standalone V3.2 firmware and owner-reported supervised functional physical validation were completed on 2026-10-01.
- **Stage 4** earlier placed CPS Node V1, PIKU V2.0.1, and PIKU 2.1 Rev A within a shared multi-node experimental context. The next software stage is migration of frozen standalone V3.2 behavior into that existing integration; V3.2 is not yet claimed there.

No controlled head-to-head performance comparison among these stages is claimed.

## Planned research themes

Future investigation may include:

- improved mechanical robustness and power efficiency;
- camera perception and richer sensing;
- ESP32-S3/STM32 controller partitioning;
- calibrated sensing and uncertainty characterization;
- richer local and inter-node communication;
- localization, mapping, and motion feedback;
- Raspberry Pi-class computing and ROS 2;
- Edge AI for perception and decision support;
- coordinated fixed/mobile sensing; and
- distributed human-in-the-loop environmental, infrastructure, indoor, urban-safety, and security-inspection research.

These are planned directions. Rev A is not a deployable public-safety product, autonomous emergency-response system, certified industrial platform, or current Edge-AI/ROS 2 robot.
