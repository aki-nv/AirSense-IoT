# AirSense — IoT Air Quality Monitor

A PCB-based IoT air-quality monitoring project developed with **ChipIOT Embedded Solutions Pvt. Ltd.**

AirSense is designed to collect environmental measurements, calculate an air-quality indicator on-device, and publish readings for remote monitoring.

> **Project confidentiality:** Specific sensor and microcontroller part numbers are intentionally not disclosed. This repository documents the system at an architectural level and should only contain material approved for public release.

## System overview

```mermaid
flowchart LR
  A[Environmental sensing] --> B[Embedded controller]
  B --> C[Measurement processing]
  C --> D[AQI calculation]
  D --> E[MQTT publishing]
  E --> F[Monitoring application]
  G[Power input] --> H[On-board regulation]
  H --> B
  H --> A
```

## Monitored parameters

- Particulate matter: PM1.0, PM2.5, PM4.0 and PM10
- Temperature and relative humidity
- VOC and NOx indices

## Hardware

- Custom PCB designed in KiCad
- On-board regulated power rails
- Power-status indicator
- Bootloader and debugging access
- Digital sensor interface

## Firmware and data flow

1. Initialize the board and sensor interface.
2. Read environmental measurements.
3. Process measurement values and calculate the air-quality indicator using the selected breakpoint/interpolation method.
4. Publish readings to an MQTT broker.
5. Make measurements available to a connected monitoring application.

## Repository structure

```text
AirSense-IoT/
├── docs/
│   ├── system-architecture.md
│   ├── hardware-overview.md
│   └── firmware-overview.md
├── firmware/
│   └── README.md
├── hardware/
│   └── README.md
├── images/
│   └── README.md
└── README.md
```

## Project status

This repository currently provides the public project overview and documentation structure. Firmware, PCB manufacturing files, photographs, and test results should be added only after checking ownership and confidentiality permissions.

## Contributions and usage

This is a project portfolio record. Please contact the author before reusing project-specific material.
