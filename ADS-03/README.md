# ADS 03 — MOSFET Sizing and Current Scaling

## Objective
Investigate the effect of transistor width on output voltage and current in a four-NMOS circuit.

## Model parameters
| Parameter | Value |
| --- | --- |
| Initial width | 10 µm |
| Channel length | 1 µm |
| Threshold voltage | 1 V |
| Channel-length modulation | 0 |
| Process transconductance parameter | 50 µA/V² |

## Recorded results

| Q3/Q4 width | V2 | I2 |
| ---: | ---: | ---: |
| 10 µm | 2.5 V | 0.563 mA |
| 100 µm | 2.5 V | 5.62 mA |

```mermaid
xychart-beta
    title "Reported current versus transistor width"
    x-axis ["10 µm", "100 µm"]
    y-axis "Current (mA)" 0 --> 6
    bar [0.563, 5.62]
```

The tenfold width increase produces approximately 9.98 times the current while maintaining the reported output voltage at 2.5 V. This demonstrates the significance of transistor sizing and the width-to-length ratio in MOSFET design.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
