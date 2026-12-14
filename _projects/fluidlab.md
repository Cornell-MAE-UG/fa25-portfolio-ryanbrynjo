---
layout: project
title: "Wind Turbine Blade"
description: NA
technologies: [Blade Design, Technical Writing]
image: /assets/images/bladey.png
---

# Wind Turbine Blade Design

**MAE 4272 Fluids & Heat Transfer Lab · Cornell University · Fall 2026**
Team: Ryan Brynjolfson, Nathan Li, Zawad Dewan, Luis Esquivel

![Photo of Blade ]({{ "/assets/images/bladey.png" | relative_url }}){: .inline-image }

## Project Overview
Our team designed, 3D-printed and wind-tunnel tested the blades for a three-blade wind turbine rotor. The goal was to get as much power as possible at a fixed rotation rate, for wind modeled by a Weibull distribution (k = 5, c = 5 m/s). The blades had to fit in 6 in of length and 2 in of axial clearance, and stay under a 0.035 N·m brake torque limit and a 3,500 rpm safety limit. The torque limit set our design point: 5 m/s at a tip-speed ratio of 4.75 (1,276 rpm).

## Design Process
We chose a cambered NACA 4412 airfoil with a 10° design angle of attack. We picked that angle from published low-Reynolds-number airfoil trends, because XFOIL is unreliable at our Re ≈ 20,000. Schmitz optimum-rotor theory gave the twist (27° to −2.1°) and the chord taper (35 mm to 12.5 mm). A Python blade-element-momentum (BEM) model predicted 1.11 W of peak power (C<sub>P</sub> = 0.146). A worst-case beam analysis gave a structural safety factor of about 28.

## Testing & Results
We tested at 4, 4.5 and 5 m/s. At each speed we raised the brake torque in steps until stall and recorded torque, RPM and wind speed. From these we calculated power and power coefficient. The rotor met every safety constraint and produced 0.42 W at 5 m/s. Peak C<sub>P</sub> was 0.07 at a tip-speed ratio of about 7, half of what our model predicted. The data suggests our 10° design angle of attack was too high. A second version would design for about 7°.

![Photo of TSR ]({{ "/assets/images/tsr.png" | relative_url }}){: .inline-image }

## My Contribution
My main contribution was the structural analysis and design of the blades. I initially used basic beam theory to optimize the blades for efficiency while making sure to not sacrifice our safety factor; combining beam theory with the Schmitz equations provided the workflow to making coherent blades.