# Voltage-Regulator

Voltage regulator w/ and w/o current limit, illustrated with calculations and simulations, using Qspice.

## Circuit Specifications

* Vin = 12V +/- 1.2V (dV = 10%)
* Vout = 5V
* Iout max = 2A / Rload = 2.5R / Pout = 10W
* Iout min = 0.1A / Rload = 50 / Pout = 0.5W
* Iout trip = 2.5A / Rload = 2R / Pout = 12.5W

## Components

* OpAmp = TL07x
* Vref = TL431 (2.5V)
* PMOS = IRF9540NPbF

## Simulation

Qspice simulations and results.

### W/o current protection

![Results](Img/results.png)