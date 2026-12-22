# AirSense — Visual engineering showcase

> **CONFIDENTIAL PROJECT**  
> Component identities and selected implementation details are intentionally withheld from this public portfolio in accordance with project confidentiality and sponsor-release restrictions. This showcase demonstrates the engineering scope without exposing restricted design information.

## System at a glance

![AirSense system overview](../images/airsense-system-overview.svg)

AirSense integrates environmental sensing, embedded processing, AQI computation and wireless telemetry on a compact custom PCB. Measurements are delivered to a mobile interface for live monitoring.

## Engineering evidence

### 1. PCB schematic and hardware architecture

The project schematic documents the controller, power regulation, sensor interface, connectors and board-level signal routing. The design was developed in KiCad.

**What this demonstrates:** circuit-level integration, power distribution, interface planning and PCB design workflow.

### 2. PCB layout

The PCB layout illustrates component placement, routing, connector locations, mounting provisions and the compact integration of the system.

**What this demonstrates:** practical PCB layout work and hardware integration.

### 3. Assembled prototype

The assembled device photographs document the physical prototype and its connection to the environmental sensing module.

**What this demonstrates:** transition from schematic and layout to a working hardware assembly.

### 4. Mobile monitoring interface

The supplied application screenshot shows a live AQI value, an air-quality status label and detailed particulate readings.

**What this demonstrates:** end-to-end telemetry visualization and a user-facing monitoring workflow.

### 5. Experimental results

The supplied research presentation includes comparisons across ambient air, an empty enclosed box, incense exposure and crowded indoor conditions. The reported data is documented in [experimental results](experimental-results.md).

**What this demonstrates:** prototype evaluation under multiple environmental conditions and communication of observed trends.

## System workflow

```mermaid
flowchart LR
  A[Environmental measurements] --> B[Embedded acquisition]
  B --> C[Validation and processing]
  C --> D[AQI sub-index calculation]
  D --> E[Select highest sub-index]
  E --> F[MQTT telemetry]
  F --> G[Mobile dashboard]
```

## Disclosure boundary

This public showcase intentionally omits restricted component identities, detailed proprietary implementation information, credentials and unapproved manufacturing data. It is intended to communicate the engineering work while respecting project confidentiality.
