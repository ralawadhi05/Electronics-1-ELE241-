# Electronics I — ELE241

**Keysight ADS | Semiconductor Circuits | DC Simulation | Transistor Design**

An engineering portfolio of four Advanced Design System (ADS) simulation assignments completed at the American University of Sharjah in Spring 2025. The work progresses from resistive circuits and diode behavior to MOSFET sizing and transistor operating-point analysis.

## Simulation portfolio

| Assignment | Engineering focus |
| --- | --- |
| [01 — Resistive network](ADS-01/) | Voltage division, DC sweep and load current |
| [02 — Diode circuits](ADS-02/) | Nonlinear response, clamping and diode polarity |
| [03 — MOSFET sizing](ADS-03/) | Width-to-length ratio and drain-current scaling |
| [04 — Transistor bias](ADS-04/) | Operating-point calculations and channel-length effects |

## Engineering workflow

```mermaid
flowchart LR
 A[Circuit analysis] --> B[ADS schematic]
 B --> C[DC simulation]
 C --> D[Voltage and current plots]
 D --> E[Compare theory and simulation]
```

## Selected results

| Experiment | Reported observation |
| --- | --- |
| Resistive network | Approximately 1.6 V output at 20 V input |
| Diode circuit | Output response changes with polarity and added resistance |
| MOSFET width | Current rises from 0.563 mA to 5.62 mA as width increases from 10 to 100 µm |
| MOSFET output voltage | Maintains 2.5 V in the reported width comparison |
| Channel-length adjustment | Simulated current rises from 0.4 mA to 0.598 mA |

## Semiconductor design insight

The transistor sizing experiment demonstrates the relationship between device geometry and current. A tenfold increase in width yields approximately tenfold current scaling in the reported circuit, while the voltage remains constant.

```mermaid
flowchart TD
 A[MOSFET geometry] --> B[Width and length]
 B --> C[Drain current]
 C --> D[Operating point]
 D --> E[Circuit performance]
```

## Tools and technical skills

- Keysight Advanced Design System (ADS)
- Schematic-based circuit simulation
- DC sweep and operating-point analysis
- Resistive network and diode circuit behavior
- MOSFET model parameters and transistor sizing
- Comparison of theoretical and simulated electrical quantities

## Repository organization

Each assignment has its own technical documentation, explanatory diagram and selected reported results. Derived quantities are identified separately from recorded simulation values. This portfolio covers all four submitted ADS assignments in the source archive; the accompanying BJT teaching reference and original assessment documents are not redistributed. Diagrams are explanatory rather than original simulation captures.

## Author

Rouda Alawadhi — Computer Engineering, American University of Sharjah.
