# Firmware
# Firmware

> **CONFIDENTIAL IMPLEMENTATION DETAILS**  
> Certain component identifiers, driver-specific details and implementation information are intentionally withheld from this public repository in accordance with project confidentiality and sponsor-release restrictions. The public notes describe the firmware architecture and responsibilities without disclosing restricted information.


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
