# Backup UPS 12v Compact

[Русская версия](README.ru.md)

A DC backup power board for a 12 V class load, a 12–12.6 V power supply, and a 3-series lithium-ion battery pack with its own BMS. The board automatically switches to the battery when the main supply drops. The output follows the selected source voltage, so it falls as the battery discharges.

![Oblique 3D view of the Backup UPS 12v Compact PCB](3dview.png)

*U1 is shown by its footprint. The 3D model for the TSR 1-2433E was unavailable to KiCad.*


The two-layer PCB measures approximately **70.1 × 76.2 mm**. The design target is **up to 8 A at the load**. This is a design target. Continuous operation at 8 A still needs thermal verification on the assembled board.

## Circuit

- **Power path.** Two LM74700-Q1 ideal-diode controllers (U3, U4) and AOD514 MOSFETs (Q3, Q4) feed a common rail, VOR. The LMV431 detector compares the main supply against a threshold set by RV1 and controls the battery branch. Transfer works in hardware independently of the ESP32-C3. VOR feeds the load through the 10 A fuse F1 and the 2 mΩ shunt R9.
- **Battery charging.** MT3608 (U6) boosts the main supply to approximately 14.7 V. CN3763 (U7) charges the 3S pack to 12.6 V at a nominal 0.8 A. Q12 and Q13 switch the charger's input supply. This lets the ESP32-C3 suspend charging while the load remains powered.
- **Measurement and indication.** INA226 (U5) measures the load voltage and current over I²C. TSR 1-2433E (U1) powers the 3.3 V rail from the fused side of F1, upstream of the output shunt. D4 indicates battery mode, D5 charge complete, and D6 charging.

## Connectors

Pin numbers are KiCad pad numbers. Use the pin 1 marking on the board to orient the connector.

| Connector | Type | Pinout |
| --- | --- | --- |
| **J1** — PSU and battery input | 4-pin, 5.0 mm terminal block | 1: PSU +12 V · 2: PSU return · 3: battery positive · 4: battery return. Pins 2 and 4 share GNDPWR. |
| **J2** — I²C | 4-pin JST PH, 2.0 mm | 1: 3.3 V · 2: SDA · 3: SCL · 4: GNDPWR |
| **J4** — external indicators | 5-pin JST PH, 2.0 mm | 1: battery LED cathode (BAT_SINK) · 2: battery LED anode · 3: common anode for charge indicators · 4: charge-complete LED cathode (DONE) · 5: charging LED cathode (CHRG) |
| **J5** — load output | 2-pin, 5.0 mm terminal block | 1: VOUT · 2: GNDPWR |

J4 uses the same current-limiting resistors as the on-board LEDs. R15 feeds the battery LED branch from VOUT and R14 feeds the charging indicators from the charger rail. On-board and external LEDs on the same branch share current, so their brightness depends on their forward voltages.

## ESP32-C3 signals

| GPIO | Signal | Function |
| --- | --- | --- |
| GPIO0 | BAT_MEAS | ADC1 input. The 100 kΩ / 20 kΩ divider and 100 nF filter give 2.10 V at 12.6 V battery voltage. Multiply the calibrated ADC voltage by 6. |
| GPIO3 | CHRG_SIG | Charging status from CN3763 |
| GPIO4 | ON_BATTERY | High when the main supply falls below the detector threshold. Actual battery current is not measured by this signal. |
| GPIO5 | CHG_EN | Low disables charging. High enables it. A pull-up enables charging while the pin is high impedance. |
| GPIO7 | DONE_SIG | Charge-complete status from CN3763 |
| GPIO8 / GPIO9 | SDA / SCL | I²C bus shared by INA226 and J2 |

## Differences from Backup UPS 12v Module

| Feature | Compact | [Backup UPS 12v Module](https://github.com/abel-msk/Backup-UPS-12v-Module) |
| --- | --- | --- |
| Output | One load connector (J5). The output powers up when a source is available. | Multiple load connectors and a dedicated output switch input (J10). |
| Indicators | One 5-pin header (J4) for battery, charging, and charge complete. | Separate headers for charge status (J11) and output/battery status (J12). |
| Display interface | 4-pin I²C connector (J2). | 8-pin display connector (J13) with I²C and SPI. |
| 3.3 V rail | TSR 1-2433E switching regulator. | AMS1117-3.3 linear regulator. |
| Battery control | GPIO0 measures pack voltage and GPIO5 can disable charging. | The original schematic uses the hardware charger without these GPIO functions. |

## KiCad files

- [Project](Backup%20UPS%2012v%20Compact.kicad_pro)
- [Main schematic](Backup%20UPS%2012v%20Compact.kicad_sch), [charger](charger.kicad_sch), and [main-supply detector](detector.kicad_sch)
- [PCB layout](Backup%20UPS%2012v%20Compact.kicad_pcb)
