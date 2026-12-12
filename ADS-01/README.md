# ADS 01 — Resistive Network and DC Sweep

## Objective
Model a resistor network with a 20 kΩ load in Keysight Advanced Design System (ADS) and examine output voltage and load current as the source varies from 0 to 20 V.

```mermaid
flowchart LR
 A[Variable DC source] --> B[Resistive network]
 B --> C[20 kΩ load]
 C --> D[Output voltage and load current]
```

## Results
The recorded sweep shows an approximately linear output from 0 to 1.6 V. At the upper end, the output-to-input ratio is approximately 0.08. Using Ohm's law, the corresponding load current is approximately 80 µA (derived from the reported voltage and load resistance).

| Parameter | Value |
| --- | --- |
| Source sweep | 0–20 V |
| Load resistance | 20 kΩ |
| Approximate maximum output | 1.6 V |
| Derived maximum load current | 80 µA |

The results demonstrate voltage division and proportional current flow through a linear resistive network.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
