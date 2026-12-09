---
layout: project
title: Bridge Design
description: The Ithaca community is planning to construct a lightweight pedestrian bridge across a narrow gorge. The bridge must support pedestrians safely while minimizing the amount of material used in its construction.
technologies:
  - Statics
  - Structural Analysis
  - Mechanical Design
featured: true 
image: /assets/images/BridgeImage.jpeg
imagealt: The image shows the Ausable Pedestrian Bridge, also called the new Walton Bridge, located in Essex County, NY. Similar to my proposed design, this bridge feaures a Warren truss. 
---
## Design Objective: 

The bridge needed to meet the following requirements while also minimizing the amount of material used. The geometry and loading must be symmetrical about the center line of the bridge. The design must be rigid. 

| Parameter | Design Specification |
| --- | --- |
| Bridge span | 12 m |
| Truss height | 2.0–3.0 m |
| Bridge width | 2.0 m |
| Maximum vertical load | 30 kN |
| Minimum factor of safety | 2.0 |
| Maximum allowable vertical deflection | 25 mm |
| Support conditions | Pin and roller |
| Structural configuration | Planar, pin-jointed truss |

## Executive summary: 

The goal of this project was to design a pedestrian bridge that was lightweight while maintaining the ability to span a gorge in Ithaca, New York while bearing load. After analysis, a Warren truss was selected for the bridge because of its simplicity, symmetry, and efficient use of members. The final design I settled on consists of two identical Warren trusses. Each truss contains 15 members that are each 3 meters in length. Each member is constructed from steel with hollow square cross sections.

I analyzed this configuration with a variety of methods. These included support reaction calculations, method-of-joints analysis, axial stress and buckling calculations, and the unit-load method for vertical deflection. I also evaluated a variety of cross section geometries, seeing if it was possible to reduce mass while still satisfying the structural requirements. This led to me reducing the initial 60 × 60 × 3 mm geometry to 40 × 40 × 3 mm.

The factor of safety of the final design was found to be 2.34. The center vertical deflection was approximately 1.97 mm. The total longitudinal truss mass was  313.69 kg. As compared with the initial design, this shows a 35.1% decrease in structural mass while still satisfying the structural requirements under the assumptions of the idealized planar truss model. 

## Initial Sketch and Proposed truss geometry: 
I selected a Warren truss because of its simplicity, symmetry, and efficiency. The Warren truss consists of a series of triangular configurations, providing sufficient structural stability while using relatively few members. This makes it good for reducing weight. 

This design consists of two identical trusses, seperated by a width of 2 meters. Each truss is 2.6 meteres tall. The bottom line of each truss is made up of 4 idential 3 meter panels. 

This was chosen as a practical starting point in order to analyze the truss and see if any changes should be made. 

![Proposed truss geometry]({{ site.baseurl }}/assets/images/ProposedGeometry.jpg)   

## Dimensioned engineering drawing:

![Dimensioned engineering drawing]({{ site.baseurl }}/assets/images/DED.jpg)   

## Free-body diagrams:
For analysis, I isolated one of the two trusses. Each truss bears half of the 30kN load, so 15 kN each. This is distributed evenly across the 12 meter span, with 1.25 kN/m. 

I treated the loading as concentrated loads at each of the bottom joints and the self weight is distributed between both member's endpoint joints. 

![Free body diagram]({{ site.baseurl }}/assets/images/FBDs2.png)   

## Complete member-force analysis:

I used the method of joints in order to determine the force in each member of the Warren truss. The calculations account for the pedestrian loading as well as the self weight of the truss. 

I operated under these conditions:

ΣFx = 0

ΣFy = 0 

Ay = 8.269 kN

By = 8.269 kN

Ax = 0 kN

![Complete member force analysis]({{ site.baseurl }}/assets/images/MOJ.jpg)  

This solves for all of the members of the truss. The largest compression force occurs at the top central member (9.578 kN), while the largest tensile force occurs in the two bottom central members (8.436 kN).

All top-chord members experience compression, while all bottom-chord members experience tension. The diagonal members alternate between tension and compression. 

| Member | Force (kN) | Classification |
| --- | ---: | --- |
| C1 | +3.633 | Tension |
| C2 | +8.436 | Tension |
| C3 | +8.436 | Tension |
| C4 | +3.633 | Tension |
| T1 | −7.176 | Compression |
| T2 | −9.578 | Compression |
| T3 | −7.176 | Compression |
| D1 | −7.265 | Compression |
| D2 | +7.087 | Tension |
| D3 | −2.520 | Compression |
| D4 | +2.284 | Tension |
| D5 | +2.284 | Tension |
| D6 | −2.520 | Compression |
| D7 | +7.087 | Tension |
| D8 | −7.265 | Compression |

## Material and cross-section selection justification with stress analysis:

Final truss design:
- n = 15 members 
- L = 3 meters 
- Cross section: 40 × 40 × 3 mm hollow square
- Material: steel 
- Maximum tensile force: 8.436 kN (C2 and C3)
- Maximum compressive force: 9.578 kN (T2)
- Minimum required factor of safety: 2.0

![Material and cross section selection]({{ site.baseurl }}/assets/images/MCSS1.jpg)   

![Material and cross section selection]({{ site.baseurl }}/assets/images/MCSS2.jpg)   

## Vertical deflection calculation:

I used the unit-load method in order to find the vertical deflection at the center joint B2. For this method, I used a hypothetical unit load directed downward at the middle of the truss rather than the actual distributed loading. 

Here is the calculation for one of the members:

![Vertical deflection calculation]({{ site.baseurl }}/assets/images/VDC.jpg)  

Repeating this for all of the members gave me this data table:

| Member | Nᵢ (kN) | nᵢ | δᵢ (mm) |
| --- | ---: | ---: | ---: |
| C1 | +3.633 | +0.288675 | 0.03543 |
| C2 | +8.436 | +0.866025 | 0.24683 |
| C3 | +8.436 | +0.866025 | 0.24683 |
| C4 | +3.633 | +0.288675 | 0.03543 |
| T1 | −7.176 | −0.577350 | 0.13997 |
| T2 | −9.578 | −1.154701 | 0.37365 |
| T3 | −7.176 | −0.577350 | 0.13997 |
| D1 | −7.265 | −0.577350 | 0.14171 |
| D2 | +7.087 | +0.577350 | 0.13824 |
| D3 | −2.520 | −0.577350 | 0.04916 |
| D4 | +2.284 | +0.577350 | 0.04454 |
| D5 | +2.284 | +0.577350 | 0.04454 |
| D6 | −2.520 | −0.577350 | 0.04916 |
| D7 | +7.087 | +0.577350 | 0.13824 |
| D8 | −7.265 | −0.577350 | 0.14171 |

The total deformation is the sum of all of these individual deformations:

δ = 1.96541 mm

This is less than the maximum allowable deformation of 25 mm, satisfying the design requirements.  

## Total structural mass calculation:

![Total structural mass calculation]({{ site.baseurl }}/assets/images/TSMC.jpg)   

## Comparison of design iterations:

We started with a baseline sizing that turned out to be oversized. Here is a table documenting the comparison of different cross sections:

| Design | Cross Section | Mass, Both Trusses | Min. FS | Center Deflection | Result |
| --- | --- | --- | --- | --- | --- |
| 1 | 60 × 60 × 3 mm | 483.25 kg | 8.09 | 1.34 mm | Pass |
| 2 | 50 × 50 × 3 mm | 398.47 kg | 4.65 | 1.59 mm | Pass |
| **3** | **40 × 40 × 3 mm** | **313.69 kg** | **2.34** | **1.97 mm** | **Pass** |
| 4 | 40 × 40 × 2 mm | 214.78 kg | 1.73 | 2.78 mm | Fail |

Option 3 had the lowest mass while still passing structural objectives. 

![Comparison of design iterations]({{ site.baseurl }}/assets/images/MRC.jpg)   

## Final design drawing and engineering recommendations:
Final Design Specifications:

| Feature | Final Selection |
| --- | --- |
| Truss configuration | Warren |
| Number of longitudinal trusses | 2 |
| Span | 12 m |
| Width | 2 m |
| Height | 2.6 m |
| Panels | 4 bottom-chord panels |
| Members per truss | 15 |
| Member Length (all) | 3 m |
| Material | Steel, assumed 250 MPa yield |
| Cross section | 40 × 40 × 3 mm SHS |
| Total longitudinal-truss mass | 313.69 kg |
| Minimum calculated FS | 2.34 |
| Center vertical deflection | 1.97 mm |

Final Design Drawing:
![Final Design Drawing]({{ site.baseurl }}/assets/images/FDD.jpg) 

This final Warren truss design was selected because it fulfilled all of the engineering requirements while allowing for a significant reduction in mass. The governing failure mode was identified as buckling of the top center member, and this is what limited further reduction of the member cross sectional area. Because of this, future designs could optimize further by using different cross sections for different members, depending on how much load each one is bearing. This could further reduce the structural mass while still satisfying structural requirements. 

Before construction, further analysis would be required that includes the elements left out by the simplified planar truss model. These elements include the pedestrian deck, transverse supports, lateral bracing, and connections.

As a whole, my proposed design provides an efficient and simple initial solution to the provided task that satisfies the structural requirements under an idealized model. However, it allows for further optimization and refinement. 

## AI Disclosure:
For this project I used artifical intelligence to answer questions about how to navigate the github codespace and how to format the website properly. For example, these questions included how to turn my data into the presentable tables above, how to insert an image into the codespace, and how to apply subscripts.
