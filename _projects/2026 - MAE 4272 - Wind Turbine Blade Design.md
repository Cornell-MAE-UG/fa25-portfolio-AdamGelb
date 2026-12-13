---
layout: project
title: MAE4272 Wind Turbine Blade Design
description: Project
technologies: [Fusion 360, MATLAB, ANSYS]
image: /assets/images/Blade-airfoil.png
---

<br>

**Project overview:** 

The objective of this project was to design, fabricate, and experimentally evaluate a small-scale wind turbine blade to maximize shaft power at 1600 RPM and a freestream wind speed of 4 m/s. Design constraints included a maximum blade span of 6 inches, an axial clearance of less than 2 inches, compatibility with a standardized hub, and torque brake operating limits of 5 oz-in and 2 W. The intended operating environment followed a Weibull wind speed distribution with parameters k = 5 and c = 5 m/s.

**Design process:** 

Our design began with the results and power curves from Lab 4. The blades that performed the best were blades 6 and 7. However, trends between other blades proved to be important in determining our new design. The difference between blades 3 and 4 as well as 5 and 7 is that one had camber and the other was symmetric. The cambered blade performed better in both instances. The difference between blades 4 and 7 is that one had a twist and the other didn’t, with the twisted blade performing better. The other design consideration was the taper of the blade. Additionally, a longer blade performed better than a shorter one, as seen with the comparison of blades 2 and 7. With only one blade not tapered, it was difficult to get an accurate comparison, but the non tapered blade performed the best out of the 7 blades, making us lean to a design that was only slightly tapered, a mix between the blades in Lab 4. Our final design included a cambered airfoil, a twisted blade, and a tapered blade, but with a new way of calculating each throughout the blade.

Using our constraints in which the blade could not be longer than 6 inches, and the hub-trailing edge length could not be longer than 2 inches, we began to design the blade. Firstly, our airfoil was a NACA 4412, as a cambered airfoil performed better than a symmetric one in Lab 4. We chose not to alter the airfoil shape because this was the shape used in Lab 4, and it performed well at the speeds we were testing. Next, we determined the taper on the blade. We chose the blade to be 5.75 inches long, and to have a taper ratio of 60 percent, meaning that the tip was 40 percent smaller than the root. This was chosen as a compromise between the tapered and non tapered blades in Lab 4. It was a relatively arbitrary number, but it was chosen to reduce the weight of the blade while keeping enough mass to generate as much power as possible. Finally, we had to determine the pitch angle of the blade. We used the formula theta(r)=tan-1(V/Omega*r)-alpha, where V is the incoming wind speed of the wind tunnel, 4m/s, Omega is our target rotation rate of 1600RPM, or 167.55 rad/s, r is the location along the blade, and alpha is our angle of attack, chosen to be 6 degrees. The angle of attack was based on data from airfoiltools.com, as it is the angle where the highest CL/CD angle is achieved. In order to make the design, we split the blade into 20 sections along the span of the blade, and calculated the chord length, radial distance, and pitch angle for each. Importantly, for the pitch angle, the blade does not start at r=0, but rather r=1 inch due to the hub. This was put into an excel table, and then imported into fusion 360. The process of the design was the same as the Preliminary CAD Assignment, where the airfoil is imported, the trailing edge is closed, the airfoil is scaled by the chord length, then shifted left by the quarter chord, then pitched around the quarter chord, then translated to its location on the blade. The hub was then made and attached in the same manner as the Preliminary CAD Assignment. The final blade can be seen below. 

**Testing summary:** 

We assessed the design primarily using shaft power near the target operating condition of 4 m/s and 1600 RPM. We also evaluated the highest measured power at each tested wind speed and the corresponding rotational speed. Power vs. RPM curves allowed us to assess whether our intended operating speed was near the best performing measured condition and how performance changed away from the design wind speed. 

The fabricated rotor was tested in the wind tunnel at nominal wind speeds of 3, 4, and 5 m/s. Wind speed was measured using a Pitot-static tube connected to a pressure transducer, whose zero flow offset was recorded before testing. LabVIEW recorded wind speed, rotor RPM, and calibrated brake torque. At each nominal wind speed, we began with zero brake voltage and increased it in 0.5 V increments. We allowed the readings to settle before saving each operating point. Increasing brake load reduced rotor speed, allowing us to measure performance across a range of speeds. Testing ended when the rotor stopped or an equipment operating limit was approached.


**My contribution:** 

For this project my task was to design the blade in its entirety. I did the math behind the taper and pitch angle, created the excel to import into Fusion 360, and made the blade itself in Fusion. Below is the excel table I made for the blade, as well as photos from Fusion, and the final blade in the wind tunnel. 

**Figures:**  

**Excel Table**

<div class="table-scroll">
<table class="blade-table">
  <thead>
    <tr>
      <th>Station</th>
      <th>Chord (mm)</th>
      <th>Quarter-chord offset (mm)</th>
      <th>Pitch angle (&deg;)</th>
      <th>Spanwise position (mm)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>1</td><td>39.06492</td><td>9.76623</td><td>26.07</td><td>0</td></tr>
    <tr><td>2</td><td>38.24250</td><td>9.560625</td><td>21.54</td><td>7.68683</td></tr>
    <tr><td>3</td><td>37.42009</td><td>9.3550225</td><td>18.06</td><td>15.37367</td></tr>
    <tr><td>4</td><td>36.59767</td><td>9.1494175</td><td>15.32</td><td>23.06050</td></tr>
    <tr><td>5</td><td>35.77525</td><td>8.9438125</td><td>13.12</td><td>30.74733</td></tr>
    <tr><td>6</td><td>34.95282</td><td>8.738205</td><td>11.32</td><td>38.43425</td></tr>
    <tr><td>7</td><td>34.13040</td><td>8.532600</td><td>9.83</td><td>46.12109</td></tr>
    <tr><td>8</td><td>33.30798</td><td>8.326995</td><td>8.56</td><td>53.80792</td></tr>
    <tr><td>9</td><td>32.48557</td><td>8.1213925</td><td>7.48</td><td>61.49475</td></tr>
    <tr><td>10</td><td>31.66315</td><td>7.9157875</td><td>6.55</td><td>69.18158</td></tr>
    <tr><td>11</td><td>30.84073</td><td>7.7101825</td><td>5.73</td><td>76.86842</td></tr>
    <tr><td>12</td><td>30.01831</td><td>7.5045775</td><td>5.01</td><td>84.55525</td></tr>
    <tr><td>13</td><td>29.19589</td><td>7.2989725</td><td>4.38</td><td>92.24208</td></tr>
    <tr><td>14</td><td>28.37347</td><td>7.0933675</td><td>3.81</td><td>99.92891</td></tr>
    <tr><td>15</td><td>27.55106</td><td>6.887765</td><td>3.30</td><td>107.61575</td></tr>
    <tr><td>16</td><td>26.72863</td><td>6.6821575</td><td>2.85</td><td>115.30267</td></tr>
    <tr><td>17</td><td>25.90621</td><td>6.4765525</td><td>2.43</td><td>122.98950</td></tr>
    <tr><td>18</td><td>25.08379</td><td>6.2709475</td><td>2.05</td><td>130.67633</td></tr>
    <tr><td>19</td><td>24.26137</td><td>6.0653425</td><td>1.70</td><td>138.36317</td></tr>
    <tr><td>20</td><td>23.43895</td><td>5.8597375</td><td>1.39</td><td>146.05000</td></tr>
  </tbody>
</table>
</div>

<p><a href="{{ '/assets/files/blade_parameters_actual.csv' | relative_url }}" download>Download the Excel-compatible CSV table</a></p>

**CAD Screenshots**

<img src="{{ '/assets/images/Blade-airfoil.png' | relative_url }}" alt="Blade CAD View" style="max-width:100%;height:auto;border-radius:6px;">

<img src="{{ '/assets/images/Blade-length.png' | relative_url }}" alt="Blade CAD View" style="max-width:100%;height:auto;border-radius:6px;">

**Results**

<img src="{{ '/assets/images/Blade-power-curve.png' | relative_url }}" alt="Blade Power Curve" style="max-width:100%;height:auto;border-radius:6px;">
