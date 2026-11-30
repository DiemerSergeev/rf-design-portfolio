# Low-Pass Filter with Real SMD Components and EM Co-Simulation

Practical works 3 and 4 of the course "Passive and Active Microwave Circuits" (SPbPU). A Butterworth low-pass filter was moved from ideal elements to real components and a board layout, and simulated with EM models in Keysight ADS.

## Task

| Parameter | Value |
|-----------|-------|
| Filter | Butterworth, Pi-type, fc = 700 MHz |
| Inductors | 7.026 nH, 18.394 nH |
| Capacitors | 2.810 pF, 7.358 pF, 9.095 pF |

## Design flow

1. **Real inductor.** A Murata LQG15HN2N7B02 (2.7 nH, 0402) was analyzed for Q and self-resonance.
2. **Planar elements.** A planar spiral inductor and an interdigital capacitor (l = 4 mm, N = 4) were simulated with EM analysis.
3. **SMD library parts.** Ideal elements were replaced with manufacturer library models and land patterns.
4. **Layout.** Board layout with ground pour and vias.
5. **EM co-simulation.** The layout EM model was combined with the component models in one schematic.

Observation from the report: the EM model raised in-band attenuation near the cutoff, and out-of-band attenuation was lower than in the other models.

> Manufacturer component libraries are not included in this repository.

## Components and planar elements

![SMD pads](images/01-smd-pads.jpg)
![Planar spiral inductor](images/02-planar-spiral-inductor.jpg)
![Interdigital capacitor layout](images/03-interdigital-capacitor-layout.jpg)

## Filter with real components

![Filter with real SMD components](images/04-filter-with-real-smd-components.jpg)
![Filter results with SMD components](images/05-filter-smd-results.jpg)

## Layout and EM co-simulation

![Layout with ground pour](images/06-filter-layout-ground-pour.jpg)
![EM co-simulation schematic](images/07-em-cosimulation-schematic.jpg)
![EM co-simulation results](images/08-em-cosimulation-results.jpg)
