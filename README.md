# Advanced Smart Home Power Board

A modular AC power distribution, load switching, sensing, and local/network control board designed in **KiCad 9.0.8**. The design integrates an **ESP32-S3-WROOM-1** host controller and **W5500** SPI Ethernet interface with an on-board 220V AC to 12V 10A power supply, mains/inverter changeover switching, multi-channel 12V relay control, and electrical/environmental telemetry.

## System Architecture

The schematic is divided into hierarchical KiCad sheets:

* **Root Controller & Interconnect (`ADCVANCED SMART HOME POWER BAORD.kicad_sch`)**: Connects top-level control, SPI/I2C buses, sensor lines, display/UI signals, and AC/contactor nets across sub-sheets.
* **MCU & Peripherals (`esp32 poe.kicad_sch`)**:
  * **Controller**: `ESP32-S3-WROOM-1` with dedicated `RESET` and `BOOT` push buttons, pull-ups, and decoupling capacitors.
  * **USB & SD Storage**: USB interface protected with a `USBLC6-2SC6` ESD array and 5.1k CC resistors, paired with a `MICRO_SD1` (`TFC-9P-1.7H`) slot including card-detect (`SD CD`), filter components, and pull-ups.
  * **Indicators**: Status and power LEDs for quick board state checks.
* **Wired Ethernet (`ethernet.kicad_sch`)**:
  * **MAC/PHY Controller**: `W5500` wired over SPI (`MOSI`, `MISO`, `SCLK`, `GPIO14`, `GPIO18`, `ETH_RST`) with a 25 MHz crystal (`Y2`), ferrite bead isolation (`FB1`), and bias/termination networks.
  * **USB-UART & Auto-Reset**: `CH343P` serial bridge (`TXDO`, `RXDO`) and `MMDT3904` transistors for reset/boot control.
  * **Magnetics**: `HR911105A` RJ45 connector with integrated magnetics and link/activity LEDs.
* **AC PSU, Regulators & Changeover (`ac psu and regulator.kicad_sch`)**:
  * **220V AC to 12V 10A Supply**: Input protection via fuse `F4` (2A), NTC thermistor `TH3`, X-capacitor, and common-mode choke `FL1`, followed by `KBP310G` bridge rectification, `FSGM0565R` flyback switching, `PC817C` optocoupler and `TL431D` secondary feedback regulation, and `MBR20100CT` rectification on the `+12V` output.
  * **Regulators & Aux Rails**: `AP63203WU` (`+3V3`) and `AP63205WU` (`+5V`) synchronous buck converters fed from `+12V`, plus auxiliary headers (`+3V3`, `GND`, `+5V`, `+12V`) with `SS34` protection diodes, rail status LEDs, and AC switch terminals (`J39`, `J40`).
  * **Changeover Contactor**: `FINDER-44.62` (`K23`) relay switching `LOAD LIVE` and `LOAD NEUTRAL` between mains input (`J28`) and inverter input (`J29`).
* **Relays & Expansion (`relays.kicad_sch`)**:
  * **Relay Bank**: Up to 20 `SRD-12VDC-SL-C` 12V relays (`RELAY1`–`RELAY20`) with local headers/connectors.
  * **I2C Drivers & ADC**: `MCP23017` I2C GPIO expanders driving `ULN2003` / `ULN2003ADR` Darlington relay driver arrays, alongside `ADS1115` I2C ADC channels for analog current/voltage inputs.
* **Sensors & Local UI (`sensors.kicad_sch`)**:
  * **Voltage & Current Sensing**: `ZMPT101B` AC voltage sensing and `ACS712` (`ACS712xLCTR-20A`) AC current sensing with `LM358` signal conditioning stages.
  * **RTC & Temperature**: `DS3231MZ` real-time clock with backup battery (`BT2`) and `TMP117AIDRVT` precision I2C temperature sensor with `ALERT` line.
  * **Display & Controls**: `ST7789` display header (`J31`) with display button (`S3`), a 5-button analog/resistor ladder (`SW1`–`SW5`), a `WS2812B` addressable RGB LED, and an `SS8050`-driven buzzer (`BZ1`).

## Key Hardware Features

* **Mains / Inverter Transfer**: Automated or controlled changeover between utility mains and inverter power using a `FINDER-44.62` relay.
* **High-Channel Load Switching**: Up to 20 switched 12V relay channels controlled over I2C expansion (`MCP23017`) and Darlington drivers (`ULN2003`).
* **Local & Remote Telemetry**: Measures AC voltage and current (`ZMPT101B`, `ACS712`, `LM358`, `ADS1115`), board temperature (`TMP117AIDRVT`), and real-time clock timestamps (`DS3231MZ`) with microSD logging support.
* **Flexible Connectivity & UI**: Combines `W5500` Ethernet and `ESP32-S3-WROOM-1` wireless/USB interfaces with an `ST7789` display, push buttons, RGB indicator, and buzzer.[cite: 2, 3, 4, 5, 6]

## Repository Structure

```text
.
|-- ADCVANCED SMART HOME POWER BAORD.kicad_sch
|-- esp32 poe.kicad_sch
|-- ethernet.kicad_sch
|-- relays.kicad_sch
|-- sensors.kicad_sch
|-- ac psu and regulator.kicad_sch
|-- ADCVANCED SMART HOME POWER BAORD.pdf
`-- README.md
