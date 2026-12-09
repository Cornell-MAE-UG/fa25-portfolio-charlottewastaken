---
layout: project
title: Wrench Design
description: Torque wrench design, material selection, and finite element analysis for MAE 3270.
technologies: [Ansys, MATLAB, CAD, Granta]
---

<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-deformation.jpeg' | relative_url }}" alt="Ansys total deformation contour for the custom aluminum wrench." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Cover: Ansys total deformation of our wrench under a 600 in-lbf torque.</p>
</div>

## Introduction

For my Mechanics of Materials class (MAE 3270) at Cornell University, our team analyzed and redesigned a torque wrench to meet requirements for strength, crack resistance, fatigue life, and deflection. We evaluated an M42 steel baseline, selected Aluminum 7068-T6511 for our design, and compared analytical calculations with finite element results in Ansys.

My contribution focused on the **Ansys finite element analysis**, including the loading and support conditions, stress and deformation results, and comparison with the hand calculations.

**Team:** Ari Ben-Zvi, Laya Gopalakrishnan, Samuel Smiley, and Charlotte Tama. Samuel worked on calculations, Ari on CAD and MATLAB calculations, Laya on Granta and material selection, and I worked on Ansys.

**Course:** MAE 3270 — Mechanics of Materials. **Report date:** December 7, 2026.

### Table of Contents

1. [Design Constraints](#design-constraints)
2. [Baseline Design Analysis](#baseline-design-analysis)
3. [Material Selection and Geometry](#material-selection-and-geometry)
4. [Analysis and Calculations](#analysis-and-calculations)
5. [Baseline FEM Results](#baseline-fem-results)
6. [Our Design: CAD and FEM Setup](#our-design-cad-and-fem-setup)
7. [Our Design: FEM Results](#our-design-fem-results)
8. [Material Cost and Practical Considerations](#material-cost-and-practical-considerations)
9. [Reflection](#reflection)
10. [Full Report](#full-report)

## Design Constraints

The wrench needed to withstand fully reversed loading while remaining flexible enough to provide the required load-point displacement.

| Requirement | Target |
|---|---|
| Applied torque, T | ±600 in-lbf |
| Fatigue life | 100,000 cycles |
| Load-point deflection at 600 in-lbf | At least 1 in |
| Static safety factor, X₀ | At least 2 against yielding / brittle failure |
| Crack safety factor, Xₖ | At least 2 for a 0.04 in (approximately 1 mm) crack |
| Fatigue safety factor, Xₛ | At least 1.5 |

## Baseline Design Analysis

We first evaluated the assignment's M42 steel baseline using hand-calculation relationships automated in a MATLAB script. The report notes that this script was developed with assistance from ChatGPT.

| Baseline input | Value |
|---|---|
| Load distance, L | 16 in |
| Section width, b | 0.50 in |
| Section depth, h | 0.45 in |
| Young's modulus, E | 32 × 10⁶ psi |
| Poisson's ratio | 0.29 (recorded, but not used in the beam equations) |
| Static design strength | 370 ksi, using the assignment's tensile ultimate strength |
| Fracture toughness, K<sub>IC</sub> | 15 ksi√in |
| Fatigue strength at 100,000 cycles | 150 ksi at R = −1 |
| Crack depth and geometry factor | a = 0.04 in; Y = 1.12 |

The equivalent transverse force was 37.5 lbf. The section's second moment of area was 0.003797 in⁴ and its section modulus was 0.016875 in³. The calculations predicted a maximum nominal normal stress of **35.56 ksi**, a load-point deflection of **0.4214 in**, and a stress intensity of **14.1166 ksi√in**. Fully reversed loading gave a stress amplitude of 35.56 ksi and zero mean stress.

| Analytical requirement | Baseline result | Outcome |
|---|---|---|
| Static safety factor ≥ 2 | 10.4062 | Pass |
| Crack safety factor ≥ 2 | 1.0626 | Fail |
| Fatigue safety factor ≥ 1.5 | 4.2188 | Pass |
| Deflection ≥ 1 in | 0.4214 in | Fail |

The baseline therefore did not meet all four requirements. Its handle volume was 3.6000 in³, with an estimated handle weight of 1.0440 lb and raw material cost of $6.26. The report classified the material as recyclable, with acceptable fresh-water corrosion resistance and average machinability.

## Material Selection and Geometry

We selected **Aluminum 7068-T6511**. The material properties used in the report are summarized below.

| Property | Reported range or value |
|---|---|
| Young's modulus | 10.3–10.8 × 10⁶ psi |
| Yield strength | 94–110 ksi |
| Ultimate tensile strength | 99.1–116 ksi |
| Fracture toughness | 16.2–23.3 ksi√in |
| Fatigue strength at 100,000 cycles, R = −1 | 39.9–53.8 ksi |
| Density | 0.103 lb/in³ |
| Material price | $2.60–$2.90/lb ($5.73–$6.39/kg) |

For a usable handle, we considered widths and depths between 0.4 and 1 in. Keeping the dimensions relatively close would make the wrench easier to hold, while a wider base would provide more contact area for the applied hand force.

We chose a **20 in load distance**, which requires a 30 lbf force to generate 600 in-lbf of torque. This length also allows greater deflection and is comparable to a large shop wrench. Our final rectangular section was **b = 0.78 in** and **h = 0.48 in**.

For the analytical checks, we used the upper bound on Young's modulus (10.8 × 10⁶ psi) and lower bounds on yield strength (94 ksi), fracture toughness (16.2 ksi√in), and fatigue strength (39.9 ksi). These choices evaluate the design using conservative values within the reported property ranges.

## Analysis and Calculations

We modeled the handle as a rectangular cantilever with an equivalent transverse load P = T/L. The relationships below capture the calculations in the report, with Y = 1.12 as the crack geometry factor.

| Quantity | Relationship |
|---|---|
| Second moment of area | I = bh³/12 |
| Section modulus | I/(h/2) = bh²/6 |
| Maximum nominal bending stress | σ = 6T/(bh²) |
| Yield safety factor | X₀ = σ<sub>y</sub>/σ |
| Brittle failure check | Replace σ<sub>y</sub> with σ<sub>u</sub> |
| Stress intensity | K<sub>I</sub> = Yσ√(πa) |
| Crack safety factor | Xₖ = K<sub>IC</sub>/K<sub>I</sub> |
| Fully reversed fatigue safety factor | Xₛ = σ<sub>f,100000</sub>/σ |
| Load-point deflection | δ = PL³/(3EI) = 4TL²/(Ebh³) |

The strength checks establish a lower bound on bh², while the minimum deflection establishes an upper bound on bh³:

- Static: bh² ≥ 6TX₀/σ<sub>y</sub>.
- Crack resistance: bh² ≥ 6TYXₖ√(πa)/K<sub>IC</sub>.
- Fatigue: bh² ≥ 6TXₛ/σ<sub>f,100000</sub>.
- Deflection: bh³ ≤ 4TL²/(Eδ<sub>required</sub>).

| Section constraint | M42 baseline | Aluminum design |
|---|---|---|
| Minimum bh² for static strength | 0.019459 in³ | 0.076596 in³ |
| Minimum bh² for crack resistance | 0.190574 in³ | 0.176458 in³ |
| Minimum bh² for fatigue | 0.036000 in³ | 0.135338 in³ |
| Actual bh² | 0.101250 in³ | 0.179712 in³ |
| Maximum bh³ for deflection | 0.019200 in⁴ | 0.088889 in⁴ |
| Actual bh³ | 0.045563 in⁴ | 0.086262 in⁴ |

Crack resistance set the governing lower bound on bh². Our chosen 0.78 × 0.48 in section satisfied that bound and the upper bound on bh³. The analytical deflection was approximately **1.03 in**.

### MATLAB Results for Our Design

| Calculated quantity | Result |
|---|---|
| Equivalent transverse force | 30.0000 lbf |
| Second moment of area | 0.007188 in⁴ |
| Section modulus | 0.029952 in³ |
| Maximum nominal normal stress | 20.0321 ksi |
| Load-point deflection | 1.030455 in |
| Fatigue stress amplitude / mean stress | 20.0321 ksi / 0 |
| Stress intensity | 7.9533 ksi√in |
| Static safety factor | 4.6925 — pass |
| Crack safety factor | 2.0369 — pass |
| Fatigue safety factor | 1.9918 — pass |

The custom design passed all four analytical requirements. The static factor above uses the 94 ksi yield-strength input; the original MATLAB output labels the strength basis as “tensile ultimate strength,” although 94 ksi is the report's lower-bound yield strength.

## Baseline FEM Results

I used Ansys to evaluate the baseline geometry and compare the finite element results with the simplified beam calculations.

<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-force.jpeg' | relative_url }}" alt="Baseline wrench with an applied 37.5 lbf end force." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 1. Baseline loading: 37.5 lbf applied at the end of the 16 in load distance.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-stress.jpeg' | relative_url }}" alt="Normal stress contour over the full baseline wrench." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 2. Baseline normal stress from Ansys.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-stress-detail.png' | relative_url }}" alt="Close-up of the baseline drive showing localized normal stress." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 3. Stress concentration near the baseline drive and fixed support.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-deformation.jpeg' | relative_url }}" alt="Baseline total deformation contour showing a maximum of approximately 0.51 inches." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 4. Baseline total deformation.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-stress-probe.jpeg' | relative_url }}" alt="Selected lower edge used to probe baseline bending stress." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 5. Baseline lower-edge stress probe, away from the drive stress concentration.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/baseline-probe-results.png' | relative_url }}" alt="Ansys tabulated baseline lower-edge stress probe results." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 6. Baseline stress probe results.</p>
</div>

The FEM predicted a maximum normal stress of **133.6 ksi** and maximum total deflection of **0.51 in**. The maximum stress occurred near the fixed support at the drive, where the detailed geometry and boundary conditions introduced a local stress concentration.

Away from that region, the maximum normal stress along the lower surface was **32.49 ksi**, within approximately **8.6%** of the hand-calculated 35.56 ksi. This comparison distinguishes nominal handle bending from the local peak at the drive.

The FEM displacement was approximately 20% larger than the hand-calculated 0.42 in. The beam calculation assumes a fully fixed section at the drive location, while the FEM fixes the drive bit and allows the surrounding wrench geometry to deform. That additional flexibility helps explain the higher FEM displacement.

## Our Design: CAD and FEM Setup

The CAD model incorporated the 20 in load distance and 0.78 × 0.48 in handle section. The report's dimensioned views also show the drive geometry.

<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/cad-overview.jpeg' | relative_url }}" alt="Overall CAD view of the custom torque wrench." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 7. CAD model of our wrench.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/cad-dimensions.png' | relative_url }}" alt="Dimensioned wrench drawing showing the 20 inch load distance and 0.48 inch section depth." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 8. Dimensioned wrench profile; dimensions are in inches.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/cad-drive.jpeg' | relative_url }}" alt="CAD measurement view showing the custom wrench drive dimensions." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 9. Drive detail and dimensions.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/cad-width.jpeg' | relative_url }}" alt="CAD measurement view showing the 0.78 inch handle width." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 10. Handle width at the drive.</p>
</div>

### Boundary Conditions and Loading

I modeled the drive as a **Fixed Support** in Ansys. A **30 lbf force** was applied over the end face perpendicular to the wrench arm, producing the required 600 in-lbf torque over the 20 in load distance.

<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-support.jpeg' | relative_url }}" alt="Fixed support location on the custom wrench drive." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 11. Fixed support on the custom wrench.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-support-detail.jpeg' | relative_url }}" alt="Close-up of the constrained drive faces in Ansys." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 12. Detail of the drive&#x27;s fixed support boundary condition.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-force.jpeg' | relative_url }}" alt="Ansys force boundary condition showing a 30 lbf force at the handle end." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 13. Applied 30 lbf force perpendicular to the custom wrench arm.</p>
</div>

## Our Design: FEM Results

<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-stress.jpeg' | relative_url }}" alt="Normal stress contour for the aluminum wrench showing an 81.88 ksi local maximum." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 14. Full-wrench normal stress for our design.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-stress-probe.jpeg' | relative_url }}" alt="Lower edge of the aluminum wrench selected for a stress probe." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 15. Lower-edge stress probe for our design.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-probe-results.png' | relative_url }}" alt="Ansys tabulated lower-edge stress probe results for the custom wrench." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 16. Custom design stress probe results.</p>
</div>
<div style="max-width: 700px; margin: 1.5rem auto; text-align: center;">
  <img src="{{ '/assets/images/wrench-design/custom-deformation.jpeg' | relative_url }}" alt="Total deformation contour for the custom wrench showing a 1.51 inch maximum." style="width: 100%; height: auto; border-radius: 8px;">
  <p class="caption" style="font-size: 0.9rem; color: #666; margin-top: 0.5rem;">Figure 17. Total deformation of the custom design.</p>
</div>

The Ansys model predicted a **1.51 in maximum displacement** at the end of the wrench. This exceeds the 1.00 in minimum by approximately 51% and the hand-calculated deflection by approximately 46.5%.

The full-model maximum normal stress was **81.88 ksi**, concentrated near the transition out of the fixed support. This local peak was much higher than the nominal beam prediction, which does not include the detailed drive geometry. The report identifies the idealized zero-displacement support and potentially insufficient local mesh refinement as limitations in interpreting this peak.

Probing the lower edge away from the support and irregular drive geometry gave a maximum normal stress of **18.86 ksi**, approximately **5.8%** below the hand-calculated 20.03 ksi.

| Result | Baseline hand calculation | Baseline FEM | Custom hand calculation | Custom FEM |
|---|---|---|---|---|
| Nominal / lower-edge normal stress | 35.56 ksi | 32.49 ksi | 20.03 ksi | 18.86 ksi |
| Maximum normal stress anywhere in FEM model | — | 133.6 ksi | — | 81.88 ksi |
| Load-point / maximum end displacement | 0.42 in | 0.51 in | 1.03 in | 1.51 in |

The analytical design met the stated requirements, and the FEM results supported the nominal handle-stress and minimum-deflection calculations. The local drive stress remains a modeling and design issue to investigate; the lower-edge comparison alone does not establish that the entire wrench meets every failure criterion.

## Material Cost and Practical Considerations

| Custom handle estimate | Result |
|---|---|
| Volume | 7.4880 in³ |
| Weight | 0.7713 lb |
| Raw material cost | $2.24 |
| Recyclability | Yes |
| Fresh-water corrosion resistance | Acceptable |
| Machinability | Average |

These estimates apply to the handle material. A production cost estimate would also need to include labor, tooling, machining, and finishing.

## Reflection

### Preparing the Design for Manufacture

An ergonomic handle shape and less-sharp edges would improve comfort. For regular outdoor use, weather resistance or a protective treatment would also need consideration. Repeated use could introduce dings and local deformation, so these workplace conditions should inform safety factors and life-cycle evaluation.

### Additional Knowledge and Skills

The intended application—such as automotive or aerospace work—would affect access requirements, wrench dimensions, and material or shape choices. A wrench used beneath a car, for example, might need a smaller envelope. Manufacturing would require appropriate machining skills and a fuller estimate of labor and tool costs.

Although our calculations used conservative values within the reported aluminum property ranges, a manufactured design would benefit from further investigation of material variability and the conditions that produce the limiting properties.

### Engineering Resources and Continuous Learning

Experienced engineers, teammates, tool manuals, machining references, materials textbooks, and direct discussions of client needs are valuable sources for developing the required knowledge and skills.

Engineering problems and technologies continually change, making lifelong learning essential. Our team's reflection emphasized advanced study, learning from colleagues and supervisors, and keeping up with scientific and technological developments throughout our careers.

## Full Report

[Read the original project report (PDF)]({{ '/assets/wrench-design-report.pdf' | relative_url }}) for the complete submitted calculations, MATLAB output, and figures.
