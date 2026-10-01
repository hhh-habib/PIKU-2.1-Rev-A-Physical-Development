# Communication and Dashboard

## Local supervision model

PIKU 2.1 Rev A serves its dashboard directly from the ESP32-S3. The browser is the human-supervision interface, while actual sensing, safety decisions, mode state, and motor control remain embedded on the robot.

This is a local network architecture, not a cloud-control system and not an external application-server design.

## Network paths

| Path | Role | Validated boundary |
| --- | --- | --- |
| SoftAP | Direct phone/computer connection and local access without a router | Physically demonstrated in the tested environment |
| STA/Home Wi-Fi | Robot joins a provisioned local 2.4 GHz network while serving its dashboard | Physically demonstrated; practical use observed to approximately 30 ft / 9 m in one environment |
| nRF24 | Secondary bounded heartbeat/experimental M2M path | Not the primary interactive controller and not a validated long-range control link |

The approximate STA distance is an environment-specific observation. Packet loss, jitter, latency distribution, throughput, RSSI-versus-distance, interference, and directional coverage were not instrumented.

## Priority handling

`PriorityWebServer` and the surrounding service loop handle control traffic ahead of lower-priority presentation and auxiliary work. STOP, mode changes, safety evaluation, command/deadman validity, and motion control remain above dashboard rendering, OLED updates, and radio servicing. This supports responsive supervision but is not a deterministic latency guarantee.

## Dashboard views

### Overview

![Overview dashboard](../figures/dashboard/Overview.png)

The landing view summarizes overall safety, mode, current movement, obstacle distance, environmental state, nRF24 condition, sensor health, obstacle-zone state, network access, uptime, and firmware identity.

### Control

![Control dashboard](../figures/dashboard/Control.png)

The Control view places MANUAL/AUTO mode, Pivot/Spin turn mode, speed, intentional hazard override when applicable, alarm controls, direction/STOP buttons, and servo-head controls before diagnostics. It also presents scan and AUTO/recovery state. Held Manual controls refresh; the command timeout is 750 ms. This setting is not a measured release-to-stop or network-latency result.

### Sensors

![Sensors dashboard](../figures/dashboard/Sensors.png)

The Sensors view exposes obstacle, environmental, and inertial evidence. Values must be interpreted according to their sensor limits: MQ-2 is relative/uncalibrated, flame detection is optical and non-certified, and ultrasonic no-echo is not a fabricated distance.

### Communication

![Communication dashboard](../figures/dashboard/Communication.png)

The Communication view presents SoftAP/STA status, access information, network condition, and the secondary nRF24 path. It does not imply an Internet or cloud dependency.

### Systems

![Systems dashboard](../figures/dashboard/Systems.png)

The Systems view collects firmware, runtime, subsystem-health, and diagnostic state to support supervised experiments and troubleshooting.

The screenshots were captured before the frozen V3.2 release. Any older sonar badge or recovery presentation visible in them is a **historical/outdated figure**; the meanings below and the frozen firmware define current behavior. The image assets remain unchanged.

## Ultrasonic status and browser control

| Internal state | Display | Meaning |
| --- | --- | --- |
| `DistanceValid` | VALID with centimetres | Trusted finite range |
| `ClearNoEcho` | OPEN | No useful return; operationally open, not an infinite-distance measurement |
| `SensorFault` | FAULT | Untrusted sensor fault |
| `Stale` | STALE | Old/untrusted result |

The browser uses `/ping` for heartbeat and `/data` for telemetry. Losing an applicable Manual control session or command refresh stops held movement. Provisioned STA/Home Wi-Fi has bounded reconnect handling; SoftAP provides a local access path. No instrumented reconnection-time or packet-loss distribution is claimed.

## Telemetry and local display

`DashboardPublisher` uses change-aware, rate-bounded publication. The dashboard exposes navigation state, sensor freshness/health, selected path, relative-turn progress, scan evidence, blocked retry, boxed/locked recovery, sonar reacquisition, hazard recovery, network/radio state, and system status. The SH1106 OLED provides a smaller local view of robot, environment, communication, and warning state.

## Security boundary

The frozen standalone dashboard uses unauthenticated local HTTP and provides no application-layer encryption or authentication beyond the surrounding Wi-Fi network. It should be operated only on trusted, supervised local networks. Credentials and deployment configuration are intentionally excluded from this documentation repository.
