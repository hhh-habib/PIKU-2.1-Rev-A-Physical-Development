# Power and Interface Architecture

## Authoritative power tree

```mermaid
flowchart TB
    B[3 x 18650 Li-ion cells in 3S<br/>11.1 V nominal / 12.6 V full] --> P[3S 12.6 V Type-C<br/>charging/protection board, 2 A]
    P --> SW[Master ON/OFF switch]
    SW --> B1[LM2596 Buck #1<br/>set to 6.2 V]
    SW --> B2[LM2596 Buck #2<br/>set to 5.2 V]
    B1 --> L[L298N motor-power input only]
    L --> M[Left and right motor pairs<br/>four 6 V geared motors]
    B2 --> VIN[ESP32-S3 VIN]
    B2 --> P5[SG90 / HC-SR04 / MQ-2 /<br/>regulated nRF24 adapter]
    VIN --> V3[ESP32-S3 3V3 output]
    V3 --> P3[Left IR / right IR / DHT22 / flame /<br/>MPU6050 / SH1106 OLED]
```

The two converters operate in parallel from the switched battery supply. Their positive outputs are separate. All subsystem grounds are common.

## Rail allocation

| Rail | Source | Loads | Boundary |
| --- | --- | --- | --- |
| 6.2 V motor-driver rail | LM2596 #1 | L298N power input only; motors are downstream of the driver | No connection from Buck #2 to the L298N |
| 5.2 V logic/peripheral rail | LM2596 #2 | ESP32-S3 VIN, SG90, HC-SR04, MQ-2, nRF24 regulated-adapter input | 5 V-class prototype rail, not an independently certified supply |
| 3.3 V peripheral rail | ESP32-S3 3V3 | Left/right IR, DHT22, flame module, MPU6050, SH1106 OLED | Limited to the documented Rev A loads |

## L298N implementation

- Buck #1 OUT(+) connects to the L298N power input.
- Buck #1 OUT(−) connects to L298N GND and the common ground.
- ENA and ENB jumpers are removed.
- ENA and ENB are physically tied and driven by GPIO18 shared PWM.
- 5V-EN remains installed.
- Direction lines are GPIO39, GPIO40, GPIO41, and GPIO42.
- No separate external 5 V or 5.2 V rail is shown feeding the L298N logic terminal.

The implemented board's internal logic voltage was not independently measured. The 6.2 V value identifies the regulated rail feeding the driver, not motor terminal voltage under load; the L298N introduces voltage loss.

## Implemented voltage dividers

Both interfaces use the same physical topology:

```text
5 V-class signal ── 47 kΩ ──┬── ESP32-S3 input
                             │
                           100 kΩ
                             │
                            GND
```

The nominal ratio is `100 / (47 + 100) ≈ 0.680`; a nominal 5.0 V input would produce approximately 3.40 V. This records the prototype construction and is not a certification of protected input voltage under every tolerance and operating condition.

| Interface | Source | Divider output |
| --- | --- | --- |
| Ultrasonic ECHO | HC-SR04 ECHO | GPIO10 |
| Relative gas/smoke signal | MQ-2 AO | GPIO4 |

HC-SR04 TRIG connects directly from GPIO9. MQ-2 remains powered from the 5.2 V rail.

## Shared buses and grounding

MPU6050 uses I²C on SDA GPIO1 and SCL GPIO2. The SH1106 and nRF24 share MOSI GPIO11 and SCK GPIO12; the nRF24 additionally uses MISO GPIO13. Independent OLED CS and nRF24 CSN/CE lines avoid shared selection.

All converter, controller, driver, sensor, actuator, display, and radio grounds must share a common reference. A missing common ground can make otherwise correct signal connections invalid or unsafe.

## Prototype-specific implementation note

The final tested Rev A did not include added 100 nF motor suppression capacitors, a 470 µF motor-rail bulk capacitor, or another external motor-noise capacitor network. That evidence should not be generalized into a design recommendation; filtering and decoupling remain candidates for future revisions.
