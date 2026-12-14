---
layout: project
title: Wind Turbine Blade Design
description: Designed, modeled, fabricated, and tested a custom small-scale wind turbine blade for MAE 4272.
technologies: 
  - CAD
  - MATLAB
  - Blade Element Momentum Modeling
  - Wind Tunnel Testing
  - Experimental Data Analysis
image: /assets/images/WindTurbineField.png
image_style: "width: 450px"
---

### Project Overview
As part of Cornell's MAE 4272 Fluids and Heat Transfer Laboratory, my team designed and tested a custom small-scale wind turbine blade. Our goal was to develop a blade that could produce strong aerodynamic performance while minimizing material use and satisfying geometric, manufacturing, and structural constraints. We used a cambered NACA 4412 airfoil with a tapered and twisted blade geometry so that different sections of the blade could operate effectively as rotational velocity changed from the root to the tip.

<div style="text-align: center; margin: 30px 0;">
  <img src="/assets/images/WindTurbineBlade.png"
       alt="CAD model of custom wind turbine blade"
       style="width: 70%; max-width: 700px;">
  <p><em>Final CAD model of the tapered and twisted wind turbine blade.</em></p>
</div>

### Design Process
Rather than selecting the blade geometry by hand, our team used a Blade Element Momentum model and MATLAB design sweep to evaluate thousands of possible blade configurations. We varied parameters including root and tip chord, blade twist, design angle of attack, and tip-speed ratio while checking structural and manufacturing constraints. The process included several iterations as we refined the search space and added strength and stiffness requirements. The final design used a 45 mm root chord tapering to 5.5 mm at the tip, with pitch decreasing from approximately 30° near the root to 1.5° at the tip. This allowed us to retain high predicted performance while significantly reducing blade material.

### Testing & Results
After fabrication, three identical blades were mounted to the test rotor and evaluated in a wind tunnel at several wind speeds. We varied the brake loading to measure rotor speed and torque, then calculated shaft power using P = Q*Omega. The experimental power curves showed that the RPM associated with the highest measured power increased with wind speed. At approximately 6.2 m/s, we measured a clear power peak of about 1.76 W near 2090 RPM, while the highest retained measured power was approximately 3.42 W at 2370 RPM and 7.1 m/s. Looking at the same data using tip-speed ratio also showed why designing around one fixed RPM is less useful than considering the relationship between blade speed and wind speed.

<div style="display: flex; flex-wrap: wrap; gap: 25px; justify-content: center; margin: 30px 0;">

  <div style="flex: 1 1 420px; max-width: 600px; text-align: center;">
    <img src="/assets/images/BladePower.png"
         alt="Wind turbine blade power versus RPM"
         style="width: 100%;">
    <p><em>Measured power curves across four wind-speed conditions.</em></p>
  </div>

  <div style="flex: 1 1 420px; max-width: 600px; text-align: center;">
    <img src="/assets/images/TipSpeed.png"
         alt="Wind turbine blade power versus tip-speed ratio"
         style="width: 100%;">
    <p><em>Measured power plotted against tip-speed ratio.</em></p>
  </div>

</div>

### My Contribution
My primary responsibility was developing the blade CAD geometry and converting the team's aerodynamic design parameters into a manufacturable 3D model. I translated the team's chord and twist distributions into the final manufacturable CAD geometry, constructing the tapered and twisted blade while ensuring that it satisfied the required hub interface and geometric constraints. I also contributed to experimental testing and MATLAB data analysis, including generating and interpreting the power, RPM, and tip speed ratio plots used to evaluate the final design.

This project gave me experience connecting aerodynamic modeling, mechanical design, rapid prototyping, and physical testing within one iterative engineering process.

[View Full Technical Report →](https://docs.google.com/document/d/1ArenswN41zqcQuZizwSwzyEFf4pJBC_eD3y8kXHoSX0/edit?tab=t.0)