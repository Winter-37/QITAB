---
id: water-box-simulation
title: A box of SPC/E water - rigid three-site molecules with RATTLE, Ewald electrostatics with intramolecular exclusions, the polarization correction to the energy, the oxygen–oxygen structure and the self-diffusion coefficient
summary: Molecular dynamics of 216 SPC/E water molecules at 298 K and 0.998 g/cm³, assembling constraints, smooth particle-mesh Ewald with excluded intramolecular pairs, and the stochastic velocity-rescaling thermostat. The configurational energy, −46.7 kJ/mol per molecule, becomes −41.5 kJ/mol after the self-polarization correction of the model, which reproduces the published SPC/E value. The O–O radial distribution function shows the tetrahedral second shell at 1.63 times the first-peak distance and about 4.5 first neighbours. Two independent 50 ps runs give self-diffusion coefficients 25 % apart, 2.48(31) × 10⁻⁹ m²/s on average in the 1.86 nm box and 2.95(31) × 10⁻⁹ m²/s with the hydrodynamic correction, within the spread of published SPC/E values; the halves of one run understate this error.
status: in-progress
kind: comparison
level: intermediate
tags: [water, spc-e, rigid-water-model, rattle, ewald, particle-mesh-ewald, excluded-pairs, polarization-correction, radial-distribution-function, diffusion-coefficient, yeh-hummer-correction, molecular-simulation]
prerequisites: [constraint-dynamics-shake-and-rattle, particle-mesh-ewald-and-pppm, thermostats, radial-distribution-function-and-structure, diffusion-msd-and-velocity-autocorrelation]
related: [lennard-jones-argon-simulation, force-fields-and-model-potentials, ewald-summation, block-averaging-and-statistical-errors]
key: epol
order: 150
date: 2026-12-06
---

## Introduction

Water is the solvent of chemistry and biology, and nearly every biomolecular simulation spends most of its time on water molecules. A water model must combine three ingredients that the argon liquid of [[lennard-jones-argon-simulation]] did not need: molecules with internal geometry, long-range electrostatics between partial charges, and an account of the polarization that a fixed-charge model leaves out.

**The familiar picture.** [[constraint-dynamics-shake-and-rattle]] kept bond lengths fixed, [[particle-mesh-ewald-and-pppm]] summed Coulomb interactions in a periodic box, and [[thermostats]] held the temperature. Here they act on the same system.

**The result.** The **SPC/E** model (extended simple point charge) is three charged sites in a rigid triangle with one Lennard-Jones centre on oxygen. Its charges give a dipole larger than that of an isolated molecule, mimicking the liquid's induced polarization; the energy cost of that distortion, the **polarization correction**, must be added before the energy is compared with experiment. With it, the simulation reproduces the published SPC/E energy, and the oxygen–oxygen structure shows the tetrahedral hydrogen-bond network.

**How this note gets there.** It specifies the model and the electrostatics with excluded pairs, derives the polarization correction, describes the run and its checks, and compares energy, structure and diffusion with published values.

## The SPC/E model

Three sites, O and two H, held rigid by three distance constraints:

| quantity | value |
|---|---|
| O–H distance, H–O–H angle | 0.1 nm, 109.47° (H–H distance 0.16330 nm) |
| charges $q_{\rm H}$, $q_{\rm O}=-2q_{\rm H}$ | $+0.4238e$, $-0.8476e$ |
| O–O Lennard-Jones $\sigma$, $\varepsilon$ | 0.316556 nm, 0.650170 kJ/mol |
| masses O, H | 15.9994 u, 1.008 u |

Lennard-Jones acts only between oxygens of different molecules. Within a molecule there are no non-bonded interactions at all: geometry is fixed by the constraints. The model dipole follows from the charges and geometry,

$$
\mu=2q_{\rm H}\,r_{\rm OH}\cos(\theta_{\rm HOH}/2)=2.351\ {\rm D}.
\label{dipole}
$$

## Electrostatics with excluded pairs

The Ewald sum of [[ewald-summation]] counts every pair of charges, including the O–H and H–H pairs of the same molecule, which must not interact. The real-space sum is therefore taken over intermolecular site pairs only, and the excluded pairs are removed from the reciprocal-space sum by the correction Eq. [[ewald-summation#excl]], one term $-q_aq_b\operatorname{erf}(\kappa d_{ab})/d_{ab}$ for each of the three pairs in each molecule. The self term is unchanged. The reciprocal part uses smooth particle-mesh Ewald.

Parameters: real-space cutoff 0.9 nm, $\kappa=3.556$ nm⁻¹ ($\kappa r_c=3.2$), mesh $K=24$ per side, B-spline order $p=6$. On the starting configuration of run 1 the reciprocal energy from SPME is 686.0899 kJ/mol against 686.0833 from the full $k$-space sum, and the rms force error is $3.9\times10^{-3}$ kJ mol⁻¹ nm⁻¹ against an rms force of 117. The O–O Lennard-Jones interaction is truncated at 0.9 nm with the long-range correction ($-0.251$ kJ/mol per molecule).

## The polarization correction

A fixed-charge model has a dipole $\mu$ larger than the gas-phase dipole $\mu_0$ in every configuration, including the gas. Treating the excess as induced by a field acting on a molecule of polarizability $\alpha$, creating the induced dipole $\mu-\mu_0$ costs the energy $(\mu-\mu_0)^2/2\alpha$, which the effective pair potential does not contain. When the simulated energy is compared with the experimental energy of the liquid relative to the gas, this cost is added per molecule:

$$
U_{\rm compare}=\frac{\langle U\rangle}{N}+E_{\rm pol},\qquad E_{\rm pol}=\frac{(\mu-\mu_0)^2}{2\alpha}.
\label{epol}
$$

With $\mu$ from Eq. [[#dipole]], $\mu_0=1.85$ D and $\alpha=1.608\times10^{-40}$ F m² (a polarizability volume of 1.445 Å³), $E_{\rm pol}=5.22$ kJ/mol. The SPC/E parameters were chosen with this term included; the older SPC model, without it, has a smaller dipole and is over-mobile.

## The run

216 molecules in a cubic box of 1.8638 nm (density 0.998 g/cm³) at 298.15 K, starting from a simple cubic lattice with random orientations.

- **Dynamics.** Velocity Verlet with SHAKE for the positions and RATTLE for the velocities, $\delta t=2$ fs. Three coupled constraints per molecule make the iteration slow: about 44 sweeps per step (43.8 and 43.6 in the two runs) to a relative tolerance of $10^{-10}$. SETTLE, the analytic solution for a rigid triangle, avoids the iteration.
- **Thermostat.** Stochastic velocity rescaling with $\tau=0.1$ ps and $6N-3$ degrees of freedom ([[thermostats]] Eq. [[thermostats#svr]]). It rescales all velocities by one factor, so it preserves the constraints and perturbs the dynamics little.
- **Schedule.** 1.5 ps relaxation from the lattice, 20 ps equilibration, a 2 ps microcanonical check, and 50 ps of production with frames every 0.1 ps. Two independent runs (seeds 298 and 299).
- **Energy conservation.** In the microcanonical check the total energy fluctuates by 0.0026 kJ/mol per molecule (rms) and drifts by +0.0010 kJ mol⁻¹ ps⁻¹ per molecule (run 2: 0.0023 and −0.0006), small against the per-molecule kinetic energy of 3.7 kJ/mol.

## Results

!!! example "SPC/E water at 298 K, two independent runs"
    The two runs start from different random orientations and velocities (seeds 298 and 299) and follow the same schedule.

    | quantity | run 1 | run 2 | mean (± half the difference) |
    |---|---|---|---|
    | $\langle T\rangle$ (K) | 298.98 | 298.13 | |
    | $\langle U\rangle/N$ (kJ/mol), blocking error | −46.61(5) | −46.81(4) | −46.71(10) |
    | $\langle U\rangle/N+E_{\rm pol}$ (kJ/mol) | −41.39 | −41.59 | −41.49(10) |
    | first peak of $g_{\rm OO}$: height, position (nm) | 3.05, 0.2725 | 3.06, 0.2725 | |
    | first minimum: height, position (nm) | 0.81, 0.3375 | 0.78, 0.3325 | |
    | second peak: height, position (nm) | 1.11, 0.4425 | 1.13, 0.4475 | |
    | ratio of second to first peak distance | 1.624 | 1.642 | 1.633(9) |
    | neighbours to the first minimum | 4.52 | 4.32 | 4.4(1) |
    | MSD at 1, 5, 10, 20 ps (nm²) | 0.0219, 0.0868, 0.1679, 0.3429 | 0.0201, 0.0748, 0.1408, 0.2718 | |
    | $D_{\rm PBC}$, slope 4–16 ps (10⁻⁹ m²/s) | 2.79 | 2.17 | 2.48(31) |
    | its two halves (10⁻⁹ m²/s) | 3.0, 2.8 | 2.1, 2.2 | |

    **Energy.** With Eq. [[#epol]] the mean is −41.49(10) kJ/mol; published SPC/E values are −41.5 and −41.4 kJ/mol.

    **Structure.** The ratio of second to first peak distance, 1.633(9), equals $\sqrt{8/3}=1.633$, the ratio of the O···O distances across and along an edge of a tetrahedron of hydrogen bonds. Integrating $4\pi\rho r^2g(r)$ to the first minimum gives about 4.4 neighbours, slightly more than the four of a perfect tetrahedral network; the value depends on the 0.005 nm bin that contains the minimum.

    **Diffusion and its error.** Each run's halves agree within 10 %, but the two runs differ by 25 %. The halves of one trajectory are correlated through its slow collective motions and understate the error; only independent runs show the real spread, about ±12 % for one 50 ps run of 216 molecules. The hydrodynamic correction Eq. [[diffusion-msd-and-velocity-autocorrelation#yh]] with $\xi=2.837297$, $L=1.8638$ nm and the published SPC/E viscosity 0.713 mPa s adds $0.47\times10^{-9}$ m²/s, giving $D_\infty=2.95(31)\times10^{-9}$ m²/s; with the viscosity of real water, 0.89 mPa s, it would add 0.37 × 10⁻⁹.

    | property | this simulation | published SPC/E | published experiment |
    |---|---|---|---|
    | $\langle U\rangle/N+E_{\rm pol}$ (kJ/mol) | −41.49(10) | −41.5, −41.4 | — |
    | $D$ (10⁻⁹ m²/s) | 2.48(31) in the 1.86 nm box; 2.95(31) corrected | 2.43(2); 2.15–2.6 in a compilation | 2.299 (25 °C) |

    The energy agrees with the published model value. The box-size value of $D$ lies inside the range of published SPC/E results, which come mostly from boxes of similar size; the corrected value is 1.7 standard errors above the published 2.43 × 10⁻⁹ m²/s. Both model values exceed the experimental 2.30 × 10⁻⁹ m²/s, consistent with the model's viscosity being 20 % below that of real water. Narrowing the error to a few percent would need roughly ten times as much sampling.

## Source

Model parameters from the NIST Standard Reference Simulation Website (SRSW), SPC/E water page, and H. J. C. Berendsen, J. R. Grigera and T. P. Straatsma, "The missing term in effective pair potentials", *J. Phys. Chem.* **91**, 6269–6271 (1987) (model definition and the polarization correction; the values of $\mu_0$ and $\alpha$ used in Eq. [[#epol]] to verify against the paper). Published SPC/E energies −41.5 and −41.4 kJ/mol and diffusion coefficients 2.15–2.6 × 10⁻⁹ m²/s as compiled in NISTIR 5778 (Mountain and Wallqvist, 1996). Published SPC/E diffusion coefficient $2.432(23)\times10^{-9}$ m²/s and shear viscosity $0.713(10)$ mPa s from G. Raabe and R. J. Sadus, "Molecular dynamics simulation of the effect of bond flexibility on the transport properties of water", *J. Chem. Phys.* **137**, 104512 (2012) (temperature 298 K and whether $D$ is size-corrected to verify). Experimental self-diffusion coefficient of water, $2.299\times10^{-9}$ m²/s at 25 °C: R. Mills, "Self-diffusion in normal and heavy water in the range 1–45°", *J. Phys. Chem.* **77**, 685 (1973). Real-water viscosity 0.89 mPa s at 25 °C (to verify against a primary source). Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.4 (constraints), Sec. 6.2 (Ewald sum), Sec. 6.3 (particle-mesh methods). The polarization correction as an induction energy, the excluded-pair bookkeeping and the tetrahedral ratio are derived here. Calculations in `Claude outputs/part7_molecular_simulation_batch5b.py`, section W, with routines in `Claude outputs/md_lib.py`; the second run is started with `WSEED=299`.
