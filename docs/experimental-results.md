# Experimental results

This page summarizes the experimental data reported for the AirSense prototype. Values below are transcribed from the project's conference paper and are presented as reported, not as independently re-measured data.

## Average readings under different environments

| Environment | AQI | PM1.0 (µg/m³) | PM2.5 (µg/m³) | PM10 (µg/m³) | VOC index |
|---|---:|---:|---:|---:|---:|
| Ambient air (baseline) | 145 | 62 | 92 | 145 | 190 |
| Empty enclosed box | 125 | 48 | 78 | 120 | 150 |
| Box + 1 incense stick | 190 | 95 | 135 | 210 | 260 |
| Box + 5 incense sticks | 310 | 180 | 280 | 420 | 420 |
| Crowded indoor place | 220 | 110 | 165 | 250 | 300 |
| Same place (no crowd) | 155 | 70 | 100 | 160 | 200 |

## Time-based variation

| Time (min) | AQI | PM2.5 (µg/m³) | PM10 (µg/m³) | VOC index | NOx index |
|---:|---:|---:|---:|---:|---:|
| 0 | 170 | 120 | 190 | 240 | 42 |
| 2 | 180 | 135 | 210 | 260 | 48 |
| 4 | 190 | 150 | 235 | 280 | 52 |
| 6 | 200 | 165 | 260 | 300 | 58 |
| 8 | 205 | 175 | 280 | 320 | 62 |
| 10 | 210 | 185 | 300 | 340 | 68 |

## Observations reported

- The highest values in the controlled-box tests occurred with five incense sticks.
- The crowded indoor test reported higher particulate and VOC readings than the same location without a crowd.
- The time-series table shows increasing AQI, particulate matter and gas-index readings over the recorded ten-minute interval.
- The paper reports a temporary power-regulation issue during preliminary validation and notes that it was addressed in a subsequent hardware revision.

## UI demonstration

A mobile-app screenshot supplied with the project materials shows a live AQI display of 127, the status label "Unhealthy for Sensitive Groups", PM1.0 of 42.7 µg/m³ and PM2.5 of 46.5 µg/m³. This is a single interface snapshot and should not be interpreted as a controlled experimental result.

## Interpretation and limitations

These are prototype measurements reported in the project paper. They are not a certification or a claim of regulatory-grade accuracy. The test setup, calibration baseline, sampling duration and environmental conditions should accompany any future comparison or validation.

The source paper's Table 3 lists the values above. Use the table as the canonical numerical record when reproducing the reported results.
