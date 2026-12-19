---
title: "Torsion of a Hexagonal Shaft"
date: 2026-05-12
weight: 7
draft: false
summary: "Custom finite-difference solver for Prandtl's stress function verifies hexagonal-shaft torsion constants"
homeImages:
  - phi_tau_fields.png
  - convergence_K_vs_N.png
tags: ["Solid Mechanics", "Finite Difference", "Python"]
---

## Problem

Torsion of a prismatic bar is governed by Prandtl's stress function $\phi(x, y)$, which satisfies a Poisson equation over the cross-section with $\phi = 0$ on the perimeter:

$$\nabla^2 \phi = \frac{\partial^2 \phi}{\partial x^2} + \frac{\partial^2 \phi}{\partial y^2} = -2G\theta$$

where $G$ is the shear modulus and $\theta$ the twist per unit length. Torque and shear stress follow from the solution:

$$T = 2 \iint_A \phi \, dA, \qquad \boldsymbol{\tau} = \nabla \phi \;\Rightarrow\; \tau = \sqrt{\left(\frac{\partial \phi}{\partial x}\right)^2 + \left(\frac{\partial \phi}{\partial y}\right)^2}$$

Given a regular hexagon of height $a$ (distance between opposite faces), with $\phi = 0$ on the perimeter, we verify the maximum shear stress relation

$$\tau_{\max} = \frac{5.7\, T}{a^3} \quad\Longleftrightarrow\quad K \equiv \frac{\tau_{\max}\, a^3}{T} = 5.7,$$

together with the twist relation $\theta = 8.8\, T / (a^4 G)$.

## Approach

**The closed form fails.** The product of the six linear factors that vanish on each face of the hexagon,

$$\phi = (y - \tfrac{a}{2})(y + \tfrac{a}{2})(y - a - \sqrt{3}x)(y + a - \sqrt{3}x)(y - a + \sqrt{3}x)(y + a + \sqrt{3}x)$$

satisfies the boundary condition by construction, but returns a non-constant Laplacian ($6a^4 - 36a^2x^2 - 36a^2y^2 + 18x^4 + 36x^2y^2 + 18y^4$), so no polynomial assembled from the face factors solves the Poisson equation. $\phi$ has to be computed numerically.

![The six face lines of the product trial](images/face_lines.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Each dashed line is the zero set of one factor; the product vanishes on the hexagon perimeter (solid), but its Laplacian is not constant.</i></div>
{{< /rawhtml >}}

**Finite differences.** Setting $a = 1$ (side length $1/\sqrt{3}$), the hexagon is inscribed in a square $N \times N$ grid. Every grid point inside the hexagon is an unknown; points outside the perimeter are dropped from the system, which enforces $\phi = 0$ on the discrete boundary.

![Discrete mask at N = 64](images/discrete_mask.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>FDM grid points with hexagon overlay. Due to geometry constraints, the discrete perimeter is jagged with a staircase gap between dots and the smooth edge</i></div>
{{< /rawhtml >}}

Each unknown gets a five-point stencil,

$$\frac{\phi_{i+1,j} + \phi_{i-1,j} + \phi_{i,j+1} + \phi_{i,j-1} - 4\phi_{i,j}}{h^2} = -1,$$

producing a sparse linear system solved with SciPy's sparse direct solver. The torque is accumulated as

$$T \approx 2 \sum_{i,j} \phi_{i,j}\, h^2,$$

and the shear stress from the centered difference

$$\tau_{i,j} = \sqrt{\left(\frac{\phi_{i+1,j} - \phi_{i-1,j}}{2h}\right)^2 + \left(\frac{\phi_{i,j+1} - \phi_{i,j-1}}{2h}\right)^2},$$

whose maximum lies on the perimeter.

## Convergence

![Convergence of K with grid refinement](images/convergence_K_vs_N.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>K = tau_max a^3 / T vs grid size, against the theoretical 5.7</i></div>
{{< /rawhtml >}}

| N | Unknowns | T | K = tau_max a³/T | vs 5.7 | theta coeff (a⁴G/T) | vs 8.8 |
|---|---|---|---|---|---|---|
| 80 | 2,932 | 0.0602 | 5.310 | −6.8% | 8.312 | −5.5% |
| 160 | 11,972 | 0.0595 | 5.560 | −2.5% | 8.406 | −4.5% |
| 320 | 48,092 | 0.0585 | 5.721 | +0.4% | 8.554 | −2.8% |
| 640 | 192,768 | 0.0580 | 5.811 | +2.0% | 8.627 | −2.0% |
| 1280 | 771,876 | 0.0577 | 5.842 | +2.5% | 8.665 | −1.5% |

K rises from 5.31, crosses the target near $N = 320$, and then settles a few percent above it, while the twist coefficient climbs monotonically toward 8.8. The few percent left in K is due to boundary discretization: the slanted faces are represented by a staircase on the grid, approximating but not exactly representing the boundary. 

## Solution Fields

![Stress function and shear stress fields](images/phi_tau_fields.png)
{{< rawhtml >}}
<div style="text-align:center;font-size:0.85em"><i>Prandtl stress function (left) and shear stress magnitude (right) at N = 1280</i></div>
{{< /rawhtml >}}

$\phi$ is a smooth dome that peaks at the center and falls to zero on the perimeter. The shear stress validates the expected results: $\tau = |\nabla \phi|$ vanishes at the center and at the corners, and peaks at the midpoints of the faces, where the boundary is inscibed by its largest inner circle. The maximum stress (0.337 in normalized units) sits on the face midpoints, giving $K = 5.84$.

## Results

A finite-difference discretization of Prandtl's stress function reproduces known constants for the hexagonal shaft to within a few percent.

- The product-of-faces trial satisfies $\phi = 0$ on the boundary but has a non-constant Laplacian, so the stress function must be solved numerically.
- The finite-difference solve converges: at $N = 1280$ (772k unknowns), $K = 5.84$ and the twist coefficient is 8.66, within 2.5% and 1.5% of the target values 5.7 and 8.8.
- The residual error is the staircase approximation of the slanted faces: $\tau_{\max}$ is sampled on the jagged discrete perimeter, a close but not exact approximation of the boundary.