# 📘 BedJetWebSchedule – GitHub Wiki

---

## Home

**BedJetWebSchedule** is an ESP32-based web and scheduling controller for **BedJet V3** devices.
It connects to the BedJet over **Bluetooth Low Energy (BLE)** and exposes a modern **local web UI** for:

* Manual control (mode, fan, temperature)
* Time-of-day scheduling
* Persistent storage of schedules
* AP-only or Wi-Fi client operation
* Optional headless operation after configuration

This project is:

* Fully **local** (no cloud dependency)
* Designed for **ESP32 S3 / C3 / C6**
* Built for **low memory pressure**
* Licensed under **GPL-3.0**

---

## Hardware Requirements

### Supported ESP32 Targets

Recommended:

* **ESP32-S3** (best RAM, USB, fastest UI)
* **ESP32-C6** (Matter-capable, future expansion)

Works:

* ESP32-WROOM-32 (tight on RAM)

### BedJet

* BedJet **V3**
* Powered and operational
* BLE enabled (default)

### Power

* ESP32 can be powered directly from the **BedJet V3 USB port**
* Typical draw is well under BedJet USB limits

---

## Flashing & Setup

### Arduino IDE

* Install **Espressif ESP32 Board Package**
* Select correct board (ex: *ESP32 S3 Dev Module*)
* Enable PSRAM if available

### Flashing

1. Connect ESP32 via USB
2. Hold **BOOT** if required
3. Upload sketch
4. Open Serial Monitor @ 115200 baud

### First Boot

* Device starts in **Setup AP Mode**
* SSID: `BedJetSetup-XXXX`
* Open: `http://192.168.4.1`

---

## Application Architecture

### High-Level Flow

```
Web UI  →  Scheduler  →  BLE Command Queue  →  BedJet
             ↑
          Storage
```

### Core Modules

| File                    | Responsibility                                |
| ----------------------- | --------------------------------------------- |
| `BedJetWebSchedule.ino` | Minimal bootstrap                             |
| `AppBle.*`              | BLE discovery, connect, command TX, notify RX |
| `WebUi.*`               | Main control UI                               |
| `AppWebConfig.*`        | Wi-Fi / device setup UI                       |
| `Scheduler.*`           | Time-based schedule execution                 |
| `Storage.*`             | NVS persistence                               |
| `TimeSync.*`            | NTP + RTC handling                            |
| `Types.h`               | Shared enums & structs                        |

---

## BLE Protocol (BedJet)

### Reverse-Engineered BLE Characteristics

| UUID         | Purpose              |
| ------------ | -------------------- |
| `00002000`   | Status notifications |
| `00002001`   | Device name          |
| `00002004`   | Command write        |
| `00002005/6` | Version info         |

### Supported Commands

* Heat
* Cool
* Turbo
* Extended Heat
* Fan speed
* Temperature
* Timed run
* Off

Commands are queued and serialized to avoid BLE congestion.

---

## Web UI (Control)

### Features

* Real-time status
* Mode buttons
* Fan & Temperature controls (side-by-side on desktop)
* Visual press feedback
* Mobile responsive

### UI Design

* Single-page HTML
* Inline CSS
* Minimal JS
* Optimized for:

  * Low RAM
  * Fast render
  * No external assets

---

## Web Config UI

### Purpose

Used only for **setup & maintenance**.

### Features

* Wi-Fi SSID / Password
* DHCP or Static IP
* Hostname / mDNS
* BedJet MAC
* Device Name
* Back button matching main UI style

### Design Notes

* Same visual language as Web UI
* Inputs sized to expected data length
* All buttons provide press feedback
* Static IP fields dynamically shown

---

## Scheduling Engine

### Behavior

* Time-of-day schedules (not duration)
* Weekday support
* Multiple entries
* Persistent across reboots

### Execution

* Scheduler wakes periodically
* Compares current time
* Applies delta commands only
* BLE connection established **only when needed**

---

## Storage Model

* Uses ESP32 **NVS**
* Stored:

  * Wi-Fi config
  * Device metadata
  * Schedules
* Safe writes with versioning hooks

---

## Networking Modes

### Setup AP Mode

* Forced on first boot
* Forced by holding **BOOT** at power-up
* No external network required

### Station Mode

* Joins local Wi-Fi
* Web UI served over LAN
* mDNS supported (`http://hostname.local`)

---

## Matter / Home Automation (Future)

Current:

* Standalone local web app

Planned / Possible:

* ESP32-C6 Matter support
* Alexa / Google Home via Matter bridge
* Home Assistant integration

---

## Troubleshooting

### BLE Won’t Connect

* Ensure BedJet is not paired to phone
* Retry connect (BLE can be flaky)
* Power cycle BedJet

### Web UI Buttons Don’t Work

* Check JS not blocked
* Confirm BLE connected
* Watch Serial logs

### ESP32 Reboots

* Watchdog timeout → BLE or async TCP stall
* Reduce blocking code
* Ensure `delay(2)` in loop

---

## Licensing

**GPL-3.0**

You may:

* Use
* Modify
* Redistribute

You must:

* Keep license
* Disclose source
* Preserve freedoms

---

## Contributing

Contributions welcome:

* BLE protocol improvements
* UI enhancements
* Matter support
* New ESP32 targets

Please:

* Keep memory usage low
* Avoid blocking calls
* Test on real hardware

---

## Acknowledgements

* BedJet community reverse-engineering efforts
* Espressif
* Arduino ESP32 core

---


