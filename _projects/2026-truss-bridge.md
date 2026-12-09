---
layout: project
title: Pedestrian Truss Bridge Design
description: ENGRD 2020 Statics and Mechanics of Solids, lightweight aluminum truss design
technologies:
  - Statics
  - Method of joints
  - Euler buckling
  - Unit-load method
featured: true
image: /assets/images/truss-fig-1-5.png
imagealt: Hand-drawn free body diagram of the 12 m aluminum truss with self-weight joint loads, reactions, and member forces.
---

<script>
  window.MathJax = { tex: { inlineMath: [['\\(', '\\)']], displayMath: [['\\[', '\\]']] } };
</script>
<script async src="https://cdn.jsdelivr.net/npm/mathjax@3/es5/tex-mml-chtml.js"></script>

## 1.1 Truss Configuration and Member Forces

The bridge uses two identical trapezoid trusses, **12 m** long and **2 m** tall, so each truss carries half of the **30 kN** load. I added a V of diagonals in the middle panel so the truss is rigid and still symmetric. The distributed load is lumped at the bottom joints by tributary length, then joints A, B and F are solved with the method of joints. Joints G, D and E follow by symmetry.

![Handwritten truss configuration and member forces]({{ "/assets/images/truss-fig-1-1.png" | relative_url }})

*Figure 1.1: Load per truss, reactions, member lengths, joint loads, the full FBD with member forces, and the joint FBDs for A, B and F.*

## 1.2 Material and Cross-Section

Every member is a hollow round aluminum tube with wall thickness \\(t = D/20\\) (at least 1.5 mm). Each member has to pass a yield check, and members in compression also have to pass a buckling check, both with \\(FS \geq 2\\). Since every joint is a pin, each member's effective length equals its actual length.

![Handwritten material and cross-section setup]({{ "/assets/images/truss-fig-1-2.png" | relative_url }})

*Figure 1.2: Design choices, material properties, and the stress, buckling, tube property and self-weight formulas.*

**Round 1: size for the pedestrian load only.** Each group was sized as small as possible using the forces from 1.1. The bottom chord, verticals and V diagonals are in tension, so yield sets their size. The compression group (AF, EG, FG) is long, so buckling sets its size.

![Handwritten Round 1 sizing]({{ "/assets/images/truss-fig-1-3.png" | relative_url }})

*Figure 1.3: Round 1 sizing for the bottom chord, compression group, verticals and V diagonals.*

**Round 2: add self-weight.** The weight of each Round 1 tube is split evenly between its two end joints and added to the joint loads, which gives new reactions.

![Handwritten self-weight calculation]({{ "/assets/images/truss-fig-1-4.png" | relative_url }})

*Figure 1.4: Member weights, joint self-weights, new joint loads and new reactions.*

The truss is then re-solved with the same method of joints as before. The top joints F and G now carry load too.

![Handwritten FBD with self-weight]({{ "/assets/images/truss-fig-1-5.png" | relative_url }})

*Figure 1.5: FBD with self-weight included and the resulting member forces.*

The new forces are about 3% higher, which pushes the bottom chord and the compression group just below \\(FS = 2\\). Both are bumped up one size.

![Handwritten recheck of Round 1 sizes]({{ "/assets/images/truss-fig-1-6.png" | relative_url }})

*Figure 1.6: Round 1 sizes rechecked against the new forces.*

**Round 3: confirm.** Self-weight is recalculated with the bigger tubes and the truss is solved again. Every member passes and no size changes, so the design is final.

![Handwritten final sizes and mass]({{ "/assets/images/truss-fig-1-7.png" | relative_url }})

*Figure 1.7: Final self-weights, forces, factor of safety checks, and the final mass.*

## 1.3 Deflection

The midspan deflection is found with the unit-load (virtual work) method. A 1 N load is placed at midspan joint C, and the truss is solved for the force \\(f\\) in each member. Combining \\(f\\) with the real forces \\(F\\) from the final design gives the deflection at C:

\\[ \delta_C = \sum \frac{F f L}{A E} = 13.3 \text{ mm} \leq 25 \text{ mm} \\]

![Handwritten deflection by unit-load method]({{ "/assets/images/truss-fig-1-8.png" | relative_url }})

*Figure 1.8: Unit-load method, the solved unit-load FBD, and the deflection table and result.*

## 1.4 Design Iterations

The design went through three rounds of sizing, and each round used the forces from the round before it.

- **Round 1:** sized every member for the pedestrian load only, as small as possible while meeting \\(FS = 2\\). This came to 41.5 kg per truss.
- **Round 2:** added self-weight and re-solved the truss. The forces grew by about 3% (AF went from 11,180 N to 11,485 N). That pushed the bottom chord to \\(FS = 1.98\\) and left AF just short on buckling, so both were bumped up one size.
- **Round 3:** recalculated self-weight with the bigger tubes and solved again. Every member passed and no size changed.

| Group | Round 1 (D × t, mm) | Final (D × t, mm) |
|---|---|---|
| Bottom chord | 36 × 2.0 | 37 × 2.0 |
| AF, EG, FG | 79 × 4.0 | 80 × 4.0 |
| Verticals | 19 × 1.5 | 19 × 1.5 |
| V diagonals | 10 × 1.5 | 10 × 1.5 |
| Mass per truss | 41.5 kg | 42.2 kg |
| Lowest FS | 1.98 (fails) | 2.03 (passes) |

**What I learned:**

- Self-weight is only about 3% of the load, but it still mattered because Round 1 had no extra margin.
- The three long compression members (AF, EG, FG) are about 80% of the mass, and buckling sets their size.
- Deflection (13.3 mm vs. 25 mm) never came close to failing. Strength and buckling controlled every size.

## 1.5 Executive Summary and Recommendations

I designed a 12 m aluminum pedestrian bridge made of two identical trapezoid trusses, 2 m tall and spaced 2 m apart. Every member is a hollow round tube sized for a factor of safety of 2 against yield and buckling, with self-weight included. The final structure weighs **84.3 kg**.

| Requirement | Target | My design |
|---|---|---|
| Span | 12 m | 12 m |
| Truss height | 2.0 to 3.0 m | 2.0 m |
| Bridge width | 2.0 m | 2.0 m |
| Load | 30 kN | 15 kN per truss |
| Factor of safety | ≥ 2.0 | 2.03 minimum |
| Midspan deflection | ≤ 25 mm | 13.3 mm |
| Supports | Pin and roller | Pin at A, roller at E |
| Rigid and symmetric | Required | Built entirely from triangles, symmetric about midspan |
| Self-weight | Included | 42.2 kg per truss |

**Recommendations:**

- Round each tube up to the nearest standard stock size before building.
- Try a taller truss (2.5 to 3 m) to make the heavy compression members lighter.
