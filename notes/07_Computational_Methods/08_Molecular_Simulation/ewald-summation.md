---
id: ewald-summation
title: Ewald summation - the conditionally convergent lattice sum, Gaussian screening, real-space, reciprocal-space, self, background and surface terms, parameter choice, and Madelung constants
summary: The Coulomb energy of a periodic system is a sum over all images that converges only conditionally; its value depends on the order of summation, which physically means on the dielectric surroundings of the infinite sphere of boxes. Ewald's method screens every point charge with a Gaussian of opposite sign, sums the resulting short-ranged erfc interactions in real space, adds back the smooth Gaussian charges by Poisson's equation in reciprocal space, and removes each Gaussian's interaction with its own point charge. The result is absolutely convergent and independent of the splitting parameter κ, and corresponds to conducting (tin-foil) surroundings; vacuum surroundings add 2π|Σq r|²/3V. Choosing κr_c = k_max/2κ balances the two truncation errors. Worked examples: Madelung constants of NaCl, CsCl and of sc, bcc and fcc lattices in a background to eight digits for any κ, the plateau of the energy against κ for a random ionic configuration, and the direct sum over a growing sphere of boxes converging to the vacuum result.
status: in-progress
kind: derivation
level: intermediate
tags: [ewald-summation, long-range-interactions, coulomb-interaction, lattice-sum, conditional-convergence, madelung-constant, reciprocal-space, structure-factor, error-function, tin-foil-boundary, surface-term, ionic-crystals, molecular-simulation]
prerequisites: [periodic-boundary-conditions-and-cutoffs, fourier-series, maxwell-equations-and-helmholtz-decomposition]
related: [particle-mesh-ewald-and-pppm, reaction-field-and-spherical-truncation, local-field-clausius-mossotti-and-reaction-field, force-fields-and-model-potentials, crystal-lattices-and-reciprocal-space]
key: ewald
order: 50
date: 2026-12-03
---

## Introduction

Ions in a melt, a salt crystal or an electrolyte, and the partial charges of every polar molecule, interact through the Coulomb potential $q_iq_j/r$. It decays so slowly that the tail correction of [[periodic-boundary-conditions-and-cutoffs]] diverges, and a spherical cutoff produces a sphere that is in general not neutral. In a periodic system each charge must interact with all images of all charges.

**The familiar picture.** The **Madelung constant** of an ionic crystal is exactly such a sum. Adding the neighbours of a Na⁺ ion shell by shell (6 Cl⁻ at $r_0$, 12 Na⁺ at $\sqrt2r_0$, 8 Cl⁻ at $\sqrt3r_0$, ...) gives partial sums that jump by more than their value and never settle. The answer must not depend on how the terms are grouped, yet the series by itself does not fix it.

**The result.** The lattice sum is **conditionally convergent**: summed over a growing sphere of boxes, it converges to a value that depends on what surrounds the sphere. **Ewald summation** adds and subtracts a Gaussian charge cloud around every ion, which splits the sum into a short-ranged **real-space** part with the complementary error function, a smooth **reciprocal-space** part over wavevectors, and a constant **self** term. Each part converges absolutely, the total is independent of the splitting parameter $\kappa$, and it describes the system surrounded by a conductor (**tin-foil** boundary). A **surface term** converts it to vacuum surroundings.

**How this note gets there.** It writes the lattice sum and its conditional convergence, derives each Ewald term from electrostatics, adds forces, the background term for charged cells, molecules and boundary conditions, and gives the rules for choosing $\kappa$, $r_c$ and $k_{\max}$. The examples compute Madelung constants and test every claim numerically.

## Notation

- $N$ charges $q_i$ at $\mathbf r_i$ in a cubic box of side $L$, volume $V=L^3$; images at $\mathbf r_i+\mathbf mL$, $\mathbf m\in\mathbb Z^3$. Total charge $Q=\sum_iq_i$; box dipole $\mathbf D=\sum_iq_i\mathbf r_i$.
- Gaussian-type electrostatic units: the factor $4\pi\epsilon_0$ is omitted, so the potential of a charge is $q/r$ and Poisson's equation is $\nabla^2\phi=-4\pi\rho$.
- $\mathbf k=2\pi\mathbf n/L$, $\mathbf n\in\mathbb Z^3$: reciprocal-lattice vectors of the box ([[fourier-series]]); $S(\mathbf k)=\sum_iq_i e^{i\mathbf k\cdot\mathbf r_i}$: charge structure factor.
- $\kappa$: inverse width of the screening Gaussians; $\operatorname{erf}(x)=\frac{2}{\sqrt\pi}\int_0^xe^{-t^2}dt$, $\operatorname{erfc}=1-\operatorname{erf}$.

## The lattice sum and its conditional convergence

The electrostatic energy of the periodic system, per box, is

$$
V_{qq}=\frac12\sum_{\mathbf m}{}^{'}\sum_{i,j}\frac{q_iq_j}{|\mathbf r_{ij}+\mathbf mL|},
\label{latsum}
$$

with the prime omitting $i=j$ at $\mathbf m=\mathbf 0$. For a neutral box the terms of a distant box add up to the interaction with the box's dipole $\mathbf D$, which decays as $|\mathbf m|^{-3}$, while the number of boxes in a shell grows as $|\mathbf m|^2$. The sum therefore converges, but only conditionally: grouped in different orders it gives different values.

The natural order is a sphere of boxes, built up shell by shell. Its result depends on the medium outside the sphere. A large sphere with box dipole $\mathbf D$ in each cell is uniformly polarized; in vacuum it carries a surface charge whose depolarizing field adds energy, and inside a perfect conductor that surface charge is neutralized. With relative permittivity $\epsilon_s$ outside, the two limiting cases differ by

$$
V_{qq}(\epsilon_s=1)=V_{qq}(\epsilon_s=\infty)+\frac{2\pi}{3V}|\mathbf D|^2 .
\label{surface}
$$

The surface term depends on $\mathbf D$ as computed from the positions in the box, so it changes when an ion is wrapped back through a face; for neutral molecules kept whole, $\mathbf D$ is the total molecular dipole of the box.

## Gaussian screening: the derivation

Split each point charge into two pieces that add back to it:

$$
q_i\delta(\mathbf r-\mathbf r_i)=\underbrace{q_i\left[\delta(\mathbf r-\mathbf r_i)-g(\mathbf r-\mathbf r_i)\right]}_{\text{screened}}+\underbrace{q_ig(\mathbf r-\mathbf r_i)}_{\text{smooth}},\qquad
g(\mathbf r)=\frac{\kappa^3}{\pi^{3/2}}e^{-\kappa^2r^2},
\label{split}
$$

where $g$ is a normalized Gaussian of width $1/\kappa$.

**Real space.** By Gauss's law a Gaussian charge $q$ produces the potential $q\operatorname{erf}(\kappa r)/r$, which becomes $q/r$ outside the cloud. The screened charge, point minus Gaussian, therefore has the potential $q\operatorname{erfc}(\kappa r)/r$, which falls off like $e^{-\kappa^2r^2}$. Point charges interacting with the screened charges give

$$
V_{\rm real}=\frac12\sum_{\mathbf m}{}^{'}\sum_{i,j}q_iq_j\frac{\operatorname{erfc}(\kappa|\mathbf r_{ij}+\mathbf mL|)}{|\mathbf r_{ij}+\mathbf mL|},
\label{real}
$$

which converges absolutely and, for $\kappa$ large enough, needs only the minimum image within a cutoff $r_c\le L/2$.

**Reciprocal space.** The smooth charges form a periodic density $\rho_G(\mathbf r)=\sum_{\mathbf m}\sum_jq_jg(\mathbf r-\mathbf r_j-\mathbf mL)$, with Fourier coefficients $\hat\rho_G(\mathbf k)=V^{-1}e^{-k^2/4\kappa^2}\sum_jq_je^{-i\mathbf k\cdot\mathbf r_j}$ (the Fourier transform of $g$ is $e^{-k^2/4\kappa^2}$). Poisson's equation in reciprocal space, $k^2\hat\phi(\mathbf k)=4\pi\hat\rho(\mathbf k)$, gives the potential for every $\mathbf k\ne\mathbf 0$. The $\mathbf k=\mathbf 0$ component is the average potential, which is undefined for a periodic system; for a neutral box it does not contribute to the energy, and omitting it corresponds to conducting surroundings. The energy of the point charges in this potential, $\tfrac12\sum_iq_i\phi_G(\mathbf r_i)$, is

$$
V_{\rm recip}=\frac{2\pi}{V}\sum_{\mathbf k\ne\mathbf0}\frac{e^{-k^2/4\kappa^2}}{k^2}\,|S(\mathbf k)|^2 .
\label{recip}
$$

The triple sum over $\mathbf k$, $i$ and $j$ has become a double sum, $N$ operations per wavevector. Since $|S(\mathbf k)|^2=|S(-\mathbf k)|^2$, only half of the wavevectors need be computed.

**Self term.** $\phi_G$ includes, at $\mathbf r_i$, the potential of the Gaussian on $i$ itself, $q_i\lim_{r\to0}\operatorname{erf}(\kappa r)/r=2\kappa q_i/\sqrt\pi$. This spurious interaction is removed:

$$
V_{\rm self}=-\frac{\kappa}{\sqrt\pi}\sum_iq_i^2 .
\label{self}
$$

**Charged boxes.** If $Q\ne0$, the sum is made finite by a uniform neutralizing background, which adds

$$
V_{\rm bg}=-\frac{\pi Q^2}{2V\kappa^2}.
\label{charged}
$$

This is the case for a lattice of point ions in a compensating electron background, as in the Madelung energy of a metal.

**Total.**

$$
V_{qq}(\epsilon_s=\infty)=V_{\rm real}+V_{\rm recip}+V_{\rm self}+V_{\rm bg},
\label{ewald}
$$

and Eq. [[#surface]] gives vacuum surroundings. Each part depends on $\kappa$; the sum does not. A large $\kappa$ (narrow Gaussians) moves the work to reciprocal space, a small $\kappa$ to real space.

## Forces and pressure

Differentiating Eqs. [[#real]] and [[#recip]],

$$
\mathbf f_i=\sum_j\sum_{\mathbf m}{}^{'}q_iq_j\left[\frac{\operatorname{erfc}(\kappa r)}{r}+\frac{2\kappa}{\sqrt\pi}e^{-\kappa^2r^2}\right]\frac{\mathbf r}{r^2}\Big|_{\mathbf r=\mathbf r_{ij}+\mathbf mL}
+\frac{4\pi q_i}{V}\sum_{\mathbf k\ne\mathbf0}\frac{e^{-k^2/4\kappa^2}}{k^2}\,\mathbf k\,\operatorname{Im}\!\left[e^{i\mathbf k\cdot\mathbf r_i}S^*(\mathbf k)\right].
\label{forces}
$$

The self and background terms are constants and give no force. The forces sum to zero, so momentum is conserved. Because the Coulomb energy is homogeneous of degree $-1$ in the coordinates, the virial of a homogeneous system is simply $W_{qq}=V_{qq}/3$.

## Molecules and partial charges

For partial charges on molecules, the interactions between charges of the same molecule are usually excluded and replaced by bonded terms. Leaving out a pair from the real-space sum is easy, but the reciprocal sum Eq. [[#recip]] includes every pair through $|S(\mathbf k)|^2$, and with it the screening Gaussians of the excluded pair. The correction removes their Gaussian interaction:

$$
V_{\rm excl}=-\sum_{\text{excluded pairs}}q_aq_b\,\frac{\operatorname{erf}(\kappa d_{ab})}{d_{ab}},
\label{excl}
$$

with $d_{ab}$ the intramolecular distance. For rigid molecules it is a constant.

## Choosing the parameters

Truncating the real-space sum at $r_c$ leaves an error of order $\operatorname{erfc}(\kappa r_c)\sim e^{-\kappa^2r_c^2}$. Truncating the reciprocal sum at $k_{\max}$ leaves an error of order $e^{-k_{\max}^2/4\kappa^2}$. Balancing them,

$$
\kappa r_c=\frac{k_{\max}}{2\kappa}=s,\qquad\text{error}\sim e^{-s^2},
\label{balance}
$$

so $s\approx3$ gives about $10^{-4}$ and $s\approx5$ about $10^{-11}$, relative to typical energy scales. In practice: set $r_c=L/2$ (minimum image only), take $\kappa\approx3/r_c$ ($6/L$ for $r_c=L/2$), and use a few hundred wavevectors in the half space. Then check that the energy is on a plateau as a function of $\kappa$.

**Cost.** With fixed $\kappa$, the real space costs $O(N)$ with cell lists, but the number of wavevectors grows with $V$, so the reciprocal sum costs $O(N^2)$. Choosing $\kappa$ to grow with $N$ (more work in real space, fewer wavevectors) balances the two at $O(N^{3/2})$. Mesh methods ([[particle-mesh-ewald-and-pppm]]) reduce the reciprocal part to $O(N\log N)$.

**Polar fluids.** For dipolar systems the boundary choice matters for the dielectric constant: the box-dipole fluctuations depend on $\epsilon_s$, and the formula that converts them to the dielectric constant depends on $\epsilon_s$ too ([[local-field-clausius-mossotti-and-reaction-field]]). Energy and pressure in the thermodynamic limit do not.

## Worked examples

!!! example "Madelung constants"
    Conventional cubic cells of side 1, Eq. [[#ewald]] with $s=5.5$ in Eq. [[#balance]]. For ionic crystals $\alpha=-E_{\rm cell}\,r_{nn}/(\text{ion pairs per cell})$; for lattices of unit charges in a background $\alpha=-2R_{\rm WS}E/N$, with $R_{\rm WS}$ the radius of a sphere with the volume per ion.

    | lattice | $\kappa=2$ | $\kappa=3$ | $\kappa=4$ | $\kappa=6$ | published |
    |---|---|---|---|---|---|
    | NaCl | 1.74756459 | 1.74756459 | 1.74756459 | 1.74756459 | 1.74757 |
    | CsCl | 1.76267477 | 1.76267477 | 1.76267477 | 1.76267477 | 1.76268 |
    | sc, background | 1.76011888 | 1.76011888 | 1.76011888 | 1.76011888 | 1.76012 |
    | bcc, background | 1.79185851 | 1.79185851 | 1.79185851 | 1.79185851 | 1.79186 |
    | fcc, background | 1.79174723 | 1.79174723 | 1.79174723 | 1.79174723 | 1.79175 |

    All agree with the published values to the published digits and are independent of $\kappa$ to eight digits. The force on every lattice site vanishes to $4\times10^{-15}$, as symmetry requires. For the close-packed metals the result is within 0.5 % of the estimate $9/5$ for one ion in a neutralizing sphere of radius $R_{\rm WS}$, because neutral spherical cells do not interact.

    The parts move between real and reciprocal space as $\kappa$ grows (NaCl, energy per cell, $r_{nn}=0.5$):

    | $\kappa$ | real | reciprocal | self | total | half-space $\mathbf k$ |
    |---|---|---|---|---|---|
    | 2 | −4.970050 | +0.016567 | −9.027033 | −13.98051676 | 89 |
    | 4 | −0.220267 | +4.293817 | −18.054067 | −13.98051676 | 709 |
    | 6 | −0.001060 | +13.101643 | −27.081100 | −13.98051676 | 2472 |

!!! example "Choosing κ at fixed cutoffs"
    216 random ions (±1, minimum separation 0.8) in a box of $L=8$; converged reference $V_{qq}=-56.6795929$. Real space truncated at $r_c=L/2$ with the minimum image, reciprocal space at $k_{\max}=2\pi\cdot6/L$ (462 half-space vectors):

    | $\kappa$ | $\kappa r_c$ | $k_{\max}/2\kappa$ | total | error | rms force error |
    |---|---|---|---|---|---|
    | 0.3 | 1.2 | 7.85 | −57.0783 | −4.0e-1 | 7.7e-2 |
    | 0.5 | 2.0 | 4.71 | −56.6841 | −4.5e-3 | 6.2e-3 |
    | 0.6 | 2.4 | 3.93 | −56.67918 | +4.1e-4 | 1.1e-3 |
    | 0.7 | 2.8 | 3.37 | −56.679596 | −3.3e-6 | 1.4e-4 |
    | 0.8 | 3.2 | 2.95 | −56.6823 | −2.7e-3 | 5.5e-5 |
    | 1.0 | 4.0 | 2.36 | −56.7784 | −9.9e-2 | 1.5e-3 |
    | 1.5 | 6.0 | 1.57 | −61.392 | −4.7 | 4.6e-2 |

    At small $\kappa$ the real-space truncation dominates (error near $\operatorname{erfc}(\kappa r_c)$ times the energy scale), at large $\kappa$ the reciprocal truncation; the best value, $\kappa=0.7\approx3/r_c$, is where the two estimates $\operatorname{erfc}(\kappa r_c)=7.5\times10^{-5}$ and $e^{-k_{\max}^2/4\kappa^2}=1.2\times10^{-5}$ cross. The energy error is smallest there; the force error is smallest slightly higher, at $\kappa=0.8$. For comparison, plain Coulomb with the minimum image gives −54.67 and with a spherical cutoff at $L/2$ −71.56: errors of 4 % and 26 %.

!!! example "The direct sum converges to the vacuum result"
    16 random ions (±1) in a box of $L=4$ with box dipole $|\mathbf D|=8.194$. Ewald gives $-11.8654183$ (tin-foil) and, with the surface term $2\pi|\mathbf D|^2/3V=2.1973677$, $-9.6680507$ (vacuum). Summing Eq. [[#latsum]] directly over all boxes with $|\mathbf m|\le M$, self-images included:

    | $M$ | boxes | $E$ | $E-V_{qq}(\epsilon_s=1)$ |
    |---|---|---|---|
    | 4 | 257 | −9.6684351 | −3.8e-4 |
    | 8 | 2109 | −9.6681012 | −5.1e-5 |
    | 16 | 17 077 | −9.6680538 | −3.1e-6 |
    | 32 | 137 065 | −9.6680510 | −3.5e-7 |
    | 48 | 462 781 | −9.6680507 | −3.8e-8 |

    The spherical sum converges slowly to the vacuum value, 2.197 above the tin-foil Ewald energy, exactly as Eq. [[#surface]] predicts. The self-image term $\tfrac12\sum_iq_i^2\sum_{\mathbf m\ne\mathbf0}|\mathbf mL|^{-1}$ diverges by itself; for a neutral box its divergence cancels that of the pair terms.

!!! example "Forces"
    For the 216-ion configuration, analytic forces from Eq. [[#forces]] agree with central finite differences of the energy (step $10^{-5}$) to $8\times10^{-10}$, and their sum vanishes to $10^{-14}$.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 6.1 (long-range forces; units without $4\pi\epsilon_0$), Sec. 6.2 (the lattice sum, Eq. (6.1), and its conditional convergence; the sphere of boxes, Fig. 6.1, and the surface term, Eq. (6.2); Gaussian screening, Eq. (6.3), Fig. 6.2; the Ewald energy, Eq. (6.4); the neutralizing background, Eq. (6.5); $W=V/3$; choosing $\kappa$ from a plateau, $\kappa\approx3/r_c$ or $6/L$ with 200–300 wavevectors; the structure-factor form, Eqs. (6.6)–(6.7); $O(N^{3/2})$ scaling, Eqs. (6.9)–(6.11); dipolar Ewald sums, Eq. (6.12); intramolecular self-energy, Eq. (6.17); dielectric boundary conditions, Eqs. (6.18)–(6.22)). Martin, *Electronic Structure: Basic Theory and Practical Methods* (Cambridge University Press, 2004), Appendix F.2 (the Ewald transformation, Eqs. (F.3)–(F.5), including the background term; Madelung constants, Eq. (F.7) and Table F.1, the published values used above; the Wigner–Seitz sphere estimate, Eq. (F.9)). The derivation of each term from Gauss's law and Poisson's equation, the exclusion correction written as Eq. [[#excl]], and the error-balance rule Eq. [[#balance]] are written here (A&T attribute a systematic error analysis to Kolafa and Perram, 1992, not in the library). Calculations in `Claude outputs/part7_molecular_simulation_batch4b.py`, section G, with the Ewald routines in `Claude outputs/md_lib.py`.
