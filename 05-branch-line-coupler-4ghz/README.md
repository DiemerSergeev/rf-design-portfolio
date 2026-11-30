# 4 GHz Branch-Line Coupler

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU). A 3 dB branch-line coupler was designed in Keysight ADS as an ideal transmission-line circuit, a microstrip layout and a lumped-element version.

## Task

| Parameter | Value |
|-----------|-------|
| Frequency | 4 GHz |
| Line impedances | 50 Ohm and 35.355 Ohm, 90 degrees |
| Microstrip widths | 1.092 mm (50 Ohm), 1.849 mm (35.355 Ohm) |
| Lumped version | C = 1.64083 pF, L = 1.4 nH and 1.96494 nH |

## Design flow

1. **Ideal circuit.** Ideal transmission lines gave equal power split and a 90 degree phase difference between the output ports.
2. **Microstrip.** Line widths were calculated for the substrate, the layout was drawn and simulated.
3. **Comparison.** Ideal and microstrip results were compared. The microstrip version shows a parasitic peak at high frequency from amplitude and phase imbalance.
4. **Lumped version.** Quarter-wave lines were replaced with L and C elements; the values needed empirical tuning to recover the response.

## Ideal circuit

![Ideal schematic](images/01-ideal-schematic.jpg)
![Ideal results](images/02-ideal-results.jpg)

## Microstrip

![Microstrip layout](images/03-microstrip-layout.jpg)
![Microstrip results](images/04-microstrip-results.jpg)
![Results comparison](images/05-results-comparison.jpg)

## Lumped version

![Lumped schematic](images/06-lumped-schematic.jpg)
![Lumped results](images/07-lumped-results.jpg)
