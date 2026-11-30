# Microstrip and Grounded CPW: EM Analysis

Practical work for the course "Passive and Active Microwave Circuits" (SPbPU). Transmission lines on a thin substrate were calculated with LineCalc and analyzed with Keysight ADS Momentum (EM), including the effect of via fences on a grounded coplanar waveguide (CPWG).

## Task

| Parameter | Value |
|-----------|-------|
| Substrate | Rogers RO4003, 8 mil, copper 0.7 mil |
| Microstrip widths | 14, 17 and 25 mil |
| 50 Ohm width (LineCalc) | 17.18 mil (Keff 2.735) |
| CPWG | 17 x 11 mil with a via fence |

## Design flow

1. **Substrate stackup** defined for EM simulation.
2. **LineCalc** gave the 50 Ohm microstrip width.
3. **Microstrip lines** of three widths were simulated and S-parameters compared.
4. **CPWG** was simulated with 5, 9 and 18 vias and without vias.

Result: without vias the current spreads over the ground plane and S21 shows many resonances; with the via fence the resonances are suppressed.

## Substrate and microstrip

![Substrate stackup](images/01-substrate-stackup.jpg)
![LineCalc 50 Ohm](images/02-linecalc-50ohm.jpg)
![Microstrip S-parameters](images/03-microstrip-s-parameters.jpg)

## CPWG with via fence

![CPWG with via fence](images/04-cpwg-with-via-fence.jpg)
![S-parameters with vias](images/05-cpwg-with-vias-s-parameters.jpg)
![Current density with vias](images/06-current-density-with-vias.jpg)

## CPWG without vias

![S-parameters without vias](images/07-cpwg-without-vias-s-parameters.jpg)
![Current density without vias](images/08-current-density-without-vias.jpg)
