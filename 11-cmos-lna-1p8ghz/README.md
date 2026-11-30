# CMOS Low-Noise Amplifier at 1.8 GHz

Course project for "Design of Passive Microelectronic Microwave Devices" (SPbPU, semester 3). A low-noise amplifier (LNA) in 0.18 um CMOS was designed in Keysight ADS for minimum noise figure with input and output matching.

## Task

| Parameter | Value |
|-----------|-------|
| Frequency | 1.8 GHz |
| Technology | 0.18 um CMOS, supply 1.8 V |
| Goal | Minimum noise figure, matching at input and output |
| Topology | Cascode with inductive source degeneration (current feedback) |

## Design flow

1. **Bias point.** A gate bias sweep at 1.8 GHz found the voltage of minimum NFmin: 0.74 V.
2. **Transistor width.** The number of fingers was tuned (26 fingers) so that the real part of the optimum source impedance Sopt matches 50 Ohm.
3. **Source degeneration.** An inductor in the source creates current feedback; its value was tuned to match the real part of the input impedance to 50 Ohm.
4. **Input matching.** Series gate inductance moved S11 toward Sopt.
5. **Cascode and load.** A cascode transistor and an output load network were added; parameters were tuned empirically for input and output matching with an ideal bias source.
6. **Real bias.** The ideal bias source was replaced with a current-mirror circuit.
7. **Two matching targets compared.** Matching for minimum noise was compared with matching for maximum power transfer.

## Results at 1.8 GHz

| Matching target | NF | NFmin | S21 | S11 | S22 |
|-----------------|----|-------|-----|-----|-----|
| Minimum noise | 0.550 dB | 0.527 dB | 21.7 dB | magnitude 0.153 | magnitude 0.020 |
| Maximum power transfer | 0.566 dB | 0.517 dB | 22.7 dB | magnitude 0.007 | magnitude 0.007 |

Minimum noise and full input match cannot be reached together. Matching for power transfer gives about 1 dB more gain for 0.016 dB more noise figure, so the gain of the noise-optimal design is limited and the power-matched version is the better compromise here.

> The foundry design kit used in the course is not included in this repository, and schematics showing its device names are omitted.

## Bias for minimum noise

![NFmin versus gate bias](images/01-noise-minimum-vs-gate-bias.jpg)

## Matched for minimum noise

![Results, noise-matched](images/02-results-noise-matched.jpg)

## Matched for maximum power transfer

![Results, power-matched](images/03-results-power-matched.jpg)
