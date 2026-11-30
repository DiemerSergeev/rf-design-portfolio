# p-HEMT Amplifier: Matching and Stability

Practical works 2 and 3 of the course "Passive and Active Microwave Circuits" (SPbPU). An amplifier on an Avago/Broadcom ATF-54143 p-HEMT was designed in Keysight ADS in two steps: matching for maximum gain at 5 GHz, then stabilization and a complete amplifier at 2 GHz. Calculations were done in Mathcad.

## Task

| Parameter | Value |
|-----------|-------|
| Transistor | ATF-54143 p-HEMT, VDD = 3 V, IDS = 40 mA |
| Substrate | Rogers RO4350, H = 0.508 mm, copper 18 um, Er = 3.66 |
| Part A | Matching for maximum gain at 5 GHz |
| Part B | Stabilization and matching at 2 GHz |

## Part A. Matching at 5 GHz

1. **Simultaneous conjugate match.** From the transistor S-parameters at 5 GHz, U, K, Delta, the source and load reflection coefficients and the maximum gain were calculated.
2. **Three matching implementations.** Lumped L-sections, open-stub microstrip and short-stub microstrip networks were built and simulated.
3. **Comparison.** S-parameters of the three versions were compared with the calculated gain.

| Quantity | Value |
|----------|-------|
| K at 5 GHz | 1.065 |
| Calculated maximum gain | 13.0 dB |
| Simulated S21 at 5 GHz | about 13 dB |

## Part B. Stabilization at 2 GHz

1. **Stability analysis.** Source and load stability circles showed a conditionally stable transistor (K below 1 at 2 GHz without stabilization).
2. **Stabilization network.** A parallel capacitor and resistor in series with the transistor path, then low-frequency stabilization with 50 Ohm terminations, gave K above 1 over the band.
3. **Matching networks.** Source and load networks were calculated for the stabilized transistor; lumped L-sections and an alternative implementation were compared.
4. **Complete amplifier.** The full schematic was simulated for S-parameters and stability factors.

Results at 2 GHz:

| Quantity | Value |
|----------|-------|
| Calculated K / maximum gain (stabilized transistor) | 1.232 / 17.5 dB |
| Final amplifier S21 | 17.3 dB |
| Final amplifier S11 / S22 | -14.4 dB / -14.1 dB |
| Final amplifier S12 | -23.5 dB |
| Stability factor K / mu / mu' | 1.222 / 1.589 / 1.608 |

## Matching at 5 GHz

![Matching calculation](images/01-matching-calculation-5ghz.jpg)
![Lumped matching results](images/02-lumped-matching-results-5ghz.jpg)
![Comparison of matching versions](images/03-matching-comparison-5ghz.jpg)

## Stability and stabilization at 2 GHz

![Stability circles](images/04-stability-circles-transistor-2ghz.jpg)
![Stabilization network](images/05-stabilization-network.jpg)
![Stability factors after stabilization](images/06-stability-factors-stabilized.jpg)
![Low-frequency stabilization](images/07-low-frequency-stabilization.jpg)

## Complete amplifier

![Full amplifier schematic](images/08-full-amplifier-schematic.jpg)
![Amplifier S-parameters](images/09-amplifier-s-parameters.jpg)
![Amplifier stability factors](images/10-amplifier-stability-factors.jpg)
