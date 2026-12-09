---
layout: project
title: Truss Bridge Design
description: Design and optimization of a lightweight bridge undergoing pedestrian load for a statics and mechanics class.
technologies:
  - Engineering Design
  - Static Analysis
featured: false
image: /assets/images/initial-sketch.jpeg
imagealt: Illustration of a
---

## Design Objectives

The objective of this project is to design a lightweight pedestrian bridge that can support pedestrians safely, while minimizing the amount of material used in its construction. This requires satisfying the minimum factor of safety and the maximum allowable vertical deflection while under maximum load.

### Design Requirements

| Parameter | Design specification |
|---|---|
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

## Initial Sketches and Truss Geometry

Upon initial research, I chose to utilize a warren truss design due to its simple, repeating equilateral triangular geometry. I hoped that this simplicity and symmetricity would allow for equal distribution of the load while utilizing minimal amounts of material compared to other trusses which tend to have more members. Due to the design requirements, I chose each equilateral triangle of the truss to have a side length of 3m, making for a total of 7 equilateral triangles across the 12m span.

![Initial Warren truss sketch]({{ '/assets/images/initial-sketch.jpeg' | relative_url }})
## Free-Body Diagram and Support Reactions

Since we are only considering one half of the bridge at a time, the total pedestrian load can be divided into two, making the half we're considering only needing to carry 15kN/2 = 7.5kN of pedestrain load. This load is evenly distributed across the bridge, with a distribution of 15kN/12m = 1.25kN/m. From here, the equivalent loads at each connection point can be found by multiplying the distance by the distribution. Then, the reaction forces at each end can be found using sum of the moments and sum of the forces, resulting in Ay = 7.5kN, Ax = 0, and Ey = 7.5kN.

![Free body Diagram]({{ '/assets/images/fbd.jpeg' | relative_url }})
## Member Force Analysis

Using the method of joints, I determined the internal axial forces of each of the 15 members of the truss. Since the design is symmetric about its center, I only had to evaluate joints A, F, B, and G using the method of joints, then I could apply my results to their symmetric counterparts on the other half of the truss. Overall, I found the bottom members of the truss to all be in tension while the top members of the truss were all in compression. The maximum tensile force was in members BC and CD, with a magnitude of 7.578kN, while the maximum compressive force was in member GH, with a magnitude of 8.66kN. I will further analyze these force values to determine the required strength of my material and the required cross-section to maintain the required factor of safety and to not superceed the maximum allowed deflection.

## Material Selection

In comparing the yield strength to the density of different materials, I determined one of the best yield strengths per density to be 7075-T6 aluminum, with a yield strength of 500 MPa and density of 2800 kg/m^3. The relatively low density and relatively high yield strength make this material perfect for minimizing weight, while still meeting required safety constraints like the factor of safety and maximum deflection. This material does have some setbacks such as its relatively low Young's modulus, so the cross-section must be chosen carefully to prevent any failure to meet required safety levels.

## Cross-Section Selection and Stress Analysis

To determine the required cross-section area, firstly I chose to use a rectangular cross-section for simplicity. Then, I calculated the factor of maximum allowable stress by dividing my material's yield strength by the factor of safety, resuling in a maximum allowable stress of 250MPa. I then set that equal to the equation for stress, F/A, plugged in my maximum compressive and tensile forces for F then determined the minimum A for each case to prevent the allowable stress from exceeding 250MPa. I found this minimum A to be 34.64mm^2. I then took the square root of this value to find my base and height to be 5.89mm, which I then rounded to a 6mm length square cross-section. I then redid my calculations and found my stress to be 240.56 MPa, which is well under the maximum allowable stress of 250MPa. All in all, I found the minimum required length of my square cross-section to be 6mm, although this may need to be revised in future calculations, depending on further deflection and safety analysis.

## Factor of Safety and Vertical Deflection Analysis

I utilized the unit-load method to determine the vertical deflection at the midpoint of my truss. To do so, I applied a downward load at joint C, then I calculated the resulting virtual member forces using the method of joints. After that, I compared them to my actual member forces to find a vertical deflection of 60.76mm, which is far beyond my 25mm allowed vertical deflection. So, I had to reconsider my cross-section to better account for this excessive deflection. By rearranging the unit-load equation, I found the required cross-sectional area to be 87.5mm^2, and for the sake of simplicity, I chose to round my square lengths up to the nearest whole number in mm, resulting in lengths of 10mm, and a total cross-sectional area of 100mm^2, which should comfortably exceed the cross-sectional area requirements of both the deflection and factor of safety requirements. However, I wanted to verify this cross-section met those requirements, so I recalculated my factor of safety to be 5.774, which is far above the required minimum factor of safety of 2. This cross-sectional area also yields a midspan deflection of 21.875mm under max loading conditions, which is comfortably below the 25mm maximum allowable deflection.

## Total Structural Mass Calculation

Using the 7075-T6 aluminum's density, and the total volume of the bridge with my current cross-section, I found the total structural mass to be 25.2 kg, which is then distributed evenly across the bridge so that 12.6 kg of loading is on each truss/side of the bridge. This correlates to 123.606N of additional force on the truss, which is then spread evenly over the two reaction forces on each side of the bridge, with each being increased by 61.803N. Under these new conditions, the calculated factor of safety is 5.774, which is well above the required minimum factor of safety of 2, and the vertical midspan deflection is 21.875mm, which is below the maximum required deflection of 25mm. 

## Final Design and Engineering Recommendations

Overall, my bridge is composed of two identical trusses made entirely of 7075-T6 aluminum, each containing 7 equilateral triangles of length 3m for a total span of the required 12m length. Each member within these triangles has a square cross-section with side lengths of 10mm. This design yields a factor of safety of approximately 5.7, which is far above the required minimum factor of safety of 2. It also yields a vertical midspan deflcetion of 21.875mm, which is comfortably below the maximum allowed deflection of 25mm. While this design is an appropriate idealistic model that accounts for maximum deflection and minimum factor of safety to ensure the safety of the pedestrians, it largely overlooks any effects of weather, cost-effectiveness, and buckling, which could be detrimental to the design in real-world scenarios. Thus, I would recommend looking further into these possible shortcomings before implementing the design.

## AI Usage Documentation

Although I researched the unit-load method, I still wasn't entirely confident I was utilizing it correctly, so I consulted AI to help walk me through the process and ensure I did my calculations correctly for my vertical deflection analysis section. Specifically, I gave AI a screenshot of my calculations and raw data, asking if I calculated my deflection data correctly, to which it suggested a few revisions in my work. I thought these revisions through carefully and determined to implement them into my calculations, impacting my final values.