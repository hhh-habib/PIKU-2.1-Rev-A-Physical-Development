# Hardware Architecture

## Scope and baseline

This document describes the physically implemented PIKU 2.1 Rev A standalone prototype. The current validated standalone firmware reference is tag `revA-standalone-v3.2-physical-validated-20261001`, executable source commit `41281d8325d88c70e074e008a2550a1164102132`. The hardware design did not change in V3.2; the earlier `v2.1-revA-final` reference is historical. Later Stage-4 networking work is outside this hardware baseline.

## Platform composition

| Subsystem | Implemented hardware | Role |
| --- | --- | --- |
| Controller | ESP32-S3 DevKitC-1 N16R8, 16 MB flash, 8 MB PSRAM | Embedded control, Wi-Fi, sensing, telemetry, display, and radio coordination |
| Mobility | 4WD chassis, four 6 V DC geared motors | Left/right paired open-loop drive |
| Motor interface | L298N dual H-bridge | Direction control and shared enable PWM |
| Scanning range | SG90 + HC-SR04 | Servo-directed left/front/right ranging |
| Low obstacle zones | Two reflective IR modules | Independent front-left and front-right evidence |
| Inertial sensing | MPU6050/GY-521 | Motion, tilt, and short-term relative turn assistance |
| Environment | DHT22, MQ-2, digital flame module | Temperature/humidity and prototype relative hazard sensing |
| Local output | 1.3-inch 128 × 64 SH1106 SPI OLED | Robot, environment, communication, and warning status |
| Secondary radio | nRF24L01+PA+LNA with SMA antenna and regulated adapter | Bounded heartbeat/experimental M2M path |
| Power | 3S 18650 pack, charging/protection board, switch, two LM2596 converters | Separate motor and logic/peripheral positive rails |
| Signal conditioning | Two 47 kΩ/100 kΩ dividers | HC-SR04 ECHO and MQ-2 AO reduction before ESP32-S3 inputs |

All grounds share one common reference.

## Physical arrangement

The four geared motors are grouped as left and right pairs. The servo-mounted ultrasonic head is positioned above the front body, while the reflective IR modules cover lower front-left and front-right zones that may not intersect the ultrasonic path. The top deck carries the controller, power conversion, environmental sensing, display/radio hardware, and prototype wiring.

The sensor zones are complementary. A clear report from one sensor class does not erase valid obstacle evidence from another class.

![PIKU 2.1 Rev A main prototype](../figures/robot/Piku2.1_Rev_A.jpeg)

## ESP32-S3 pin map

| Function | GPIO | Electrical/functional note |
| --- | ---: | --- |
| Right motor IN1 / IN2 | 39 / 40 | Right-side direction |
| Left motor IN3 / IN4 | 41 / 42 | Left-side direction |
| L298N ENA + ENB | 18 | Physically tied shared PWM; both enable jumpers removed |
| SG90 signal | 21 | Servo control |
| HC-SR04 TRIG / ECHO | 9 / 10 | ECHO through 47 kΩ/100 kΩ divider |
| Left / right IR DO | 7 / 8 | Digital, active LOW |
| MPU6050 SDA / SCL | 1 / 2 | I²C, initialized at 400 kHz |
| MQ-2 AO | 4 | Through 47 kΩ/100 kΩ divider |
| DHT22 data | 5 | Digital sensor data |
| Flame sensor DO | 6 | Active HIGH; AO disconnected |
| SPI MOSI / SCK / MISO | 11 / 12 / 13 | Shared OLED/nRF24 bus; MISO used by nRF24 |
| nRF24 CE / CSN | 14 / 15 | Radio control and chip select |
| OLED CS / DC / RESET | 17 / 47 / 48 | Independent OLED control |
| GPIO16 | — | Intentionally unused |
| Physical buzzer | — | Not installed; firmware pin is `-1` |

## Motor subsystem

The L298N drives left and right motor pairs. GPIO39/40 and GPIO41/42 control direction, while a single GPIO18 PWM signal drives the physically tied ENA and ENB inputs. The firmware uses 20 kHz, 8-bit PWM on channel 4. Because enable is shared, Rev A does not provide independent left/right duty control; steering uses H-bridge direction states.

The L298N receives its motor-power input only from the 6.2 V converter branch. ENA and ENB jumpers are removed, while 5V-EN remains installed. No external 5.2 V peripheral-rail connection is made to the L298N.

## Scanning and obstacle sensing

The SG90 commands are 170° for physical left, 90° for front, and 10° for physical right. The HC-SR04 is powered from the 5.2 V rail; its TRIG is direct from GPIO9 and its ECHO is divided before GPIO10. The two 3.3 V reflective IR modules provide active-LOW evidence on GPIO7 and GPIO8.

The final physical record observed representative IR detection at approximately 7 cm in the tested setup and unreliable detection of tested black targets. These are environment- and target-dependent observations, not guaranteed ranges.

## Inertial, environmental, display, and radio interfaces

- **MPU6050:** 3.3 V, I²C address `0x68` with `0x69` fallback check; ±4 g accelerometer, ±500 °/s gyroscope, 21 Hz filter bandwidth, and 25 ms firmware sampling.
- **DHT22:** 3.3 V on GPIO5 for temperature/humidity telemetry.
- **MQ-2:** module powered from 5.2 V; uncalibrated analog output divided before GPIO4.
- **Flame module:** 3.3 V, digital output to GPIO6, active HIGH, analog output disconnected, with a black optical shroud installed.
- **SH1106:** 3.3 V, 128 × 64 hardware-SPI OLED sharing MOSI/SCK with nRF24 but using independent control lines.
- **nRF24:** PA+LNA radio through a regulated adapter powered by the 5.2 V rail; standalone configuration uses channel 76, 250 kbps, LOW PA, 16-bit CRC, and dynamic payloads.

## Explicitly absent from Rev A

- Physical buzzer
- Motor suppression or external motor-rail bulk capacitors
- Wheel encoders or odometry
- Compass/magnetometer
- Camera
- STM32 controller
- Raspberry Pi-class computer

Their absence describes the tested Rev A implementation; it is not a recommendation for future designs.

## Simplified circuit overview

![Simplified prototype interconnection and power architecture.](../figures/circuit/Circuit_Diagram.png)

*Simplified prototype interconnection and power architecture.*

This figure is a system-level overview, not a certified schematic, construction-ready production design, or industrial wiring specification. The tables in this document and [Power and Interface Architecture](POWER_AND_INTERFACE_ARCHITECTURE.md) carry the exact Rev A implementation details, including two physical IR modules and the two 47 kΩ/100 kΩ dividers.

## Physical views

| Front | Left |
| --- | --- |
| ![Front](../figures/robot/front_side.png) | ![Left](../figures/robot/left_side.png) |

| Rear | Top |
| --- | --- |
| ![Rear](../figures/robot/rear_side.png) | ![Top](../figures/robot/up.png) |

The top view is especially useful for examining controller placement, converters, sensing modules, radio/display arrangement, wiring, and subsystem integration.
