# Firmware implementation notes
# Firmware implementation notes

> **CONFIDENTIAL PROJECT INFORMATION**  
> Specific component identities and selected implementation details are intentionally withheld from this public portfolio under project confidentiality and sponsor-release restrictions. This is a deliberate disclosure boundary; the repository documents the engineering workflow and system behavior without publishing restricted information.


## Source material reviewed

The supplied firmware sketch is an Arduino-style ESP32 program using:
- Wi-Fi connection setup
- MQTT publishing through a public broker
- I²C sensor communication
- Periodic acquisition and JSON telemetry publishing
- On-device AQI sub-index calculations

The supplied research paper describes an ESP-IDF development environment. The uploaded sketch, however, uses Arduino framework headers and APIs. These are different development environments; this repository should identify the actual build environment for each released firmware version rather than treating them as interchangeable.

## AQI calculation in the supplied sketch

The sketch computes sub-indices for PM2.5, PM10 and NOx, then selects the maximum as the final AQI. The paper describes the general linear-interpolation formula:

`AQI = ((I₂ - I₁) / (B₂ - B₁)) × (P - B₁) + I₁`

where `P` is the measured pollutant concentration, `B₁` and `B₂` are concentration breakpoints, and `I₁` and `I₂` are index breakpoints.

## Public-release security

The uploaded sketch contains a hard-coded Wi-Fi network name and password. Those credentials must never be committed to a public repository. Replace them with local, untracked configuration or environment-specific secrets before publishing source code.

The sketch also contains project-specific sensor driver identifiers. They are omitted from this public implementation note in accordance with the project's documentation confidentiality constraint.

## Items to resolve before publishing firmware source

- Remove all Wi-Fi credentials and private endpoints.
- Confirm sponsor approval for publishing the exact sensor and controller identifiers.
- Confirm the intended framework and document the actual tested build environment.
- Verify the AQI breakpoint tables and behavior above the implemented ranges.
- Check reconnect behavior, sensor-read error handling and timing.
- Add board, pin and dependency details only after confirming they are approved for public release.

No claim is made here that the uploaded sketch has been independently built or tested.
