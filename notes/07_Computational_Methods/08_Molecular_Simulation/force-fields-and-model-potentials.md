---
id: force-fields-and-model-potentials
title: Force fields and model potentials - the many-body expansion, effective pair potentials, Lennard-Jones and reduced units, the class I force field, combining rules, and the argon dimer from CCSD(T)
summary: A classical simulation replaces the Born–Oppenheimer surface by an analytic potential. The many-body expansion writes it as pair, triplet and higher terms; in practice the pair term is kept and made effective, absorbing the average many-body effects. The Lennard-Jones 12–6 potential has its minimum −ε at 2^{1/6}σ, and in reduced units (σ, ε, m) all Lennard-Jones fluids are the same: one simulation serves argon, krypton and methane. Molecular force fields add harmonic bonds and angles, cosine torsions, partial-charge Coulomb terms and Lorentz–Berthelot cross parameters. Worked examples: argon reduced units (τ = 2.15 ps, a 10.8 fs step), the CCSD(T) counterpoise-corrected argon dimer curve compared with the effective Lennard-Jones potential and with the published pair potential, and an Ar–Kr cross term.
status: in-progress
kind: theory
level: intermediate
tags: [force-field, lennard-jones, pair-potential, many-body-expansion, effective-potential, reduced-units, combining-rules, lorentz-berthelot, argon-dimer, dispersion, partial-charges, molecular-mechanics, molecular-simulation]
prerequisites: [born-oppenheimer-approximation, basis-set-superposition-error]
related: [polarizabilities-and-dispersion-coefficients, perturbative-triples-cc2-cc3, harmonic-vibrational-analysis, hamiltonian-mechanics-and-phase-space, statistical-ensembles-and-partition-functions]
key: ff
order: 10
date: 2026-12-02
---

## Introduction

Molecular dynamics and Monte Carlo need the energy of a configuration of thousands of atoms, millions of times. Even the cheapest electronic-structure method cannot supply that, so classical simulation replaces the Born–Oppenheimer potential-energy surface by a cheap analytic function of the nuclear positions: a **force field**. Everything a simulation predicts, from the density of a liquid to the folding of a protein, is a property of this function.

**The familiar picture.** The Born–Oppenheimer approximation already separates electrons from nuclei: the nuclei move on a surface $V(\mathbf r_1,\dots,\mathbf r_N)$ obtained by solving the electronic problem at fixed geometry. A diatomic has a one-dimensional curve with a minimum at the bond length; two rare-gas atoms have a shallow well a few hundred kelvin deep, attractive at long range through dispersion and repulsive at short range through the Pauli principle.

**The result.** The surface is expanded in **pair**, **triplet** and higher terms. Simulations usually keep only pairs and choose them as **effective pair potentials**, which absorb the average many-body effects of the dense phase. The **Lennard-Jones potential** describes a rare-gas pair with two parameters, a length $\sigma$ and an energy $\varepsilon$; measured in these **reduced units**, all Lennard-Jones fluids are the same. A **class I force field** adds harmonic bonds and angles, periodic torsions and Coulomb interactions between partial charges, with cross parameters from **combining rules**.

**How this note gets there.** It writes the many-body expansion and defines the effective pair potential, analyses the Lennard-Jones function and the reduced units, assembles the molecular force field term by term, and states where the parameters come from. The examples convert argon to reduced units, compare a CCSD(T) argon-dimer curve with Lennard-Jones, and form a cross term.

## Notation

- $N$ atoms at positions $\mathbf r_i$ with masses $m_i$; $\mathbf r_{ij}=\mathbf r_i-\mathbf r_j$, $r_{ij}=|\mathbf r_{ij}|$.
- $V$ is the potential energy of a configuration; $v_1, v_2, v_3$ are one-, two- and three-body terms; $v(r)$ is a spherical pair potential.
- $\varepsilon$ (energy) and $\sigma$ (length) are Lennard-Jones parameters; $k_B$ is Boltzmann's constant.
- Reduced quantities carry a star: $r^*=r/\sigma$, $T^*=k_BT/\varepsilon$, $\rho^*=\rho\sigma^3$ with $\rho=N/V_{\rm box}$.
- $q_i$ are partial charges, $\epsilon_0$ the vacuum permittivity.

## The many-body expansion

The potential energy of $N$ atoms is a function of all positions. It can always be organized as

$$
V(\mathbf r_1,\dots,\mathbf r_N)=\sum_i v_1(\mathbf r_i)+\sum_i\sum_{j>i}v_2(\mathbf r_i,\mathbf r_j)+\sum_i\sum_{j>i}\sum_{k>j}v_3(\mathbf r_i,\mathbf r_j,\mathbf r_k)+\cdots
\label{manybody}
$$

where $v_1$ is an external field (a container wall, an applied field), $v_2$ is the interaction of an isolated pair, $v_3$ the correction when a third atom is present, and so on. The expansion is exact if carried to $N$ bodies; it is useful because the terms decrease. For rare gases the leading three-body term is the **triple-dipole (Axilrod–Teller) dispersion**, and in solid argon three-body terms are estimated at up to about 10 % of the lattice energy.

Computing $v_3$ for every triplet costs $O(N^3)$ per configuration, which is rarely affordable. Instead one writes

$$
V\approx\sum_i v_1(\mathbf r_i)+\sum_i\sum_{j>i}v_2^{\rm eff}(r_{ij}),
\label{effpair}
$$

with an **effective pair potential** $v_2^{\rm eff}$ whose parameters are fitted to properties of the condensed phase. It includes the average three-body effects, and therefore differs from the true pair potential $v_2$ of two isolated atoms; it may depend weakly on density and temperature.

## The Lennard-Jones potential

The standard model for a pair of closed-shell atoms is

$$
v_{\rm LJ}(r)=4\varepsilon\left[\left(\frac{\sigma}{r}\right)^{12}-\left(\frac{\sigma}{r}\right)^{6}\right].
\label{lj}
$$

The $r^{-6}$ term is the leading dispersion attraction, $-C_6/r^6$ with $C_6=4\varepsilon\sigma^6$, derived from second-order perturbation theory in [[polarizabilities-and-dispersion-coefficients]]. The $r^{-12}$ term models Pauli repulsion; its power has no physical derivation (the true repulsion is closer to exponential) and is chosen because it is steep and is the square of $r^{-6}$, which made it cheap to evaluate.

**Shape.** $v_{\rm LJ}(\sigma)=0$, so $\sigma$ is the distance at which the potential crosses zero. Setting $dv/dr=0$,

$$
\frac{dv_{\rm LJ}}{dr}=-\frac{24\varepsilon}{r}\left[2\left(\frac{\sigma}{r}\right)^{12}-\left(\frac{\sigma}{r}\right)^{6}\right]=0
\;\Rightarrow\;
r_{\rm min}=2^{1/6}\sigma\approx1.1225\,\sigma,\qquad v_{\rm LJ}(r_{\rm min})=-\varepsilon .
\label{ljmin}
$$

The force on atom $i$ from atom $j$ is $\mathbf f_{ij}=-\nabla_{\mathbf r_i}v(r_{ij})=-\dfrac{dv}{dr}\dfrac{\mathbf r_{ij}}{r_{ij}}$, which for Lennard-Jones is

$$
\mathbf f_{ij}=\frac{24\varepsilon}{r_{ij}^2}\left[2\left(\frac{\sigma}{r_{ij}}\right)^{12}-\left(\frac{\sigma}{r_{ij}}\right)^{6}\right]\mathbf r_{ij}.
\label{ljforce}
$$

Only even powers of $r_{ij}$ appear, so no square root is needed. The pair contribution to the pressure is the **pair virial** $w(r)=-r\,dv/dr$; the virial route to the pressure is derived in [[statistical-ensembles-and-partition-functions]].

**Typical values.** For argon, $\varepsilon/k_B\approx120$ K and $\sigma\approx0.34$ nm are the usual effective parameters.

## Reduced units and corresponding states

Take $\sigma$, $\varepsilon$ and the atomic mass $m$ as the units of length, energy and mass. Every other unit follows by dimensional analysis:

$$
\tau=\sigma\sqrt{m/\varepsilon}\ \ (\text{time}),\qquad
T^*=\frac{k_BT}{\varepsilon},\qquad
\rho^*=\rho\sigma^3,\qquad
P^*=\frac{P\sigma^3}{\varepsilon},\qquad
t^*=\frac{t}{\tau}.
\label{reduced}
$$

Written in these units, Newton's equations for a Lennard-Jones system contain no parameters: $d^2\mathbf r_i^*/dt^{*2}=-\nabla^*_iV^*$ with $V^*=4\sum_{i<j}(r_{ij}^{*-12}-r_{ij}^{*-6})$. Two Lennard-Jones substances at the same $(T^*,\rho^*)$ therefore have identical reduced properties. This is a law of **corresponding states**, and it means that one simulation at a given $(T^*,\rho^*)$ describes argon, krypton or methane at different absolute conditions. It also keeps the numbers of order one, which makes errors visible.

The state point $\rho^*=0.8442$, $T^*=0.722$, close to the Lennard-Jones triple point, is a standard test of liquid simulations and is used throughout this chapter.

## Molecular force fields

For molecules the potential is written in terms of the bonded structure. A **class I** force field has the form

$$
\begin{aligned}
V={}&\sum_{\rm bonds}\tfrac12k_r(r_{ij}-r_0)^2+\sum_{\rm angles}\tfrac12k_\theta(\theta_{ijk}-\theta_0)^2
+\sum_{\rm torsions}\sum_n k_{\phi,n}\left[\cos(n\phi_{ijkl}+\delta_n)+1\right]\\
&+\sum_{\rm non\text{-}bonded\ pairs}\left[\frac{q_iq_j}{4\pi\epsilon_0r_{ij}}+\frac{A_{ij}}{r_{ij}^{12}}-\frac{B_{ij}}{r_{ij}^{6}}\right].
\end{aligned}
\label{ff}
$$

- **Bonds.** One harmonic term for each pair of directly bonded atoms, with force constant $k_r$ and reference length $r_0$. It is accurate only near $r_0$ and cannot describe bond breaking; some force fields use a Morse function, and many replace the stiffest bonds by rigid constraints ([[constraint-dynamics-shake-and-rattle]]).
- **Angles.** One term for each triple $i$–$j$–$k$ of connected atoms.
- **Torsions.** For each sequence $i$–$j$–$k$–$l$ of bonded atoms, a short Fourier series in the dihedral angle $\phi$; the multiplicity $n$ is the number of minima in a full rotation about the $j$–$k$ bond. **Improper torsions**, defined by four atoms not all bonded in sequence, keep $sp^2$ centres planar.
- **Non-bonded terms.** Coulomb interactions between **partial charges** and a 12–6 repulsion–dispersion term, between molecules and within a molecule. Pairs separated by one or two bonds (1–2 and 1–3 pairs) are excluded, because the bond and angle terms already describe them. Pairs separated by three bonds (1–4 pairs) are often included with scaled parameters.

The parameters $\{k_r,r_0,k_\theta,\theta_0,k_{\phi,n},\delta_n,q_i,A_{ij},B_{ij}\}$ depend on **atom types**, which distinguish chemical environments (a carbonyl carbon from an aliphatic one). **Class II** force fields add anharmonic and cross terms such as a bond–angle coupling $k_{\theta r}(\theta-\theta_0)(r-r_0)$; **class III** force fields add polarizability, multipoles or, in reactive force fields, bond orders.

**Combining rules.** Tabulating $A_{ij}$, $B_{ij}$ for every pair of atom types is impractical. For unlike atoms the **Lorentz–Berthelot rules**

$$
\sigma_{ij}=\tfrac12(\sigma_{ii}+\sigma_{jj}),\qquad \varepsilon_{ij}=\sqrt{\varepsilon_{ii}\varepsilon_{jj}}
\label{lb}
$$

give the cross parameters from the like ones, with $A_{ij}=4\varepsilon_{ij}\sigma_{ij}^{12}$ and $B_{ij}=4\varepsilon_{ij}\sigma_{ij}^6$. The arithmetic mean of diameters is exact for hard spheres. For the dispersion coefficient, the London formula of [[polarizabilities-and-dispersion-coefficients]], $C_6^{AB}=\tfrac32\frac{\Delta E_A\Delta E_B}{\Delta E_A+\Delta E_B}\alpha_A\alpha_B$, gives $C_6^{AB}=\sqrt{C_6^{AA}C_6^{BB}}\;\frac{2\sqrt{\Delta E_A\Delta E_B}}{\Delta E_A+\Delta E_B}$: a geometric mean only when the two characteristic excitation energies $\Delta E$ are equal, and smaller otherwise. The geometric-mean rule for $\varepsilon$ is in that spirit. The $\varepsilon$ rule in particular is known to be inaccurate in many mixtures, and cross parameters are refitted when mixture properties matter.

**Other functional forms.** The **Buckingham** or exp-6 potential $v(r)=B\,e^{-Cr}-A/r^6$ has a more realistic exponential repulsion, but it turns over and falls to $-\infty$ at very short distances, so atoms that come too close collapse together; it needs a short-range safeguard. Bonds that must stretch far from $r_0$ use the **Morse** function $D_e\left[1-e^{-a(r-r_0)}\right]^2$ of [[diatomic-vibration-and-anharmonicity]].

**Rigid site models for water.** The simplest water models are rigid: one Lennard-Jones site on oxygen and three partial charges, on O and on each H, with no dispersion on hydrogen (the SPC, SPC/E and TIP3P families). The charges reproduce an effective condensed-phase dipole of 2.2–2.35 D, larger than that of an isolated molecule, which is the effective-potential idea of Eq. [[#effpair]] applied to polarization. A fourth negative charge on the H–O–H bisector gives the TIP4P family; two lone-pair charges give TIP5P. The geometry is held fixed by constraints ([[constraint-dynamics-shake-and-rattle]]).

**Long range.** The Coulomb term decays as $r^{-1}$ and the dispersion term as $r^{-6}$. The second can be truncated with a small correction; the first cannot, and needs Ewald-type methods ([[ewald-summation]]) or a reaction field ([[reaction-field-and-spherical-truncation]]).

## Where the parameters come from

Bonded parameters come from equilibrium geometries and vibrational frequencies (experiment or the Hessian of [[harmonic-vibrational-analysis]]), torsion parameters from rotational energy scans computed quantum mechanically, partial charges from fits to the electrostatic potential of the molecule, and the Lennard-Jones parameters from fits to liquid densities and enthalpies of vaporization. The last step is what makes the pair potential effective. Accurate ab initio pair potentials exist for small systems such as the rare-gas dimers; they are the reference against which effective potentials, and quantum-chemistry methods, can be judged.

## Worked examples

!!! example "Argon in reduced units"
    With $\varepsilon/k_B=120$ K, $\sigma=0.340$ nm and $m=39.948$ u (CODATA 2018 constants):

    | Quantity | Formula | Value |
    |---|---|---|
    | Energy unit | $\varepsilon N_A$ | 0.9977 kJ mol⁻¹ |
    | Time unit | $\tau=\sigma\sqrt{m/\varepsilon}$ | 2.1514 ps |
    | Time step $\delta t^*=0.005$ | $0.005\,\tau$ | 10.76 fs |
    | Pressure unit | $\varepsilon/\sigma^3$ | 42.15 MPa |
    | $\rho^*=0.8442$ | $\rho^* m/\sigma^3$ | 1.4248 g cm⁻³ (21.48 atoms nm⁻³) |
    | $T^*=0.722$ | $T^*\varepsilon/k_B$ | 86.6 K |

    The triple-point state of the model is therefore liquid argon near 87 K and 1.42 g cm⁻³. With $\sigma=0.341$ nm the time unit becomes 2.1577 ps and the density 1.4123 g cm⁻³: a 0.3 % change in $\sigma$ changes the density by 0.9 %, because $\rho\propto\sigma^{-3}$.

!!! example "The argon dimer: CCSD(T) versus Lennard-Jones"
    The Ar₂ interaction energy $\Delta E(R)=E_{\rm AB}(R)-2E_{\rm A}^{\rm (AB\ basis)}(R)$ was computed with frozen-core CCSD(T)/aug-cc-pVTZ and the counterpoise correction of [[basis-set-superposition-error]] (PySCF), at 15 distances from 3.2 to 7.0 Å. Energies in kelvin ($\Delta E/k_B$):

    | $R$/Å | CCSD(T) | LJ fitted to the CCSD(T) minimum | LJ, $\varepsilon/k_B=120$ K, $\sigma=3.40$ Å |
    |---|---|---|---|
    | 3.20 | 415.4 | 415.2 | 303.0 |
    | 3.40 | 72.4 | 59.3 | 0.0 |
    | 3.60 | −60.6 | −65.6 | −98.9 |
    | 3.80 | −99.7 | −100.1 | −119.9 |
    | 3.90 | −102.7 | −102.7 | −118.2 |
    | 4.00 | −100.0 | −100.4 | −112.8 |
    | 4.50 | −63.1 | −68.1 | −72.7 |
    | 5.00 | −34.5 | −40.7 | −42.8 |
    | 6.00 | −11.1 | −14.8 | −15.4 |
    | 7.00 | −4.2 | −6.0 | −6.2 |

    - **The computed curve.** Spline interpolation gives $r_{\rm min}=3.894$ Å and $D_e/k_B=102.67$ K (71.36 cm⁻¹); the zero crossing is at 3.483 Å, so $r_{\rm min}/\sigma=1.1178$, close to the Lennard-Jones ratio $2^{1/6}=1.1225$.
    - **Lennard-Jones shape.** A Lennard-Jones function with the same minimum ($\sigma=3.469$ Å, $\varepsilon/k_B=102.67$ K) follows the well to within about 1 K between 3.75 and 4.0 Å but is too attractive at long range: at 5–7 Å it overestimates the attraction by 18–42 %. Its $C_6=4\varepsilon\sigma^6=7.16\times10^5$ K Å⁶, while $-\Delta E\,R^6$ of the computed curve is $5.39$, $5.16$ and $4.95\times10^5$ K Å⁶ at 5, 6 and 7 Å (these still contain $R^{-8}$ and higher terms). A least-squares Lennard-Jones fit over $R\ge3.5$ Å gives $\sigma=3.479$ Å, $\varepsilon/k_B=101.1$ K, rms residual 2.8 K.
    - **Basis set.** At $R=3.75$ Å the interaction is −95.06 K with aug-cc-pVTZ and −117.36 K with aug-cc-pVQZ. Dispersion converges slowly with the basis, and the triple-zeta well is far from converged.
    - **Published reference.** A published pair potential converged in basis set and excitation level has $D_e=99.351$ cm⁻¹ = 142.94 K at $R=3.762$ Å. The aug-cc-pVTZ counterpoise-corrected curve recovers 72 % of the well depth, and its minimum lies 0.13 Å too far out.
    - **Effective versus true pair potential.** The effective argon parameters ($\varepsilon/k_B=120$ K, $r_{\rm min}=2^{1/6}\times3.40=3.816$ Å) describe a shallower well than the true pair potential (142.9 K at 3.76 Å). This is consistent with an effective potential that absorbs a net repulsive three-body contribution in the dense phase; the difference in functional form also contributes, so the comparison does not isolate the three-body term.

!!! example "A Lorentz–Berthelot cross term"
    With the effective parameters $\sigma_{\rm Ar}=3.41$ Å, $\varepsilon_{\rm Ar}/k_B=120$ K and $\sigma_{\rm Kr}=3.83$ Å, $\varepsilon_{\rm Kr}/k_B=164$ K, Eq. [[#lb]] gives $\sigma_{\rm ArKr}=3.620$ Å and $\varepsilon_{\rm ArKr}/k_B=\sqrt{120\times164}=140.3$ K.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 1.3 (the Hamiltonian, Eq. (1.2); Example 1.1 on rigid, flexible and polarizable water models, the effective dipole of 2.2–2.35 D, and the SPC, SPC/E, TIP3P, TIP4P, TIP4P/2005 and TIP5P families; the many-body expansion, Eq. (1.4); the Axilrod–Teller term and the estimate of up to 10 % of the argon lattice energy; effective pair potentials, Eq. (1.5); Lennard-Jones, Eq. (1.6), with $\varepsilon/k_B=120$ K and $\sigma=0.34$ nm for argon; Coulomb, Eq. (1.11)), Sec. 1.4.2 (Lorentz–Berthelot rules, Eq. (1.35), and their limitations), Sec. 1.5 (class I force fields, Eq. (1.37); exclusions and 1–4 scaling; atom types; class II cross terms, Eq. (1.38); class III; Table 1.2 of force fields; Morse bonds), Sec. 5.2.1 (the exp-6 form, Eq. (5.6)). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 6.2 (Lennard-Jones, Eq. (6.1); Table 6.1 of parameters: Ar 3.41 Å, 120 K; Kr 3.83 Å, 164 K), Sec. 6.3 (reduced units; the time unit is their Question 42; corresponding states is their Question 43). The force and minimum derivations are written here. The published argon pair potential is K. Patkowski and K. Szalewicz, "Argon pair potential at basis set and excitation limits", *J. Chem. Phys.* **133**, 094304 (2010), doi:10.1063/1.3478513; its $D_e=99.351$ cm⁻¹ at 3.762 Å is taken as quoted in J. Lang, M. Przybytek and M. Lesiuk, "Thermophysical properties of argon gas from improved two-body interaction potential", arXiv:2304.14719 (journal version to verify). All other numbers are computed in `Claude outputs/part7_molecular_simulation_batch4a.py`, section A (PySCF 2.15, CODATA 2018 constants); `Claude outputs/md_lib.py` holds the shared simulation routines of this chapter.
