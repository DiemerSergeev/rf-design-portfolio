# 1 GHz Class B GaN Power Amplifier

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU, semester 3). A linear power amplifier for maximum output power was designed in Keysight ADS, from the bias point to a PCB layout verified with EM simulation.

## Task

| Parameter | Value |
|-----------|-------|
| Transistor | Wolfspeed (Cree) CG2H40010 GaN HEMT |
| Frequency | 1.0 GHz |
| Class | B |
| Substrate | Rogers RO4350, H = 0.338 mm, copper 18 um |

## Design flow

1. **Bias point.** Output and input I-V curves were simulated at Vds = 28 V. A gate bias of -2.8 V gives a drain current of about 100 mA.
2. **Stability.** A series gate resistor of 16 Ohm was found with stability circles to make the transistor stable before Load Pull.
3. **Load Pull.** Source and load impedances for maximum output power were found iteratively, with the compression point below 1 dB.
4. **Matching networks.** Input and output L-section networks with bias feed were calculated and built on microstrip lines.
5. **Real components.** Load Pull was repeated with microstrip lines, library models of real SMD components and bias feed inductors; the impedances shifted, so both matching networks were recalculated.
6. **PCB and EM simulation.** Pads for the real components were added according to the datasheet dimensions, the board layout was drawn, and the amplifier was simulated together with the EM model of the board.

## Results

Load Pull optimum: Zs = 19.1 - j14.9 Ohm, ZL = 26 + j6 Ohm, output power 40.6 dBm, gain 18.1 dB, power-added efficiency 60.6%.

Design stages compared (the amplifier is stable at every stage, mu and mu' above 1):

| Stage | Input power, dBm | Gain, dB | Output power, dBm |
|-------|------------------|----------|-------------------|
| Load Pull optimum | - | 18.14 | 40.64 |
| Ideal elements with L-section matching | 22.5 | 17.36 | 39.86 |
| Real microstrip lines | 22.5 | 17.09 | 39.59 |
| Real components and bias feed | 22.0 | 15.68 | 37.68 |
| Board with EM simulation | 18.0 | 16.54 | 34.54 |

Small-signal gain S21 of the final design is 17.8 dB at 1 GHz.

Noted in the report: the final design shows some input and output mismatch, which comes from the very short electrical length of the series line in the input matching network (the impedance is close to 50 Ohm for this line width).

## Bias point

Output I-V curves of the transistor (m3 marks Vds = 28 V, Vgs = -2.8 V, Ids = 0.104 A):

![I-V curves](images/01-transistor-iv-curves.jpg)

## Stability and Load Pull

Stability circles while tuning the gate resistor (16 Ohm):

![Gate resistor](images/02-gate-resistor-stability.jpg)

Load Pull setup and results (power-added efficiency and delivered power contours):

![Load Pull setup](images/03-load-pull-setup.jpg)
![Load Pull results](images/04-load-pull-results.jpg)

## Matching networks

Input and output matching on the Smith chart:

![Input matching](images/05-input-matching.jpg)
![Output matching](images/06-output-matching.jpg)

## Ideal elements

![Ideal amplifier](images/07-ideal-amplifier-schematic.jpg)
![Ideal amplifier results](images/08-ideal-amplifier-results.jpg)

## Real microstrip lines

Microstrip width and length synthesis (50 Ohm line: W = 0.719 mm, electrical length 48 degrees at 1 GHz for the 23.8 mm section):

![Microstrip synthesis](images/09-microstrip-synthesis.jpg)
![Microstrip amplifier](images/10-microstrip-amplifier-schematic.jpg)
![Microstrip amplifier results](images/11-microstrip-amplifier-results.jpg)

## Real components and bias feed

![Load Pull setup with real components](images/12-load-pull-real-components-setup.jpg)
![Load Pull results with real components](images/13-load-pull-real-components-results.jpg)
![Results with real components](images/14-real-components-results.jpg)

## PCB layout and EM simulation

Schematic with pads for real components and ports, board layout, and EM model view:

![PCB schematic](images/15-pcb-schematic.jpg)
![PCB layout](images/16-pcb-layout.jpg)
![EM view](images/17-pcb-em-view.jpg)

Final results with EM simulation (stability, S11 and S22 on the Smith chart, gain and output power versus input power, S21):

![Final results](images/18-final-results-with-em.jpg)
