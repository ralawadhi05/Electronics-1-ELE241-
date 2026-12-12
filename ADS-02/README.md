# ADS 02 — Diode Circuit Analysis

## Objective
Investigate the output-voltage response of a diode and resistor circuit under three configurations using Keysight ADS.

```mermaid
flowchart TD
 A[DC input sweep] --> B[Original diode circuit]
 A --> C[Reversed diode orientation]
 A --> D[Additional 1 kΩ resistor]
 B --> E[Compare output-voltage curves]
 C --> E
 D --> E
```

## Design comparison

| Configuration | Reported behavior |
| --- | --- |
| Original circuit | Voltage clamping around the diode conduction threshold |
| Reversed diode | Changed voltage response due to diode polarity |
| Additional 1 kΩ resistor | Modified current flow and voltage drops |

The assignment demonstrates how component orientation and resistance affect nonlinear circuit response. Comparing the three curves connects diode conduction theory with practical simulation analysis.

## Original laboratory documentation

[View the laboratory report (PDF)](Lab-Report.pdf) for circuit schematics, simulation plots and experimental analysis.

[Back to portfolio](../README.md)
