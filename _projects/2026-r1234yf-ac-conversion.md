---
layout: project
title: Automotive A/C Conversion from R-134a to R-1234yf
description: MAE 2210 Thermodynamics, vapor-compression cycle analysis
technologies:
  - Thermodynamics
  - Refrigerant property tables
featured: true
image: /assets/images/r1234yf-comparison.png
imagealt: Bar chart of percent change from R-134a to R-1234yf. Mass flow +33.7%, inlet volume flow +14.6%, compressor power +10.5%, COP -9.5%, condenser heat +2.3%.
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

## Overview

A car air-conditioning system designed for R-134a has to be converted to R-1234yf, a refrigerant with a much lower global warming potential. The new system must give the same **6.50 kW** of cooling with the same evaporator temperature (5 °C) and condenser temperature (50 °C). I used R-1234yf property tables to find the four cycle states and then compared the new system's performance against the R-134a baseline.

**Assumptions:** steady state, no pressure losses, saturated vapor into the compressor, saturated liquid out of the condenser, isenthalpic expansion valve (\\(h_4 = h_3\\)), compressor isentropic efficiency \\(\eta_c = 0.75\\), negligible kinetic and potential energy changes.

## Part A: Operating pressures

From the R-1234yf saturated table (exact table values, no interpolation):

\\[ P_1 = P_4 = P_{sat}(5\,^\circ\text{C}) = 3.731 \text{ bar}, \qquad P_2 = P_3 = P_{sat}(50\,^\circ\text{C}) = 13.023 \text{ bar} \\]

\\[ r_p = \frac{P_2}{P_1} = \frac{13.023}{3.731} = 3.49 \quad \text{(vs. 3.64 for R-134a, about 4\% lower)} \\]

## Part B: The four states

| State | Description | P (bar) | h (kJ/kg) | Other |
|---|---|---|---|---|
| 1 | Saturated vapor, 5 °C | 3.731 | 366.52 | \\(s_1 = 1.5987\\) kJ/(kg·K), \\(v_1 = 0.048235\\) m³/kg |
| 2s | Isentropic discharge | 13.023 | 388.59 | \\(x_{2s} = 0.9722\\) (inside the dome) |
| 2 | Actual discharge | 13.023 | 395.94 | Superheated (\\(h_2 > h_g = 391.98\\)) |
| 3 | Saturated liquid, 50 °C | 13.023 | 269.85 | |
| 4 | After expansion valve | 3.731 | 269.85 | \\(x_4 = 0.396\\) |

The isentropic state lands inside the vapor dome because \\(s_{2s} = 1.5987 < s_g(50\,^\circ\text{C}) = 1.6092\\), so

\\[ x_{2s} = \frac{s_{2s} - s_f}{s_g - s_f} = 0.9722, \qquad h_{2s} = h_f + x_{2s}(h_g - h_f) = 388.59 \text{ kJ/kg} \\]

Using the compressor efficiency:

\\[ h_2 = h_1 + \frac{h_{2s} - h_1}{\eta_c} = 366.52 + \frac{388.59 - 366.52}{0.75} = 395.94 \text{ kJ/kg} \\]

## Part C: R-1234yf performance

\\[ q_e = h_1 - h_4 = 96.67 \text{ kJ/kg} \qquad \dot m = \frac{\dot Q_e}{q_e} = \frac{6.50}{96.67} = 0.06724 \text{ kg/s} \\]

\\[ \dot W_c = \dot m (h_2 - h_1) = 1.98 \text{ kW} \qquad COP_R = \frac{\dot Q_e}{\dot W_c} = 3.29 \\]

\\[ \dot Q_c = \dot Q_e + \dot W_c = 8.48 \text{ kW} \qquad \dot V_1 = \dot m v_1 = 0.003243 \text{ m}^3/\text{s} = 11.68 \text{ m}^3/\text{h} \\]

## Part D: Comparison

| Quantity | R-134a | R-1234yf | Change |
|---|---|---|---|
| Evaporator pressure (bar) | 3.626 | 3.731 | +2.9% |
| Condenser pressure (bar) | 13.189 | 13.023 | −1.3% |
| Pressure ratio | 3.64 | 3.49 | −4.0% |
| Refrigeration effect (kJ/kg) | 129.20 | 96.67 | −25.2% |
| Mass flow rate (kg/s) | 0.05031 | 0.06724 | +33.7% |
| Discharge enthalpy (kJ/kg) | 286.22 | 395.94 | n/a |
| Compressor power (kW) | 1.79 | 1.98 | +10.5% |
| Cooling COP | 3.63 | 3.29 | −9.5% |
| Condenser heat rejection (kW) | 8.29 | 8.48 | +2.3% |
| Inlet volume flow (m³/h) | 10.19 | 11.68 | +14.6% |

With the same compressor speed and volumetric efficiency, \\(\dot V_1 = \eta_v V_d N\\), so the required displacement ratio is

\\[ \frac{V_{d,yf}}{V_{d,134a}} = \frac{\dot V_{1,yf}}{\dot V_{1,134a}} = \frac{11.68}{10.19} = 1.146 \\]

meaning the compressor needs about **14.6% more displacement** (or speed).

## Discussion

Switching to R-1234yf drops the refrigeration effect by about 25%, so the system has to move 33.7% more mass and 14.6% more inlet volume to deliver the same 6.50 kW. The compressor therefore needs about 14.6% more displacement (or speed) and draws about 10.5% more power. The expansion valve has to pass more mass flow at a slightly smaller pressure drop, so its orifice size and superheat setting need to change. Same capacity and same temperatures do not mean the same hardware, because component sizing depends on refrigerant properties. R-1234yf is still chosen despite the roughly 9.5% COP penalty because its global warming potential is far lower.

## Handwritten work

![Handwritten Parts A and B: pressures, state properties, and compressor outlet]({{ "/assets/images/r1234yf-part-a-b.jpg" | relative_url }})

![Handwritten Part C: mass flow, power, COP, heat rejection, volume flow]({{ "/assets/images/r1234yf-part-c.jpg" | relative_url }})

![Handwritten Part D: percent changes and discussion]({{ "/assets/images/r1234yf-part-d.jpg" | relative_url }})
