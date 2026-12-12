# ADS 04 — Transistor DC Bias and Channel Length

## Objective
Compare calculated and simulated transistor operating-point values, then examine the impact of reducing channel length.

## Recorded comparison

| Parameter | Calculated | Initial simulation | Reduced-length simulation |
| --- | ---: | ---: | ---: |
| Source voltage | 2.5 V | 2 V | 2 V |
| Drain voltage | 10 V | 7 V | 7 V |
| Gate voltage | 8 V | 7 V | 7 V |
| Drain current | 0.5 mA | 0.4 mA | 0.598 mA |

```mermaid
flowchart LR
 A[Theoretical DC analysis] --> B[ADS operating-point simulation]
 B --> C[Reduce channel length to reported 0.1]
 C --> D[Compare drain current]
```

Reducing channel length to the report's stated value of 0.1 increases simulated drain current from 0.4 to 0.598 mA, a derived increase of 49.5%. The voltage and current differences between calculation and simulation illustrate the importance of model assumptions and operating-point verification.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
