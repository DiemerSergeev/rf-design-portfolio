# Chebyshev Low-Pass Filter on Microstrip Lines

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU). A 5th-order Chebyshev low-pass filter was designed as a lumped prototype and converted to a microstrip stub filter in Keysight ADS.

## Task

| Parameter | Value |
|-----------|-------|
| Response | Chebyshev, 0.1 dB ripple, 5th order |
| Cutoff frequency | 1 GHz |
| Impedance | 50 Ohm |
| Prototype elements g1..g3 | 1.1468, 1.3712, 1.9750 |

## Design flow

1. **Lumped prototype.** Element values were scaled from the normalized g-values to 1 GHz and 50 Ohm and simulated (S21 about -0.1 dB at 1 GHz).
2. **Richards and Kuroda transformations.** The lumped circuit was converted to transmission-line stubs in eight steps.
3. **Microstrip model.** Stub widths and lengths were calculated for the substrate and simulated.
4. **Layout.** The filter layout was generated from the schematic.

## Prototype

![Lumped prototype](images/01-lumped-prototype.jpg)
![Lumped prototype results](images/02-lumped-prototype-results.jpg)

## Transformations and microstrip filter

![Stub circuit after transformations](images/03-stub-circuit-after-transformations.jpg)
![Microstrip schematic](images/04-microstrip-schematic.jpg)
![Filter layout](images/05-filter-layout.jpg)
