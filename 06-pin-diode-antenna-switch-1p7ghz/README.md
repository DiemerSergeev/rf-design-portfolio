# PIN-Diode Antenna Switch at 1.7 GHz

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU). An antenna switch on PIN diodes was designed in Keysight ADS, laid out on a board and checked with EM simulation.

## Task

| Parameter | Value |
|-----------|-------|
| Center frequency | 1.7 GHz |
| Switching element | PIN diode, SC-70 package |
| Control | DC current into the control port selects the signal path (S21 or S31) |

## Design flow

1. **Circuit.** Switch schematic with bias network and DC blocking.
2. **Layout.** The board was drawn with the SC-70 diode footprint.
3. **EM model.** The layout was simulated with EM analysis and the results compared with the circuit simulation; the two are close.

## Schematic and layout

![Switch schematic](images/01-switch-schematic.jpg)
![Layout after EM](images/02-layout-after-em.jpg)

## Simulation results

![Results 1](images/03-results-1.jpg)
![Results 2](images/04-results-2.jpg)
![Results 3](images/05-results-3.jpg)
![Results 4](images/06-results-4.jpg)
