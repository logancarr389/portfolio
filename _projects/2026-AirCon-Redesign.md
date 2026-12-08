---
layout: project
title: Automotive Air Conditioning System Redesign
description: An in depth thermodynamic analysis of converting a vehicle's air conditioning system from R-134a to R-1234yf while maintaining the same original cooling capacity. 
technologies:
  - Thermodynamics
  - Refrigeration Cycles
  - Engineering Analysis
  - Microsoft Excel
featured: true
image: /assets/images/ThermoPortfolioCover.jpeg
imagealt: This image shows an example diagram of a simple air conditioning system like the one I will analyze in this project.
---
## Project Objective

The goal of this project is to evaluate the conversion of an automobile's air conditioning system from the refrigerant R-134a to R-1234yf while holding the same cooling capacity and evaporator/condenser saturation temperatures. 

## Design Requirements

| Parameter | Specified Value |
| --- | --- |
| Evaporator cooling capacity | 6.50 kW |
| Evaporator temperature | 5°C |
| Condenser temperature | 50°C |
| Compressor inlet superheat | 0 K |
| Condenser outlet subcooling | 0 K |
| Compressor isentropic efficiency | 75% |
| Expansion valve | Isenthalpic |

### Assumptions

- Steady-state
- Negligible pressure changes in the heat exchangers and connections
- Saturated vapor enters compressor
- Saturated liquid leaves condenser
- Isenthalpic expansion through expansion valve
- Negligible changes in KE/PE
- All pressures used throughout this analysis are absolute

<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Part A: Determine the R-1234yf Operating Pressures

### From the R-1234yf saturated-temperature table, determine the evaporator pressure at 5°C.
![A1 Calculations]({{ site.baseurl }}/assets/images/A1.jpg)
###  Determine the condenser pressure at 50°C.
![A2 Calculations]({{ site.baseurl }}/assets/images/A2.jpg)
###  Calculate the compressor pressure ratio. Compare it with the R-134a pressure ratio.

![A3 Calculations]({{ site.baseurl }}/assets/images/A3.jpg)

Changing the refrigerant from R-134a to R-1234yf led to a decrease in the compressor pressure ratio of 4.10%, while maintaining the same evaporator and condenser temperatures.
<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Part B: Determine the Four Thermodynamic States

### State 1: Determine h<sub>1</sub>, s<sub>1</sub>, and v<sub>1</sub> for saturated R-1234yf vapor at 5°C.
![B1 Calculations]({{ site.baseurl }}/assets/images/B1.jpg)
### State 3: Determine h<sub>3</sub> for saturated R-1234yf liquid at 50°C.
![B2 Calculations]({{ site.baseurl }}/assets/images/B2.jpg)
### State 4: Apply the isenthalpic expansion-valve relation that h<sub>4</sub> = h<sub>3</sub>. Determine the quality x<sub>4</sub> at the evaporator pressure.

![B3 Calculations]({{ site.baseurl }}/assets/images/B3.jpg)

The refrigerant enters the evaporator as a saturated liquid-vapor mixture, with 39.59% of its mass as vapor and 60.41% as liquid.

### State 2s: At the condenser pressure, use s<sub>2s</sub> = s<sub>1</sub> to determine the isentropic compressor discharge enthalpy h<sub>2s</sub>. You may need to interpolate in the R-1234yf superheated-vapor table. Check whether this state is in the superheated region or inside the saturation dome.

![B4 Calculations]({{ site.baseurl }}/assets/images/B4.jpg)

This theoretical isentropic compressor discharge state for R-1234yf is within the saturation dome. So, I had to perform interpolation between the saturated-liquid and saturated-vapor properties was performed with vapor quality instead of the superheated-vapor table. 

### State 2: Use the specified compressor isentropic efficiency of 0.75 to determine the actual discharge enthalpy h<sub>2</sub>.

![B5 Calculations]({{ site.baseurl }}/assets/images/B5.jpg)

Even though the theoretical exit state lies within the saturation dome, the actual state is a superheated vapor because of the extra work input from compressor inefficiency.  

### R-1234yf Thermodynamic State Summary

| State | P (bar abs.) | Phase / Temperature | h (kJ/kg) | s (kJ/kg·K) | v (m³/kg) |
| --- | ---: | --- | ---: | ---: | ---: |
| 1 | 3.73075 | Sat. vapor, 5°C | 366.52 | 1.5987 | 0.048235 |
| 2s | 13.023 | Two-phase, x = 0.9722 | 388.59 | 1.5987 | — |
| 2 | 13.023 | Superheated vapor | 395.94 | — | — |
| 3 | 13.023 | Sat. liquid, 50°C | 269.85 | — | — |
| 4 | 3.73075 | Two-phase, x = 0.3959 | 269.85 | — | — |

*Dashes indicate properties not required for the cycle calculations.*

<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Part C: Calculate R-1234yf System Performance

### Refrigeration effect, q<sub>e</sub> = h<sub>1</sub> − h<sub>4</sub>.
![C1 Calculations]({{ site.baseurl }}/assets/images/C1.jpg)

### Required refrigerant mass flow rate, using Q̇<sub>e</sub> = 6.50 kW.
![C2 Calculations]({{ site.baseurl }}/assets/images/C2.jpg)

### Compressor power, Ẇ<sub>c</sub> = ṁ(h<sub>2</sub> − h<sub>1</sub>).
![C3 Calculations]({{ site.baseurl }}/assets/images/C3.jpg)

### Cooling COP, COP<sub>R</sub> = Q̇<sub>e</sub>/Ẇ<sub>c</sub>.
![C4 Calculations]({{ site.baseurl }}/assets/images/C4_corrected.jpg)

### Condenser heat-rejection rate, Q̇<sub>c</sub> = Q̇<sub>e</sub> + Ẇ<sub>c</sub>.
![C5 Calculations]({{ site.baseurl }}/assets/images/C5.jpg)

### Compressor inlet volumetric flow rate, V̇<sub>1</sub> = ṁv<sub>1</sub>.
![C6 Calculations]({{ site.baseurl }}/assets/images/C6_corrected.jpg)

<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Part D: Evaluate the Conversion

### How much does the required refrigerant mass flow rate change (in percent)?
![D1 Calculations]({{ site.baseurl }}/assets/images/D1.jpg)


This shows that more refrigerant must flow through the system in order to keep up the same cooling capacity as before. 

### How much does the compressor inlet volumetric flow rate change (in percent)?
![D2 Calculations]({{ site.baseurl }}/assets/images/D2.jpg)


Even though R-1234yf has a lower specefic volume at the inlet, the increase in required mass flow rate leads to an increase in the volumetric flow rate at the compressor inlet.

### If compressor speed and volumetric efficiency remain unchanged, what change in compressor displacement would be required to maintain the same cooling capacity?
![D3 Calculations]({{ site.baseurl }}/assets/images/D3.jpg)


In order to maintain the same cooling capacity without altering volumetric efficiency or compressor speed, there would have to be an increase in the compressor displacement of 14.58%. 

### How does compressor power change?
![D4 Calculations]({{ site.baseurl }}/assets/images/D4.jpg)


In order to maintain the same cooling capacity, the compressor will now require an increase in power of 10.52%. 

### How does the cooling COP change?
![D5 Calculations]({{ site.baseurl }}/assets/images/D5.jpg)


This indicates that the new system containing R-1234yf will require more energy in order to provide the same amount of cooling.

### How does the condenser heat-rejection requirement change?
![D6 Calculations]({{ site.baseurl }}/assets/images/D6.jpg)


This means that the condenser must reject an extra .188 kW of thermal energy, which is a 2.27% increase. 

### Which operating pressures change, and by how much?
![D7 Calculations]({{ site.baseurl }}/assets/images/D7.jpg)


The pressure at the evaporator increases by 2.89% while the pressure at the condenser decreases by 1.26%. This happens because of the differences in the saturation pressure-temperature relationships between the two refrigerants. 

### R-134a vs. R-1234yf Performance Comparison

| Parameter | R-134a | R-1234yf | Percent Change |
|---|---:|---:|---:|
| Cooling capacity (kW) | 6.50 | 6.50 | 0% |
| Evaporator temperature (°C) | 5 | 5 | — |
| Condenser temperature (°C) | 50 | 50 | — |
| Evaporator pressure (bar abs.) | 3.626 | 3.73075 | +2.89% |
| Condenser pressure (bar abs.) | 13.189 | 13.023 | −1.26% |
| Compressor pressure ratio | 3.64 | 3.491 | −4.10% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.18% |
| Refrigerant mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.65% |
| Compressor discharge enthalpy (kJ/kg) | 286.22 | 395.94 | — |
| Compressor power (kW) | 1.79 | 1.978 | +10.52% |
| Cooling COP | 3.63 | 3.285 | −9.49% |
| Condenser heat rejection (kW) | 8.29 | 8.478 | +2.27% |
| Compressor inlet volume flow (m³/h) | 10.19 | 11.676 | +14.58% |

### Why changing refrigerant may require changes to the compressor and expansion valve even when the cooling capacity and evaporator temperature are unchanged.
![D8 Calculations]({{ site.baseurl }}/assets/images/D8.jpg)


<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Engineering discussion of the changes required to convert the system

![ED Essay]({{ site.baseurl }}/assets/images/ED.jpg)

<hr style="border: none; border-top: 2px solid black; margin: 30px 0;">

## Sources

I used the following property tables for all of the above analysis. 

<iframe src="{{ site.baseurl }}/assets/RefrigerantTables.pdf" width="100%" height="500px"></iframe>

Here are the equations I used for the analysis. 

![Equation Summary]({{ site.baseurl }}/assets/images/ThermoEquations.png)