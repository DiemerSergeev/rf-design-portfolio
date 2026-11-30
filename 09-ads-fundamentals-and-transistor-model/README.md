# ADS Fundamentals and Transistor Equivalent-Circuit Model

Early practical works for the course "Passive and Active Microwave Circuits" (SPbPU). They cover the basic Keysight ADS analyses on a behavioral amplifier model and an equivalent-circuit model of the ATF-54143 transistor.

## Part A. Behavioral amplifier model

- AC, DC, Harmonic Balance, S-parameter and transient simulations of one amplifier model.
- Noise analysis: with NFmin = 3 dB, Rn = 50 Ohm and Gamma_opt = 0.5 - j0.5, the noise figure with a 50 Ohm source is 4.464 dB; the optimum source impedance Ropt = 50 - j100 Ohm was confirmed by simulation.

## Part B. ATF-54143 equivalent circuit

- Equivalent circuit built for the transistor and its I-V curves simulated.
- S-parameters of the model compared with the manufacturer s2p data, which covers a limited frequency range.

## Behavioral model

![Amplifier model and AC setup](images/01-amplifier-model-ac-setup.jpg)
![Harmonic Balance and S-parameters](images/02-harmonic-balance-and-s-parameters.jpg)
![Noise and optimum source impedance](images/03-noise-and-optimum-source-impedance.jpg)
![Transient and spectrum](images/04-transient-and-spectrum.jpg)

## Transistor model

![Equivalent circuit](images/05-transistor-equivalent-circuit.jpg)
![I-V curves](images/06-transistor-iv-curves.jpg)
![Model vs datasheet S-parameters](images/07-model-vs-datasheet-s-parameters.jpg)
