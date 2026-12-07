---
id: reaction-field-and-spherical-truncation
title: Reaction field and spherical truncation - why a plain Coulomb cutoff fails, charge-neutralized and damped (Wolf) truncation, charge groups, the Onsager reaction field in pair form, and which electrostatics scheme to use
summary: A spherical cutoff on the Coulomb potential leaves each ion inside a sphere that is generally charged, and the truncated energy of an ionic crystal does not converge as the cutoff grows. Shifting the potential so that it vanishes at r_c is equivalent to neutralizing the sphere with a surface charge; damping it with erfc(κr) as well (the Wolf method) gives the Ewald real-space energy plus the self term, and converges to the true energy when κ is small enough that the reciprocal-space part is negligible. For neutral molecules, interactions are cut between whole charge groups, and the polarization of the dielectric continuum beyond the cutoff is added as an Onsager reaction field. In pair form it becomes q_iq_j(1/r + k_rf r² − c_rf), whose r² term reproduces the dipolar reaction-field energy exactly for neutral groups and whose force vanishes at r_c for a conducting continuum. Worked examples: Madelung constant of NaCl by plain, shifted and Wolf truncation; a dipolar liquid where the conducting reaction field is within 0.5 % of the Ewald energy and a plain group cutoff is 1.3 % off.
status: in-progress
kind: comparison
level: intermediate
tags: [reaction-field, spherical-truncation, wolf-method, charge-groups, coulomb-cutoff, onsager-cavity, dielectric-continuum, long-range-interactions, dipolar-fluid, ewald-summation, molecular-simulation]
prerequisites: [ewald-summation, local-field-clausius-mossotti-and-reaction-field]
related: [periodic-boundary-conditions-and-cutoffs, particle-mesh-ewald-and-pppm, force-fields-and-model-potentials, metropolis-algorithm-and-detailed-balance]
key: rfpair
order: 70
date: 2026-12-03
---

## Introduction

Ewald and mesh methods treat the periodic system exactly, but they impose periodicity on the electrostatics, need global communication on parallel machines, and are more than a solvated biomolecule strictly requires. For neutral molecules, whose interactions decay as $r^{-3}$ or faster, cheaper local methods can be accurate.

**The familiar picture.** A molecule in a dielectric liquid polarizes its surroundings, and the polarized medium acts back on it with a **reaction field**: the Onsager cavity model of [[local-field-clausius-mossotti-and-reaction-field]]. Far enough away, the liquid is a continuum of permittivity $\epsilon$.

**The result.** A plain cutoff fails for charges because the cutoff sphere is charged. **Neutralizing** the sphere, equivalent to shifting the potential, and **damping** it with $\operatorname{erfc}(\kappa r)$ (the **Wolf method**) give a convergent local sum. For neutral molecules the cutoff is applied between **charge groups**, and the continuum beyond it is represented by a **reaction field** that, in pair form, adds $k_{\rm rf}r^2-c_{\rm rf}$ to $1/r$. With a conducting continuum it makes the force vanish smoothly at the cutoff.

**How this note gets there.** It shows why plain truncation fails, derives the neutralized and damped forms and relates the damped one to Ewald, introduces charge groups, derives the reaction field and its pair form, and summarizes which method to use. The examples test them on NaCl and on a dipolar liquid.

## Notation

- Charges $q_i$ in Gaussian-type units ($4\pi\epsilon_0$ omitted); cutoff radius $r_c$; $\kappa$: damping parameter.
- Molecules (charge groups) $I,J$ with centres $\mathbf R_I$ and dipoles $\boldsymbol\mu_I=\sum_{a\in I}q_a\mathbf r_a$ (neutral groups); $\epsilon_{\rm RF}$: permittivity of the continuum outside the cutoff.

## Why a plain cutoff fails for ions

Truncating $q_iq_j/r$ at $r_c$ gives ion $i$ the energy of interaction with the charges in its cutoff sphere. In an ionic system the net charge in that sphere fluctuates as ions cross its surface, and the energy jumps by $q_iq_j/r_c$ each time. In a crystal the net charge inside a sphere oscillates with $r_c$ as shells of opposite sign are added, so the truncated Madelung sum never converges. Ions also feel a spurious force driving them to keep their spheres neutral, which distorts the liquid structure near $r_c$.

## Neutralized and damped truncation

**Neutralization.** Place on the surface of $i$'s cutoff sphere, for every charge $q_j$ inside it, a compensating charge $-q_j$. The sphere is neutral, and the compensating charge interacts with $q_i$ as $-q_iq_j/r_c$. Summing,

$$
V=\frac12\sum_i\sum_{j\ne i,\ r_{ij}<r_c}q_iq_j\left(\frac1{r_{ij}}-\frac1{r_c}\right)-\frac1{2r_c}\sum_iq_i^2 ,
\label{neutral}
$$

the shifted Coulomb potential plus a self term from the compensating charge of $i$ itself. Shifting the Coulomb potential so that it vanishes at $r_c$ is therefore the same as neutralizing the cutoff sphere.

**Damping (Wolf method).** The neutralized sum still converges slowly, because the bare $1/r$ is long ranged. Replacing it by the damped $\operatorname{erfc}(\kappa r)/r$, the real-space Ewald interaction of [[ewald-summation]], and neutralizing in the same way gives

$$
V_W=\frac12\sum_i\sum_{j\ne i,\ r_{ij}<r_c}q_iq_j\left[\frac{\operatorname{erfc}(\kappa r_{ij})}{r_{ij}}-\frac{\operatorname{erfc}(\kappa r_c)}{r_c}\right]
-\left[\frac{\operatorname{erfc}(\kappa r_c)}{2r_c}+\frac{\kappa}{\sqrt\pi}\right]\sum_iq_i^2 .
\label{wolf}
$$

The $\kappa/\sqrt\pi$ term is the Ewald self term. Comparing with the Ewald total, $V_W$ is the Ewald energy minus its reciprocal-space part. It converges to the right answer if $\kappa$ is small enough that $V_{\rm recip}$ is negligible, and the cutoff large enough that $\operatorname{erfc}(\kappa r_c)$ is small; the two requirements compete. The force from Eq. [[#wolf]] is discontinuous at $r_c$; for molecular dynamics the force is also shifted to zero there (damped shifted force).

## Charge groups

For neutral molecules represented by partial charges, cutting individual charge–charge pairs at $r_c$ splits molecules: one end of a molecule interacts with a charge and the other does not, which creates a net charge in the cutoff sphere from neutral molecules. The cure is to cut whole **charge groups**: either all charges of groups $I$ and $J$ interact, or none do, depending on the distance between group centres $R_{IJ}$. A group is a whole small molecule (a water molecule) or a neutral fragment of a large one.

## The reaction field

Beyond the cutoff, treat the liquid as a continuum of permittivity $\epsilon_{\rm RF}$. For a point dipole $\mathbf M$ at the centre of a spherical cavity of radius $r_c$, the polarized continuum produces a uniform field in the cavity,

$$
\mathbf E_{\rm RF}=\frac{2(\epsilon_{\rm RF}-1)}{2\epsilon_{\rm RF}+1}\frac{\mathbf M}{r_c^3}
\label{onsager}
$$

([[local-field-clausius-mossotti-and-reaction-field]]). For molecule $I$, $\mathbf M$ is the total dipole of the groups in its cutoff sphere, itself included, and its energy in the reaction field is $-\tfrac12\boldsymbol\mu_I\cdot\mathbf E_{\rm RF}$.

**Pair form.** With $k_{\rm rf}=\dfrac{\epsilon_{\rm RF}-1}{(2\epsilon_{\rm RF}+1)r_c^3}$ the reaction-field energy of all molecules is

$$
-\frac12\sum_I\boldsymbol\mu_I\cdot\mathbf E_{{\rm RF},I}=-k_{\rm rf}\sum_I\mu_I^2-2k_{\rm rf}\sum_{I<J,\ R_{IJ}<r_c}\boldsymbol\mu_I\cdot\boldsymbol\mu_J .
$$

For neutral groups the dipole product can be written as a sum over charge pairs: $\sum_{a\in I}\sum_{b\in J}q_aq_b|\mathbf r_a-\mathbf r_b|^2=\sum_{a,b}q_aq_b(r_a^2+r_b^2-2\mathbf r_a\cdot\mathbf r_b)=-2\boldsymbol\mu_I\cdot\boldsymbol\mu_J$, because $\sum_bq_b=0$ removes the first two terms. Hence the intermolecular reaction field is exactly a pair potential added to the Coulomb term:

$$
v_{\rm RF}(r)=q_aq_b\left(\frac1r+k_{\rm rf}r^2-c_{\rm rf}\right),\qquad
c_{\rm rf}=\frac1{r_c}+k_{\rm rf}r_c^2=\frac{3\epsilon_{\rm RF}}{(2\epsilon_{\rm RF}+1)r_c},
\label{rfpair}
$$

applied to all charge pairs of groups with $R_{IJ}<r_c$. The constant $c_{\rm rf}$ makes $v_{\rm RF}(r_c)=0$ and cancels for neutral groups; the term $-k_{\rm rf}\mu_I^2$ is a constant for rigid molecules. The force at the cutoff is

$$
\frac{dv_{\rm RF}}{dr}\Big|_{r_c}=q_aq_b\left(-\frac1{r_c^2}+2k_{\rm rf}r_c\right)=-\frac{3\,q_aq_b}{(2\epsilon_{\rm RF}+1)r_c^2},
\label{rfforce}
$$

small for a high-permittivity solvent and zero for a conductor, $\epsilon_{\rm RF}\to\infty$. The reaction field thus acts as a physically motivated force-shifting. $\epsilon_{\rm RF}=1$ gives the plain group cutoff. Thermodynamic properties are insensitive to the exact $\epsilon_{\rm RF}$ once it is large.

In molecular dynamics, groups entering and leaving the cavity still cause small energy jumps; tapering the interactions over the last few per cent of $r_c$ removes them. With ions in the continuum, a generalized reaction field adds Debye screening.

## Which scheme to use

- **Ionic systems** (melts, ionic liquids, concentrated electrolytes): Ewald for up to about $10^3$ charges, a mesh method beyond ([[particle-mesh-ewald-and-pppm]]). A plain cutoff is never acceptable.
- **Neutral molecules in water**, including biomolecules: reaction-field or damped-shifted-force truncation with charge groups reproduces the structure and thermodynamics of Ewald simulations well for cutoffs of about 1 nm and more; mesh Ewald remains the standard when cost allows.
- **Dielectric properties** depend on the boundary condition used in the simulation, Ewald or reaction field, and must be computed with the matching fluctuation formula.
- **Interfaces and slabs** need methods built for their geometry; the reaction field assumes a homogeneous continuum.

## Worked examples

!!! example "Truncated sums for the NaCl crystal"
    Madelung constant (exact 1.7475646) from sums over all ions within $r_c$ of each ion, $r_{nn}$ the nearest-neighbour distance:

    | $r_c/r_{nn}$ | plain truncation | neutralized ($\kappa=0$) | Wolf, $\kappa r_{nn}=0.5$ | Wolf, $\kappa r_{nn}=1$ |
    |---|---|---|---|---|
    | 2.0 | −0.866 | 1.6335 | 1.6893 | 1.749829 |
    | 3.0 | 5.826 | 1.4927 | 1.7012 | 1.749580 |
    | 4.0 | −4.509 | 1.7413 | 1.7497 | 1.749635 |
    | 5.0 | 5.246 | 1.8458 | 1.7481 | 1.749635 |
    | 6.0 | 3.006 | 1.8397 | 1.747585 | 1.749635 |
    | 8.0 | 0.103 | 1.7278 | 1.747565 | 1.749635 |

    - **Plain truncation** is meaningless, even in sign.
    - **Neutralization** brings the values near the right one but they still wander by ±0.1.
    - **Wolf with $\kappa r_{nn}=1$** converges fast, but to 1.749635, not to the Madelung constant. The difference, 0.002070, is exactly the neglected reciprocal-space energy: in the Ewald calculation at the same $\kappa$, $V_{\rm recip}=+0.016567$ per cell, which is $0.016567\times r_{nn}/4=0.002071$ in $\alpha$.
    - **Wolf with $\kappa r_{nn}=0.5$**, where the reciprocal part is negligible, converges to 1.747565 but needs $r_c\approx8r_{nn}$.

!!! example "A dipolar liquid: reaction field against Ewald"
    256 rigid molecules, each a Lennard-Jones centre ($\sigma=\varepsilon=1$, cut and shifted at 2.5) carrying charges $\pm4.714$ at $\pm0.15\sigma$ along its axis ($\mu^{*2}=\mu^2/\varepsilon\sigma^3=2$), at $\rho^*=0.8$, $T^*=1.5$, $L=6.840$. Sampled by Metropolis Monte Carlo ([[metropolis-algorithm-and-detailed-balance]]) with the reaction field, $\epsilon_{\rm RF}\to\infty$, group cutoff $r_c=L/2$: 2500 sweeps of translation-rotation moves, acceptance 0.44, 80 configurations after 500 sweeps. Electrostatic energy per molecule of the same configurations:

    | scheme | mean $U/N$ | mean difference from Ewald | rms difference |
    |---|---|---|---|
    | Ewald, tin-foil ($\epsilon_s=\infty$), reference | −2.4182 | 0 | 0 |
    | Ewald, vacuum ($\epsilon_s=1$) | −2.3939 | +0.0243 | 0.0303 |
    | reaction field, $\epsilon_{\rm RF}=\infty$ | −2.4063 | +0.0119 | 0.0144 |
    | reaction field, $\epsilon_{\rm RF}=80$ | −2.4060 | +0.0122 | 0.0147 |
    | reaction field, $\epsilon_{\rm RF}=10$ | −2.4034 | +0.0148 | 0.0169 |
    | group cutoff ($\epsilon_{\rm RF}=1$) | −2.3860 | +0.0321 | 0.0372 |
    | site–site shifted Coulomb, no groups | −2.4187 | −0.0005 | 0.0350 |

    (standard error of each mean about 0.008; the differences, computed on the same configurations, are much more precise). The conducting reaction field is within 0.5 % of Ewald, and any $\epsilon_{\rm RF}\ge10$ is nearly as good; the plain group cutoff is 1.3 % off. The site–site shifted sum agrees on average but is wrong configuration by configuration (rms 0.035), the signature of molecules split by the cutoff. The vacuum boundary raises the energy by $2\pi\langle|\mathbf M|^2\rangle/3VN=0.0243$, with $\langle|\mathbf M|^2\rangle/N\mu^2=1.86\pm0.16$, the box Kirkwood factor.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 6.1 (why spherical truncation fails for ions), Sec. 6.4 (neutralization by shifting the Coulomb force, Adams' comparison with Ewald; the Wolf damped potential and energy, Eqs. (6.51)–(6.52); smoothed forces; isotropic periodic sums, Eqs. (6.53)–(6.59); force matching, Eqs. (6.60)–(6.61)), Sec. 6.5 (the Onsager reaction field, Eq. (6.62), Fig. 6.5; energy $-\tfrac12\boldsymbol\mu_i\cdot\mathbf E_i$; tapering, Eq. (6.63); charge groups and the charge form, Eqs. (6.64)–(6.65); insensitivity to $\epsilon_s$; the generalized reaction field with ions, Eqs. (6.66)–(6.69)), Sec. 6.10 (which scheme to use; Table 6.2, comparing Ewald and truncation methods for Na⁺ in water). The neutralization argument for Eq. [[#neutral]], the identification of Wolf's energy with Ewald minus its reciprocal part, the derivation of the pair form Eq. [[#rfpair]] from the dipolar reaction field, and the cutoff force Eq. [[#rfforce]] are written here; for neutral groups the constant $c_{\rm rf}$ cancels, and the general constant of A&T's Eq. (6.65c), which also covers charged groups, is not used here. Calculations in `Claude outputs/part7_molecular_simulation_batch4b.py`, section I, with the Ewald routines in `Claude outputs/md_lib.py`.
