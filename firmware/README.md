# Firmware

The device firmware is developed in Embedded C using an ESP-IDF-based workflow.

## Responsibilities

- Initialize hardware and communication interfaces.
- Acquire environmental measurements over I²C.
- Validate and process readings.
- Calculate the air-quality indicator.
- Publish telemetry using MQTT.
- Report faults and recover from transient communication failures.

## Public-release checklist

Before adding firmware source, remove credentials, private broker endpoints, proprietary libraries and any sponsor-confidential material.
