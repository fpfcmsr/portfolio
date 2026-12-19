---
title: "Pipe Heat Transfer under Oscillation"
date: 2026-12-12
weight: 1
draft: false
summary: "Reproducing 'Numerical study of mixed and free convection heat transfer under ocean conditions' (Ding et al., 2023) with 3D transient ANSYS Fluent simulations of a rolling heated pipe."
homeImages:
  - cases14_vs_paper_avg.png
  - case4_cross_section_z2m.png
  - cases14_wall_T_ring_z2m.png
tags: ["ANSYS Fluent", "CFD", "Transient Analysis"]
---

## Problem

Ship-mounted reactors roll with the hull, so coolant in their heated channels feels extra inertial forces (tangential, centrifugal and Coriolis) on top of gravity. Ding et al. (2023) studied how this rolling changes heat transfer in a vertical, uniformly heated pipe. This project reproduces their land (steady) baseline and their rolling (transient) results in ANSYS Fluent.

The geometry is a smooth 11.9 mm diameter pipe with a 3 m heated length, carrying water at 15.7 MPa (NIST real-gas properties). The inlet has fixed velocity and temperature, the outlet is a pressure outlet, and the wall is no-slip with a constant heat flux. All results are sampled at $z = 2$ m, past the thermal entrance region.

![Boundary condition schematic](images/bc_schematic.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Domain and boundary conditions</i></div>
{{< /rawhtml >}}

| Case | Regime | G (kg/m²·s) | q (kW/m²) | Inlet T (°C) |
|---|---|---|---|---|
| 1 | Forced convection | 352 | 32 | 227 |
| 2 | Mixed convection | 153 | 15.5 | 277 |
| 3 | Mixed convection | 105 | 23.5 | 202 |
| 4 | Free convection | 70 | 50 | 150 |

## Approach

The flow is solved with URANS and the energy equation in Fluent 2026 R1. Ding et al. used the $v^2$-$f$ turbulence model, which Fluent does not offer, so this study uses **SST k-ω** instead. SST k-ω resolves the viscous sublayer directly and is stable in long transient runs, but it is known to be weaker in strongly buoyant flow.

Rolling is added as momentum source terms in the pipe's rotating frame, with the gravity vector tilting as the pipe rolls:

$$\mathbf{F} = -\rho\left(\boldsymbol{\beta}\times\mathbf{r} + \boldsymbol{\omega}\times(\boldsymbol{\omega}\times\mathbf{r}) + 2\boldsymbol{\omega}\times\mathbf{u}\right)$$

The three terms are the tangential (angular acceleration), centrifugal and Coriolis forces. The roll angle follows $\theta(t) = \theta_{max}\sin(2\pi t/T)$, with $T = 5$ s and $\theta_{max} = 15°$.

## Mesh Refinement

Three swept meshes (~200k, 400k and 800k cells) were compared for the two extreme cases, forced convection (Case 1) and free convection (Case 4).

![Swept 800k mesh](images/mesh_compare_inlet_wall.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>First 40 mm of the 800k-cell mesh</i></div>
{{< /rawhtml >}}

![Mesh convergence](images/mesh_study_nu_vs_cells.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Nusselt number at z = 2 m vs cell count</i></div>
{{< /rawhtml >}}

The Nusselt number changes by less than 1% between the 400k and 800k meshes. On every mesh the maximum wall $y^+$ stays below 0.4, so the viscous sublayer is resolved without wall functions. The 800k mesh was used for all results below.

| Mesh | Case 1 max y⁺ | Case 4 max y⁺ |
|---|---|---|
| 200k | 0.389 | 0.086 |
| 400k | 0.329 | 0.071 |
| 800k | 0.278 | 0.061 |

## Steady State

The steady (land) results were first checked against the Dittus-Boelter correlation. Forced convection (Case 1, Re ≈ 36,700) matches to within ~1%. As buoyancy grows, the results move away from the correlation: the mixed cases come out 7–17% below it, and free convection comes out ~30% above it. This is expected, because Dittus-Boelter is a forced-flow correlation and ignores buoyancy.

![Nu vs Re](images/nu_vs_Re.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Nusselt number vs Reynolds number, compared with Dittus-Boelter</i></div>
{{< /rawhtml >}}

For the buoyancy-affected cases, the radial profiles at $z = 2$ m were compared directly with Ding et al.'s $v^2$-$f$ results.

![Steady-state profiles vs Ding et al.](images/case34_radial_T_U_vs_reference.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Steady radial temperature and axial velocity at z = 2 m, SST k-ω vs Ding et al. (v<sup>2</sup>-f). Top: mixed convection (Case 3). Bottom: free convection (Case 4).</i></div>
{{< /rawhtml >}}

**Temperature.** Across the core ($r/R < 0.9$), the SST k-ω results fall within about 1 K of the reference in both cases. The two models differ only in the thin layer next to the wall, where the temperature rises steeply. For mixed convection, SST predicts a wall temperature about 7 K below the reference (523 K vs 530 K). For free convection, it predicts about 3 K above (558 K vs 555 K). The near-wall layer is where the two turbulence models are built most differently: $v^2$-$f$ uses an elliptic relaxation model designed to more closely capture how turbulence is damped close to a wall. 

- **Mixed convection (Case 3):** the near-wall peak matches the reference to within ~2%. The centreline velocity is ~5% low (0.110 vs 0.116 m/s).
- **Free convection (Case 4):** the peak is ~10% high (0.116 vs 0.106 m/s) and the centreline is ~15% low (0.059 vs 0.070 m/s). SST's peak is about twice its centreline velocity, compared with about 1.5 times in the reference.

## Transient Analysis: Rolling Motion

Once the steady baseline was validated, the forced (Case 1) and free (Case 4) convection cases were run under rolling. Results are taken from the third rolling period, after the start-up transient has died out.

**Nusselt number over one period**

![Nu over one rolling period vs Ding et al.](images/cases14_vs_paper_avg.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Circumferentially averaged Nu / Nu<sub>0</sub> over one rolling period, SST k-ω vs Ding et al.</i></div>
{{< /rawhtml >}}

The SST k-ω results track Ding et al. closely in both regimes. Under forced convection, Nu varies by only about ±2% around its steady value, because the strong through-flow and turbulence outweigh the rolling forces. Under free convection, Nu stays above its steady value for the whole period and is **~8% higher on average**, so rolling has a real effect at low Reynolds number.

**Migrating hot spot**

![Case 4 cross-section over one period](images/case4_cross_section_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Free convection: temperature and in-plane velocity at z = 2 m over one rolling period</i></div>
{{< /rawhtml >}}

In free convection, rolling sets up secondary vortices across the pipe that reverse direction each half-period. These vortices sweep hot fluid from the wall into a hot spot that switches between the two opposite sides of the pipe (Y+ and Y−). This matches the alternating vortices and hot spot that Ding et al. report.

![Wall temperature around the circumference](images/cases14_wall_T_ring_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Wall temperature around the circumference over one rolling period</i></div>
{{< /rawhtml >}}

The wall temperature around the circumference shows the size of the effect. Under forced convection, it moves only ~2 K from its steady value. Under free convection, sharp hot spots reach ~15 K above the steady value and switch sides as the pipe rolls.

**Profiles across the pipe**

The pipe rolls about the X axis, so gravity tilts back and forth along Y. Profiles along the two diameters therefore show different things:

- **Y diameter** (bottom wall to top wall): this line lies in the plane of rolling, where the sideways component of gravity acts.
- **X diameter** (side wall to side wall): this line lies along the roll axis, which gravity never tilts toward.

![Temperature across the Y diameter](images/cases14_T_diameter_Y_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Temperature across the Y diameter (in the rolling plane) over one rolling period</i></div>
{{< /rawhtml >}}

Along Y, rolling makes the temperature lopsided. Under forced convection, the core temperature hardly moves (within ~0.5 K). The heated layer near the wall gets thicker on one side and thinner on the other, and the two sides swap every half-period. Under free convection, the same effect is far stronger. At $t/T = 0$, hot fluid builds up against the bottom wall (Y−) and the heated layer reaches almost to the centreline. Half a period later, the same happens at the top wall (Y+). At those moments the wall on the hot side reaches ~300 °C, against 285 °C at steady state.

![Axial velocity across the Y diameter](images/cases14_U_diameter_Y_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Axial velocity across the Y diameter (in the rolling plane) over one rolling period</i></div>
{{< /rawhtml >}}

The velocity along Y follows the temperature. Under forced convection, the profile tilts by about ±10% near the walls, but the peak stays near 0.5 m/s. Under free convection, the steady M-shaped profile has two equal peaks near the walls (~0.115 m/s). Under rolling, it becomes one-sided. The peak on the hot side grows to 0.19–0.20 m/s, about 1.7 times the steady value, while the peak on the other side falls back. The fast jet always sits on the same side as the pool of hot fluid. Hot fluid is lighter, so buoyancy speeds it up the pipe. As a result, the jet and the hot spot move across the pipe together.

![Temperature across the X diameter](images/cases14_T_diameter_X_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Temperature across the X diameter (along the roll axis) over one rolling period</i></div>
{{< /rawhtml >}}

![Axial velocity across the X diameter](images/cases14_U_diameter_X_z2m.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Axial velocity across the X diameter (along the roll axis) over one rolling period</i></div>
{{< /rawhtml >}}

Along X, the profiles stay symmetric. In both cases the temperature barely changes. Under free convection, the near-wall layers become slightly thinner and the core warms by 1–2 K. The free-convection velocity still changes completely, though. The M shape disappears, and the profile alternates between a centre-peaked shape (~0.11 m/s at $t/T = 0$ and $0.5$) and a nearly flat one (~0.08 m/s at $t/T = 0.25$ and $0.75$). The centre-peaked moments happen when the pipe swings back through upright. These are also the moments when the cross-section plots above show the strongest in-plane vortices.

## Results

Rolling increases heat transfer in free convection. The secondary flow keeps moving hot fluid away from the wall and mixing it into the core, and the near-wall jets that form under steady conditions get broken up. Under forced convection, the axial flow is strong enough that the profiles barely shift from steady state.

- The 800k-cell mesh gives mesh-independent results (<1% change in Nu) with $y^+ < 0.4$ everywhere.
- The steady results match Dittus-Boelter for forced convection and Ding et al.'s $v^2$-$f$ profiles for mixed and free convection, even though a different turbulence model (SST k-ω) was used.
- Under rolling ($T = 5$ s, $\theta_{max} = 15°$), the normalized Nusselt number stays within ~10% of Ding et al. in both regimes.
- Rolling matters only when buoyancy dominates. Under forced convection Nu changes by about ±2%. Under free convection, Nu rises by ~8% on average, and a hot spot forms that switches between opposite sides of the pipe each half-period.
