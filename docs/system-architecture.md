# System architecture

## Functional blocks

| Block | Responsibility |
|---|---|
| Environmental sensing | Collects particulate and environmental measurements |
| Embedded controller | Coordinates acquisition, processing and communication |
| AQI calculation | Converts supported measurements into an air-quality indicator |
| MQTT communication | Publishes telemetry to a broker |
| Monitoring application | Displays received measurements |

## Data path

`Sensors → Controller → Processing → AQI calculation → MQTT broker → Application`

## Design considerations

- Keep sensor acquisition and network publishing decoupled.
- Validate readings before publishing.
- Handle communication timeouts and reconnects.
- Keep credentials and broker secrets out of source control.
- Document units, sampling intervals and AQI methodology alongside any released implementation.

## Confidentiality

Part-specific identifiers and non-public implementation details are omitted from this public overview.
