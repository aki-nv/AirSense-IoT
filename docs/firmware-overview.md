# Firmware overview

## Firmware workflow

1. Board initialization
2. Sensor/interface initialization
3. Measurement acquisition
4. Input validation
5. AQI computation
6. MQTT connection and publishing
7. Error handling and retry

## Reliability notes

A production implementation should define measurement validity limits, sampling cadence, network retry policy, watchdog behavior and clear diagnostic logging. Exact values belong in the implementation-specific documentation.
