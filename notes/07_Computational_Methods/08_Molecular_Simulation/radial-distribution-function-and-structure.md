---
id: radial-distribution-function-and-structure
title: Radial distribution function and structure - g(r) from a histogram of pair distances, coordination numbers, energy and pressure as integrals over g(r), the static structure factor S(k), and the Lennard-Jones liquid at its triple point
summary: The radial distribution function g(r) is the density of atoms at distance r from a given atom, relative to an ideal gas at the same density. In a simulation it is a normalized histogram of minimum-image pair distances, valid up to half the box length. It is the link between structure and thermodynamics: for pair potentials the energy and the pressure are one-dimensional integrals over r²g(r), and its Fourier transform is the static structure factor S(k) measured by X-ray and neutron scattering. In the Lennard-Jones liquid at ρ* = 0.8442, T* = 0.72, g(r) peaks at 3.0 near 1.09σ, about 12 neighbours lie within the first minimum at 1.53σ, the energy and pressure recomputed from g(r) agree with the direct averages, and S(k) computed directly from density modes agrees with the transform of g(r) except at small k, where truncation of g(r) at L/2 spoils the transform.
status: in-progress
kind: theory
level: intermediate
tags: [radial-distribution-function, pair-correlation-function, coordination-number, structure-factor, liquid-structure, virial-pressure, lennard-jones-liquid, scattering, trajectory-analysis, molecular-simulation]
prerequisites: [periodic-boundary-conditions-and-cutoffs, statistical-ensembles-and-partition-functions, fourier-transforms-and-the-dirac-delta]
related: [diffusion-msd-and-velocity-autocorrelation, block-averaging-and-statistical-errors, fluctuations-and-response-functions, force-fields-and-model-potentials]
key: gdef
order: 90
date: 2026-12-03
---

## Introduction

A liquid has no lattice, yet it is far from random: each atom is surrounded by a shell of neighbours at almost the contact distance, a second, more diffuse shell beyond it, and so on until correlations fade within a few diameters. That short-range order determines the liquid's energy and pressure, and it is what diffraction experiments measure.

**The familiar picture.** In a crystal the structure is a list of neighbour shells at sharp distances with integer coordination numbers (12 in fcc at $a/\sqrt2$, 6 at $a$, ...). In an ideal gas there is no structure: the density at any distance from an atom is the average density. A liquid lies in between.

**The result.** The **radial distribution function** $g(r)$ smooths the crystal's shells into peaks: $\rho\,g(r)\,4\pi r^2dr$ is the mean number of atoms at distance between $r$ and $r+dr$ from a given atom. Its integral to the first minimum is the **coordination number**. For pair potentials the **energy** and **pressure** are integrals over $g(r)$, and its Fourier transform gives the **static structure factor** $S(k)$.

**How this note gets there.** It defines $g(r)$ from the two-particle density, gives the histogram estimator used in simulations, derives the energy and pressure integrals and the relation to $S(k)$, and computes all of them for the Lennard-Jones liquid.

## Notation

- $N$ atoms in volume $V$, density $\rho=N/V$; $\mathbf r_{ij}=\mathbf r_i-\mathbf r_j$ with the minimum image.
- $\rho^{(2)}(\mathbf r_1,\mathbf r_2)$: two-particle density; $v(r)$: pair potential; $w(r)=-r\,dv/dr$: pair virial.
- $h(r)=g(r)-1$: total correlation function; $\rho(\mathbf k)=\sum_ie^{-i\mathbf k\cdot\mathbf r_i}$: density mode.

## Definition

The two-particle density $\rho^{(2)}(\mathbf r_1,\mathbf r_2)$ is the probability density of finding one atom at $\mathbf r_1$ and another at $\mathbf r_2$. For a homogeneous isotropic fluid it depends only on $r=|\mathbf r_1-\mathbf r_2|$, and

$$
g(r)=\frac{\rho^{(2)}(r)}{\rho^2}=\frac{V}{N^2}\left\langle\sum_i\sum_{j\ne i}\delta(\mathbf r-\mathbf r_{ij})\right\rangle .
\label{gdef}
$$

Then $\rho g(r)$ is the conditional density at distance $r$ from an atom, $g\to1$ at large $r$ (up to an $O(1/N)$ correction in a closed system), and $g\to0$ inside the repulsive core.

**Estimator.** Accumulate the minimum-image distances of all pairs, over $n_{\rm conf}$ configurations, in a histogram $H_k$ of bins $[r_k,r_k+\delta r)$, counting each pair twice. The mean number of neighbours per atom in bin $k$ is $H_k/(Nn_{\rm conf})$; an ideal gas would have $\tfrac43\pi\rho[(r_k+\delta r)^3-r_k^3]$. Hence

$$
g\!\left(r_k+\tfrac12\delta r\right)=\frac{H_k}{Nn_{\rm conf}\cdot\tfrac43\pi\rho\left[(r_k+\delta r)^3-r_k^3\right]},\qquad r_k+\delta r\le\tfrac L2 .
\label{ghist}
$$

Beyond $L/2$ the minimum-image sphere no longer fits in the box and the estimator is wrong.

**Coordination number.** The mean number of neighbours within $r_{\min}$, usually the first minimum of $g$, is

$$
n_c=4\pi\rho\int_0^{r_{\min}}r^2g(r)\,dr .
\label{coord}
$$

## Thermodynamics from g(r)

Any pair sum $\sum_{i<j}a(r_{ij})$ has the average $\tfrac12N\rho\int a(r)g(r)4\pi r^2dr$, from Eq. [[#gdef]]. With $a=v$ and $a=w$,

$$
\frac{E}{N}=\frac32k_BT+2\pi\rho\int_0^\infty r^2v(r)g(r)\,dr,\qquad
P=\rho k_BT+\frac{2\pi}3\rho^2\int_0^\infty r^2w(r)g(r)\,dr .
\label{thermo}
$$

The second is the virial pressure of [[statistical-ensembles-and-partition-functions]]. These integrals are how a measured $g(r)$ is checked against a potential, and how tail corrections are added (with $g=1$ beyond the cutoff). The chemical potential needs $g(r)$ along a coupling path, not at one state.

## The static structure factor

Scattering experiments measure the correlations of the density modes,

$$
S(k)=\frac1N\langle\rho(\mathbf k)\rho(-\mathbf k)\rangle
=1+\rho\int h(r)e^{-i\mathbf k\cdot\mathbf r}d\mathbf r
=1+4\pi\rho\int_0^\infty r^2h(r)\frac{\sin kr}{kr}\,dr \quad(k\ne0),
\label{sk}
$$

obtained by inserting the definition of $\rho(\mathbf k)$, separating the $i=j$ terms (which give 1) and using Eq. [[#gdef]] for the rest; the angular integral of $e^{-i\mathbf k\cdot\mathbf r}$ gives $4\pi\sin(kr)/kr$ ([[fourier-transforms-and-the-dirac-delta]]). In a simulation $S(k)$ can be computed in two ways:

- **Directly**, from $|\rho(\mathbf k)|^2$ at the wavevectors $\mathbf k=2\pi\mathbf n/L$ of the box. This is exact for those $k$, but there are none below $2\pi/L$.
- **From $g(r)$**, by the transform in Eq. [[#sk]] truncated at $L/2$. This needs no restriction on $k$, but truncation produces oscillations and errors at small $k$.

The limit $S(k\to0)=\rho k_BT\kappa_T$ connects structure to the compressibility ([[fluctuations-and-response-functions]]). The main peak of $S(k)$ lies near $2\pi$ divided by the nearest-neighbour distance.

## Worked example

!!! example "The Lennard-Jones liquid near its triple point"
    864 atoms, $\rho^*=0.8442$, force-shifted Lennard-Jones ($r_c=2.5\sigma$), microcanonical run of $200\tau$ at $T_{\rm kin}=0.719$; 400 configurations ($0.5\tau$ apart), bins $\delta r=0.02\sigma$, $L/2=5.04\sigma$.

    | $r/\sigma$ | 0.90 | 0.95 | 1.00 | 1.09 (1st peak) | 1.50 | 1.53 (1st min.) | 2.00 | 2.07 (2nd peak) | 2.50 | 3.00 | 3.50 | 4.00 | 4.50 |
    |---|---|---|---|---|---|---|---|---|---|---|---|---|---|
    | $g$ | 0.001 | 0.113 | 1.582 | 3.008 | 0.580 | 0.573 | 1.251 | 1.282 | 0.825 | 1.107 | 0.938 | 1.038 | 0.980 |

    - **Shells.** The coordination number to the first minimum, Eq. [[#coord]], is 12.2, close to the 12 of a close-packed solid; the second peak, at $2.07\sigma$, lies at 1.9 times the first-peak distance. The oscillations decay to within 4 % of 1 by $4\sigma$, and $g$ averages 1.0002 over $4$–$5.04\sigma$.
    - **Thermodynamics.** From Eq. [[#thermo]] with the simulated potential, $U/N=-4.552$ ($\delta r=0.02$) or $-4.559$ ($\delta r=0.005$) against the direct average $-4.5575$, and $P^*=1.482$ or $1.449$ against $1.457$. The residual differences come from binning the steep first peak; finer bins converge to the direct values within 0.002 and 0.01. With the plain, untruncated Lennard-Jones potential in the integrals and a $g=1$ tail beyond $L/2$, the same $g(r)$ gives $U/N=-6.080$ and $P^*=0.161$, the full-potential values of [[periodic-boundary-conditions-and-cutoffs]].
    - **Structure factor.**

    | $k\sigma$ | 0.95 | 2.01 | 3.05 | 4.01 | 5.01 | 5.95 | 6.47 | 6.73 | 6.99 | 7.52 | 8.00 | 9.00 | 10.0 | 11.0 | 12.0 | 13.0 | 14.0 |
    |---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
    | direct | 0.038 | 0.040 | 0.052 | 0.091 | 0.234 | 0.950 | 2.276 | 2.729 | 2.465 | 1.409 | 0.913 | 0.607 | 0.650 | 0.919 | 1.235 | 1.239 | 1.022 |
    | from $g(r)$ | −0.066 | −0.007 | 0.049 | 0.130 | 0.269 | 0.922 | 2.296 | 2.657 | 2.490 | 1.395 | 0.896 | 0.586 | 0.641 | 0.925 | 1.248 | 1.240 | 1.017 |

    The two routes agree within about 0.03 around and beyond the main peak (shell average 2.78 at $k=6.74\sigma^{-1}$, $2\pi/k=0.93\sigma$). At $k\lesssim4\sigma^{-1}$ the transform of the truncated $g(r)$ is wrong, even negative, while the direct values level off near 0.04, the small $S(0)$ of a dense, nearly incompressible liquid.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.6 (pair distribution function, Eqs. (2.100)–(2.101); averages of pair functions, Eq. (2.102); energy and pressure from $g(r)$, Eqs. (2.103)–(2.104); chemical potential, Eq. (2.105); molecular fluids, Eqs. (2.106)–(2.107); density modes and $S(k)$, Eqs. (2.108)–(2.110)), Sec. 8.2 (histogram estimator and normalization, Eqs. (8.1)–(8.3), Code 8.1; the $O(1/N)$ approach to 1; binning in $r$ versus $r^2$). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 6.4 (pressure), Sec. 6.5 (radial distribution function). The derivation of Eq. [[#sk]] from the density modes is written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4c.py`, sections P (trajectories) and L.
