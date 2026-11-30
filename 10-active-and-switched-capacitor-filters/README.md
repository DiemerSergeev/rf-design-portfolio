# Active and Switched-Capacitor Filters

Course project for "Design of Microelectronic Frequency-Selective Devices" (SPbPU, semester 3). A low-pass and a band-pass filter were synthesized and simulated in Keysight ADS, moving from passive RLC prototypes to active RC (ARC) and switched-capacitor (SC) implementations. The frequencies are in the kHz range; the synthesis methods (approximation choice, prototype transformations, element scaling, cascade design) are the same as for filters at higher frequencies.

## Task

| Filter | Requirements |
|--------|--------------|
| Low-pass | Passband to 20 kHz, ripple up to 0.1 dB, attenuation of at least 30 dB from 26 kHz |
| Band-pass (cascade) | Center 14 kHz, bandwidth 1.4 kHz, ripple up to 0.2 dB, attenuation of at least 30 dB at 2.3 kHz offset from the center |

## Design flow

1. **Approximation choice.** The filter order was estimated from reference charts for Butterworth, Chebyshev and Cauer (elliptic) responses; prototypes were taken from a filter design handbook.
2. **RLC prototypes.** Normalized values were scaled to the target frequency and impedance and simulated. The Butterworth filter cannot meet the requirement within the tabulated orders. The 9th-order Chebyshev and 5th-order Cauer prototypes meet it.
3. **ARC filters.** Inductors were replaced with op-amp circuits (operational simulation method) for the Chebyshev and Cauer prototypes.
4. **SC filter.** The Chebyshev prototype was converted to switched capacitors with clock phases and a multitone input signal.
5. **Band-pass filter.** A low-pass prototype was converted with a reactance transformation, then realized as a cascade of second-order sections from the poles of the transfer function. Frequency and Q deviations of each section were calculated.

## Results

| Implementation | Attenuation at 26 kHz | Passband ripple |
|----------------|----------------------|-----------------|
| Chebyshev RLC (9th order) | 36.7 dB | 0.1 dB |
| Cauer RLC (5th order) | 33.2 dB | 0.1 dB |
| Chebyshev ARC | about 36.7 dB | within the same limit |
| Cauer ARC | about 33.2 dB | within the same limit |
| Chebyshev SC | about 36.8 dB | slightly larger than the RLC version |

Passing to ARC kept the characteristics; the SC version reduced attenuation slightly and increased ripple but still met the requirement.

Band-pass filter: the direct low-pass-prototype version has 39.5 dB attenuation at 16.3 kHz but ripple of 0.32 dB at the band edge, above the limit. The cascade version has 39.7 dB at 16.3 kHz, 45.2 dB at 11.7 kHz and ripple within 0.2 dB.

## Low-pass: Butterworth (does not meet the requirement)

![Butterworth RLC schematic](images/01-butterworth-rlc-schematic.jpg)
![Butterworth results](images/02-butterworth-results.jpg)

## Low-pass: Chebyshev and Cauer RLC prototypes

![Chebyshev RLC schematic](images/03-chebyshev-rlc-schematic.jpg)
![Chebyshev RLC results](images/04-chebyshev-rlc-results.jpg)
![Cauer RLC schematic](images/05-cauer-rlc-schematic.jpg)
![Cauer RLC results](images/06-cauer-rlc-results.jpg)

## Active RC filters

![Chebyshev ARC schematic](images/07-chebyshev-arc-schematic.jpg)
![Chebyshev ARC results](images/08-chebyshev-arc-results.jpg)
![Cauer ARC schematic](images/09-cauer-arc-schematic.jpg)
![Cauer ARC results](images/10-cauer-arc-results.jpg)

## Switched-capacitor filter

![Chebyshev SC schematic](images/11-chebyshev-sc-schematic.jpg)
![Chebyshev SC results](images/12-chebyshev-sc-results.jpg)

## Band-pass filter

![Low-pass prototype transformed to band-pass](images/13-bandpass-lowpass-prototype.jpg)
![Band-pass prototype results](images/14-bandpass-prototype-results.jpg)
![Cascade band-pass schematic](images/15-cascade-bandpass-schematic.jpg)
![Cascade band-pass results](images/16-cascade-bandpass-results.jpg)
![Responses of the individual stages](images/17-cascade-stage-responses.jpg)
