# Impedance Matching at 8 GHz

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU). One complex load was matched with five different networks in Keysight ADS, and the bandwidth of the solutions was compared.

## Task

| Parameter | Value |
|-----------|-------|
| Frequency | 8 GHz |
| Source impedance | 15 - j15 Ohm |
| Load impedance | 75 + j75 Ohm |
| Loaded Q | 10 |

## Networks and calculated values

| Network | Values |
|---------|--------|
| L-section | L = 1.194 nH, C = 530.5 fF |
| Pi-section | L = 610.1 pH, C = 1.276 pF and 1.039 pF |
| Line transformer | Z = 47.434 Ohm, E = 128.329 degrees |
| Single stub | E = 81.898 and 37.974 degrees |
| Double stub | E = 36.103, 72.195 and 67.264 degrees |

Bandwidth comparison: the L-section and the line transformer are the widest; differences between the networks are small.

## Lumped networks

![L-section](images/01-l-section.jpg)
![Pi-section](images/02-pi-section.jpg)

## Transmission-line networks

![Impedance transformer](images/03-impedance-transformer.jpg)
![Single stub](images/04-single-stub.jpg)
![Double stub](images/05-double-stub.jpg)

## Comparison

![Bandwidth comparison](images/06-comparison.jpg)
