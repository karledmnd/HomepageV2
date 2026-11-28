---
title: "Baja Buggy Datalogger"
date: 2026-11-16 20:00:00 +0000
last_modified_at: 2026-11-27 20:00:00 +0000
categories: [Projects]
description: "A custom datalogger PCB for a Baja buggy - GPS, IMU, suspension and wheel speed data on one board, with Bluetooth download to a native Windows & macOS app."
image:
  path: /assets/img/posts/datalogger.png
  alt: "3D render of the datalogger PCB"
author: false
---

## 📌 Project Overview

A datalogger PCB built for a Baja buggy. It records what the car is doing on track, and the data is downloaded over Bluetooth to a companion app for viewing afterwards.

- **Primary Goal:** Log wheel speeds, suspension travel, throttle, GPS and IMU data to onboard memory.
- **Tech Stack:** KiCad, ESP32-S3 (ESP-IDF), C# / WPF (Windows app), SwiftUI (macOS app).
- **Status:** Board rev 2.0 built! Bring-up firmware and both companion apps done, now testing the board and writing the logging firmware.

---

## 🛠️ Key Specifications & Hardware Architecture

| Feature | Details / Components |
| :--- | :--- |
| **Microcontroller** | ESP32-S3-MINI-1 |
| **GPS** | u-blox MAX-M10S with external SMA antenna, 10 Hz |
| **IMU** | LSM6DSL 6-axis accelerometer & gyroscope, 200 Hz |
| **Analog Inputs** | MCP3208 12-bit ADC - 4x suspension travel, throttle, battery voltage |
| **Wheel Speed** | 4x pulse inputs, conditioned with a 74LVC14 Schmitt trigger |
| **Storage** | W25Q01JV 1 Gbit NOR flash in quad SPI - about 5.5 h of logging |
| **Connectivity** | Bluetooth LE - session download, live view & settings |
| **Power** | 12V input, AP63203 buck to 3V3, reverse polarity, TVS & PTC fuse protection |
| **Stack-up** | 4-layer board |

---

## 💻 Companion Apps

Both apps are fully native - no web views.

- **Windows:** WPF / .NET 8, single portable exe or installer.
- **macOS:** SwiftUI, MapKit & CoreBluetooth.

Features:

- Download sessions over Bluetooth or open saved `.bjl` log files.
- GPS track on a map, coloured by speed.
- Timeline playback - map, charts, G-G diagram and values all follow the cursor.
- Live view and logger settings over Bluetooth.
- CSV export.

---

## 🗺️ Roadmap

- ✅ Functions defined, components chosen & initial schematics made.
- ✅ Board rev 2.0 - component placement, routing & assembly.
- ✅ Bring-up firmware with self-test, serial console & Bluetooth.
- ✅ Windows & macOS companion apps.
- 🟡 Board bring-up & logging firmware.
- ⏳ LoRa integration for viewing driving data in real time (v2).

---

## ⚙️ Design & Implementation Details

### Still a work in progress. Check back soon!
