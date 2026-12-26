<div align="center">

# IoT Retrofit for an Environmental Test Chamber

### Reading a TEMI1500 controller over a serial link and streaming it with an ESP32

**Phan Van Hoang Anh**<br><sub>Engineering internship, Milwaukee Vietnam · Test Lab · 2024</sub>

<p>
<img src="https://img.shields.io/badge/ESP32-gateway-E7352C?style=flat-square&logo=espressif&logoColor=white" alt="ESP32: gateway">
<img src="https://img.shields.io/badge/Modbus-ASCII-B22222?style=flat-square" alt="Modbus: ASCII">
<img src="https://img.shields.io/badge/MQTT-telemetry-660066?style=flat-square&logo=mqtt&logoColor=white" alt="MQTT: telemetry">
<img src="https://img.shields.io/badge/PlatformIO-Arduino-F5822A?style=flat-square&logo=platformio&logoColor=white" alt="PlatformIO: Arduino">
</p>

</div>

---

## TL;DR

A test chamber with no network connection becomes a live data source. An ESP32 polls its TEMI1500 controller and publishes temperature, humidity and run state, **without modifying the chamber's own controls**.

## System overview

```mermaid
flowchart LR
  T[TEMI1500<br/>controller] -- "Modbus ASCII<br/>115200 baud, 7 data bits" --> E[ESP32]
  R[Run signal<br/>GPIO 2] --> E
  E -- "process data" --> M[MQTT broker]
  E -- "start / stop events" --> M
  F[Firmware server] -- OTA --> E
```

## What is measured

| Field | Meaning |
|---|---|
| `tempPV`, `tempSP` | Temperature, measured and setpoint |
| `wetPV`, `wetSP` | Wet-bulb temperature, measured and setpoint |
| `humiPV`, `humiSP` | Humidity, measured and setpoint |
| `nowSTS` | Running or stopped |

## Design notes

- **7-bit serial.** The Arduino `HardwareSerial` class does not cover the required 7-bit setup, so the port is configured through the ESP-IDF UART driver.
- **One request for all values.** The frame `:01030000000AF2` reads ten holding registers from device 1 every 3 seconds.
- **Events on change.** Run state is published separately, only when it changes.
- **Unattended operation.** A 60-second watchdog guards the network setup, and firmware is checked every 5 minutes.

The gateway currently **reads** the chamber. Writing setpoints is not implemented in the published firmware.

## Quick start

```bash
git clone https://github.com/hoanganhidi0822/Milwaukee-Chamber-IoT.git
cd Milwaukee-Chamber-IoT/ESP_IDF_CHAMBER
export APP_ENC_KEY="..." APP_API_KEY="..."
export WIFI_SSID="..." WIFI_PASSWORD="..."
export MQTT_USER="..." MQTT_PASSWORD="..."
pio run -t upload
pio device monitor
```

`platformio.ini` reads these values from the environment, so no credentials are stored in the repository. Set the server addresses in the same file.

Use a level shifter or transceiver that matches the chamber's serial interface. Do not connect RS-232 or RS-485 lines directly to ESP32 pins.

## Repository structure

| Path in `ESP_IDF_CHAMBER/src/` | Purpose |
|---|---|
| `main.cpp` | Scheduling, polling and watchdog |
| `uart.*` | 7-bit UART configuration |
| `hex.*` | Decoding of Modbus ASCII replies |
| `mqttHelper.*` | Telemetry and status |
| `OTAHelper.*`, `infoHelper.*` | Updates and device registration |

---

<div align="center"><sub>Maintained by <a href="https://github.com/hoanganhidi0822">Phan Van Hoang Anh</a> · Questions and bug reports are welcome in Issues.</sub></div>
