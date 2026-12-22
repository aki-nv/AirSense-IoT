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

## Project confidentiality

> **Confidential project details:** Certain component identities, implementation details and design information are intentionally withheld from this public portfolio in accordance with project confidentiality and sponsor-release restrictions. The public documentation focuses on the engineering architecture, integration and demonstrated functionality without disclosing restricted information.

This is a deliberate disclosure boundary, not an omission in the project work.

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

## Visual engineering showcase

Explore the [visual engineering showcase](docs/visual-showcase.md), including the system overview, PCB design evidence, prototype documentation, mobile interface and experimental evaluation.

## Experimental results

The project paper's reported measurements and a short interpretation are documented in [Experimental results](docs/experimental-results.md). The implementation notes explain the firmware source review and public-release security requirements in [Firmware implementation notes](docs/firmware-implementation-notes.md).

## Project status

The public repository contains the project overview, architecture, hardware and firmware documentation, and reported experimental results. Raw firmware source and detailed board files are not published yet because the supplied sketch contains hard-coded network credentials and project-specific component identifiers that require security cleanup and release approval.

## Contributions and usage

This is a project portfolio record. Please contact the author before reusing project-specific material.
