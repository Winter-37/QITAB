---
id: periodic-boundary-conditions-and-cutoffs
title: Periodic boundary conditions and cutoffs - images and the minimum-image convention, spherical cutoffs, truncated, shifted and force-shifted potentials, and long-range (tail) corrections for Lennard-Jones
summary: A simulation box of a few thousand atoms would be mostly surface. Periodic boundary conditions surround it by translated copies, so that every atom sits in bulk; the price is an artificial periodicity on the scale of the box. With a cutoff no larger than half the box, each pair interacts through its nearest image only, found by the minimum-image formula r − L·round(r/L). Truncating the potential at r_c makes the energy jump whenever a pair crosses the cutoff; shifting the potential removes the jump, and shifting the force as well removes the force discontinuity. The neglected interactions beyond r_c are added as tail corrections that assume g(r) = 1, which for Lennard-Jones gives closed formulas. Worked examples: minimum image against an explicit image search, energy conservation of the three truncation schemes, and the cutoff independence of corrected energies and pressures at the triple point.
status: in-progress
kind: theory
level: intermediate
tags: [periodic-boundary-conditions, minimum-image-convention, cutoff, truncated-potential, shifted-potential, shifted-force-potential, long-range-correction, tail-correction, virial-pressure, lennard-jones-liquid, molecular-simulation]
prerequisites: [force-fields-and-model-potentials, statistical-ensembles-and-partition-functions]
related: [molecular-dynamics-integrators, neighbour-lists-and-cell-lists, ewald-summation, reaction-field-and-spherical-truncation, radial-distribution-function-and-structure, crystal-lattices-and-reciprocal-space]
key: mic
order: 40
date: 2026-12-02
---

## Introduction

A liter of liquid argon contains about $10^{25}$ atoms; a simulation has $10^3$ to $10^6$. In a cube of 1000 atoms, 488 lie on the faces, and even a million atoms leave 6 % at the surface. Surface atoms have fewer neighbours, so an isolated cluster of this size would describe a droplet, not a liquid.

**The familiar picture.** A crystal is described by one unit cell repeated in all directions; the band theory of [[band-structure-and-the-dirac-comb]] and the periodic systems of Part 4 use the same idea. A liquid has no periodicity, but the simulation can still impose one on a box large compared with the range of structure in the liquid.

**The result.** Under **periodic boundary conditions** the box is replicated to fill space, and an atom leaving through one face re-enters through the opposite one. With a spherical **cutoff** $r_c\le L/2$, each pair interacts only through its nearest image, given by the **minimum-image convention**. Simply **truncating** the potential at $r_c$ spoils energy conservation; the **shifted** and **force-shifted** potentials avoid this. The interactions beyond $r_c$ are added back as **long-range (tail) corrections**.

**How this note gets there.** It defines the periodic system and the minimum image, states the cutoff rules, compares the three truncation schemes, derives the Lennard-Jones tail corrections for energy and pressure, and tests each step numerically.

## Notation

- Cubic box of side $L$, volume $V=L^3$, $N$ atoms, number density $\rho=N/V$.
- $\mathbf r_{ij}=\mathbf r_i-\mathbf r_j$; $\mathbf n\in\mathbb Z^3$ labels periodic images.
- $v(r)$: pair potential; $w(r)=-r\,dv/dr$: pair virial; $g(r)$: radial distribution function (the probability, relative to an ideal gas, of finding an atom at distance $r$ from another).
- $r_c$: cutoff radius. Reduced Lennard-Jones units in the examples.

## Periodic images

The infinite periodic system contains, for every atom $i$ of the central box, images at $\mathbf r_i+\mathbf nL$. Its potential energy per box is

$$
V=\frac12\sum_{\mathbf n}{}^{'}\sum_{i,j}v(|\mathbf r_{ij}+\mathbf nL|),
\label{pbcsum}
$$

where the prime omits $i=j$ for $\mathbf n=\mathbf 0$. When an atom crosses a face it is replaced by its image entering through the opposite face, so $N$ is conserved. The images move in step with the originals; the system is a crystal of identical liquid boxes.

**Consequences.** No surfaces, and bulk behaviour for local properties; but density fluctuations of wavelength longer than $L$ are suppressed, correlations are periodic, and correlation functions are meaningful only up to $r=L/2$. Properties sensitive to long wavelengths (near critical points, large-scale collective motion, long-time diffusion) show system-size effects. Total momentum is conserved; angular momentum is not, because the boundary breaks rotational symmetry.

## The minimum-image convention

If the pair potential vanishes beyond $r_c\le L/2$, at most one image of $j$ lies within $r_c$ of $i$: two images are $L$ apart, and a sphere of radius $L/2$ cannot contain two points that far apart except on its boundary. For a cube the nearest image is found component by component:

$$
\mathbf r_{ij}^{\rm mic}=\mathbf r_{ij}-L\,\operatorname{round}(\mathbf r_{ij}/L),
\label{mic}
$$

with round to the nearest integer applied to each Cartesian component. Each component then lies in $[-L/2,L/2]$, and since $|\mathbf r_{ij}+\mathbf nL|^2=\sum_\alpha(r_{ij,\alpha}+n_\alpha L)^2$ is a sum of independent terms, minimizing each term separately minimizes the distance. The formula works for any separation, so positions need not be folded back into the box first (this matters when unwrapped positions are kept for diffusion). For non-cubic boxes the component-wise rule is applied in fractional coordinates and is exact only when the box is not too skewed.

**Box shape.** The **truncated octahedron** and **rhombic dodecahedron** fill space like the cube but are more nearly spherical. For a given density and cutoff they need fewer atoms: a cubic simulation with $r_c=L/2$ and $N=256$ can be matched by 197 atoms in a truncated octahedron or 181 in a rhombic dodecahedron.

## Truncation schemes

Evaluating Eq. [[#pbcsum]] exactly is unnecessary for short-range potentials. With a cutoff only pairs with $r_{ij}<r_c$ contribute, about $\tfrac43\pi r_c^3\rho$ neighbours per atom instead of $N-1$. Three choices of the potential inside $r_c$ are common.

**Truncated.** $v_{\rm t}(r)=v(r)$ for $r<r_c$, zero beyond. The potential jumps by $v(r_c)$ at the cutoff. Its true derivative contains a term $v(r_c)\,\delta(r-r_c)$ that molecular dynamics ignores, so the force used is that of the continuous potential. The energy that this dynamics conserves is therefore not $K+V_{\rm t}$, which changes by $\pm v(r_c)$ each time a pair crosses $r_c$.

**Shifted.** Subtract the value at the cutoff:

$$
v_{\rm s}(r)=v(r)-v(r_c),\qquad r<r_c .
\label{shift}
$$

The forces are those of the truncated potential, so the trajectory is identical, but $K+V_{\rm s}$ is conserved. The force still jumps from $-v'(r_c)$ to zero, which introduces a small error each time a pair crosses $r_c$ within a step.

**Force-shifted.** Also remove the force discontinuity:

$$
v_{\rm sf}(r)=v(r)-v(r_c)-(r-r_c)\left.\frac{dv}{dr}\right|_{r_c},\qquad r<r_c .
\label{fshift}
$$

Both $v_{\rm sf}$ and its derivative vanish at $r_c$. The price is that the force is modified at every distance by the constant $dv/dr|_{r_c}$, so the model differs more from the full potential; its properties can be corrected by perturbation theory.

For Lennard-Jones at $r_c=2.5\sigma$, $v(r_c)=-0.0163\varepsilon$ (1.6 % of the well depth) and $dv/dr|_{r_c}=0.0390\varepsilon/\sigma$. Whatever the scheme, the simulated system is a model with a modified potential, and a cutoff must be quoted with the results.

## Long-range (tail) corrections

Energies and pressures are pair sums, which can be written as integrals over $g(r)$:

$$
\frac{E_{\rm pot}}{N}=2\pi\rho\int_0^\infty r^2v(r)g(r)\,dr,\qquad
P=\rho k_BT-\frac{2\pi}{3}\rho^2\int_0^\infty r^3\frac{dv}{dr}g(r)\,dr .
\label{gint}
$$

The second is the virial pressure of [[statistical-ensembles-and-partition-functions]] with the pair sum written through $g(r)$. A simulation with cutoff $r_c$ computes the parts with $r<r_c$. If $r_c$ is large enough that $g(r)\approx1$ beyond it, the remainder is

$$
\frac{E_{\rm LRC}}{N}=2\pi\rho\int_{r_c}^\infty r^2v(r)\,dr,\qquad
P_{\rm LRC}=-\frac{2\pi}{3}\rho^2\int_{r_c}^\infty r^3\frac{dv}{dr}\,dr .
\label{lrc}
$$

For Lennard-Jones in reduced units, $\int_{r_c}^\infty r^2\cdot4(r^{-12}-r^{-6})\,dr=4\left(\tfrac19r_c^{-9}-\tfrac13r_c^{-3}\right)$ and $\int_{r_c}^\infty r^3v'(r)\,dr=\int_{r_c}^\infty(-48r^{-10}+24r^{-4})\,dr=-\tfrac{16}{3}r_c^{-9}+8r_c^{-3}$, so

$$
\frac{E^*_{\rm LRC}}{N}=\frac{8}{9}\pi\rho^*r_c^{*-9}-\frac{8}{3}\pi\rho^*r_c^{*-3},\qquad
P^*_{\rm LRC}=\frac{32}{9}\pi\rho^{*2}r_c^{*-9}-\frac{16}{3}\pi\rho^{*2}r_c^{*-3}.
\label{ljlrc}
$$

Both are negative for any realistic $r_c$, since attraction dominates at long range. The corrections are constants for fixed $N$ and $V$; in constant-pressure or grand-canonical simulations, where $\rho$ changes, they must be included in the energy at every step. They estimate properties of the **full** potential from the truncated sum. The truncated model itself has a different pressure: its step at $r_c$ contributes an impulsive virial term $\tfrac{2\pi}{3}\rho^2r_c^3\,v(r_c)\,g(r_c)$ (the $\delta$-function in $dv_{\rm t}/dr$ inserted into Eq. [[#gint]]), which matters in Monte Carlo simulations of the truncated model.

The $g(r)=1$ assumption fails for Coulomb interactions, whose integrals diverge: those need [[ewald-summation]].

## Worked examples

!!! example "Minimum image against an explicit search"
    For 20000 random pairs, one point in the box $[0,L)^3$ with $L=5$ and the other anywhere in $[-2L,3L)^3$, the distance from Eq. [[#mic]] agrees with the minimum over the 27 neighbouring images of the folded point to $1.8\times10^{-15}$, and every component of $\mathbf r^{\rm mic}$ satisfies $|r_\alpha|\le2.4999\le L/2$.

!!! example "Energy conservation with the three truncation schemes"
    256 Lennard-Jones atoms at $\rho^*=0.8442$, $T^*\approx0.73$, $r_c=2.5\sigma$, velocity Verlet for $t=4\tau$ from the same state:

    | scheme | $\delta t/\tau$ | rms$(\mathcal H)/N$ | drift per $\tau$ | largest single-step jump $/N$ |
    |---|---|---|---|---|
    | truncated | 0.002 | 1.4e-3 | +7.8e-4 | 9.6e-4 |
    | truncated | 0.004 | 1.7e-3 | +1.0e-3 | 1.0e-3 |
    | shifted | 0.002 | 2.4e-5 | −1.0e-5 | 1.3e-5 |
    | shifted | 0.004 | 8.1e-5 | +1.0e-5 | 7.9e-5 |
    | force-shifted | 0.002 | 2.1e-5 | +2.2e-7 | 1.2e-5 |
    | force-shifted | 0.004 | 8.2e-5 | +4.2e-6 | 8.6e-5 |

    With plain truncation the "energy" jumps by up to $2.5\times10^{-1}\varepsilon$ in one step (about 15 pairs crossing at once, each worth $|v(r_c)|=0.0163\varepsilon$), and its fluctuation does not decrease with $\delta t$: the jumps are not integration errors. Shifting removes them; the trajectory is the same. At $\delta t=0.002\tau$ the force-shifted potential drifts 50 times less than the shifted one, because its force is continuous; at $0.004\tau$ the integration error dominates and both behave alike.

!!! example "Tail corrections at the triple point"
    864 atoms ($L=10.078\sigma$), $\rho^*=0.8442$, $T^*=0.722$, 20 configurations from a run with force-shifted $r_c=4\sigma$. For each configuration the plain Lennard-Jones energy and virial were summed with different cutoffs, then corrected with Eq. [[#ljlrc]]:

    | $r_c/\sigma$ | $E_c/N$ | $E_{\rm LRC}/N$ | $(E_c+E_{\rm LRC})/N$ | $P_c$ | $P_{\rm LRC}$ | $P_c+P_{\rm LRC}$ |
    |---|---|---|---|---|---|---|
    | 2.0 | −5.1588 | −0.8794 | −6.0382 | 1.7105 | −1.4771 | 0.2334 |
    | 2.5 | −5.6362 | −0.4520 | −6.0882 | 0.9123 | −0.7621 | 0.1501 |
    | 3.0 | −5.8173 | −0.2618 | −6.0791 | 0.6073 | −0.4419 | 0.1655 |
    | 3.5 | −5.9157 | −0.1649 | −6.0807 | 0.4412 | −0.2784 | 0.1628 |
    | 4.0 | −5.9700 | −0.1105 | −6.0805 | 0.3497 | −0.1865 | 0.1631 |
    | 4.5 | −6.0028 | −0.0776 | −6.0804 | 0.2943 | −0.1310 | 0.1633 |
    | 5.0 | −6.0239 | −0.0566 | −6.0805 | 0.2586 | −0.0955 | 0.1631 |

    The uncorrected energy changes by 0.87$\varepsilon$ per atom between $r_c=2$ and 5 and the uncorrected pressure by a factor of 6.6, while the corrected values are constant to $\pm0.0003\varepsilon$ and $\pm0.0003$ from $r_c=3$ on. At the common $r_c=2.5\sigma$ the corrected energy is $0.008\varepsilon$ too low and the pressure $0.013$ too low, because $g(r)$ still oscillates around 1 at $2.5\sigma$; at $2\sigma$ the error is $0.04\varepsilon$ and $0.07$. The pressure near zero shows the triple point: a large positive kinetic term and a large negative attraction almost cancel, so the pressure is the most cutoff-sensitive quantity.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 1.6.1 (surface fraction: 488 of 1000 atoms on the faces, 6 % for $10^6$), Sec. 1.6.2 (periodic boundary conditions; suppression of long wavelengths; non-cubic boxes, Fig. 1.14), Sec. 1.6.3 (minimum image, Fig. 1.16; spherical cutoff; $v(2.5\sigma)$ is 1.6 % of the well depth; $r_c\le L/2$; 256, 197 and 181 atoms for cube, truncated octahedron and rhombic dodecahedron), Sec. 1.6.4 (code for periodic boundaries), Sec. 2.8 (long-range corrections, Eqs. (2.140)–(2.145), including the reduced Lennard-Jones forms), Sec. 5.2.3 (shifted and shifted-force potentials, Eqs. (5.10)–(5.11); their effect on energy conservation and the perturbative correction). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Secs. 6.2.1–6.2.2 (periodic boundaries, minimum image, $r_{\rm cut}<L/2$, truncated and shifted Lennard-Jones, Eqs. (6.3)–(6.5)). The component-wise proof of the minimum image, the tail-correction integrals, and the impulsive virial term of the truncated model are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4a.py`, section E, with routines in `Claude outputs/md_lib.py`.
