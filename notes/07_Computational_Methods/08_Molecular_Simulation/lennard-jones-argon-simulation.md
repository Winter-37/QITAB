---
id: lennard-jones-argon-simulation
title: Lennard-Jones argon from start to finish - choosing the model and the state, NPT Monte Carlo for the density, the enthalpy of vaporization with a second-virial vapour, molecular dynamics for diffusion with a finite-size correction, and comparison with experiment
summary: A complete simulation study of liquid argon with the Lennard-Jones potential (ε/k_B = 120 K, σ = 0.34 nm), assembling the methods of the chapter. Isothermal–isobaric Monte Carlo at atmospheric pressure with a 3σ cutoff and long-range corrections gives the liquid density, checked through the pressure of the sampled model including the impulsive cutoff term. The enthalpy of vaporization follows from the liquid energy and a second-virial description of the vapour. Microcanonical molecular dynamics at the computed density, at two system sizes with the hydrodynamic correction, gives the self-diffusion coefficient. Converted to SI units, the model gives 1.418 g/cm³ at 85 K (experiment 1.410), ΔH_vap = 6.65 kJ/mol at the normal boiling point (experiment 6.44) and D = 1.9 × 10⁻⁵ cm²/s near the triple point (experiment 2.07 × 10⁻⁵): 0.6 %, 3 % and about 10 % off.
status: in-progress
kind: comparison
level: intermediate
tags: [lennard-jones, liquid-argon, npt-monte-carlo, enthalpy-of-vaporization, second-virial-coefficient, diffusion-coefficient, finite-size-effects, long-range-correction, reduced-units, model-validation, molecular-simulation]
prerequisites: [npt-and-grand-canonical-monte-carlo, diffusion-msd-and-velocity-autocorrelation, periodic-boundary-conditions-and-cutoffs]
related: [force-fields-and-model-potentials, block-averaging-and-statistical-errors, radial-distribution-function-and-structure, metropolis-algorithm-and-detailed-balance]
key: dhvap
order: 140
date: 2026-12-03
---

## Introduction

The previous sections each isolated one technique. A real study chains them: choose a model and a state point, sample the right ensemble, compute properties with error bars, correct for the finite system, convert to physical units, and compare with experiment. Liquid argon is the classic test case, because its atoms are spherical, quantum effects are small at 85 K, and the Lennard-Jones potential was historically fitted to it.

**The familiar picture.** [[force-fields-and-model-potentials]] gave argon's reduced units and noted that the parameters $\varepsilon/k_B=120$ K, $\sigma=0.34$ nm are **effective**: they absorb many-body effects and are not the pair potential of two isolated atoms. How well they reproduce the real liquid is an empirical question, answered here.

**The result.** At atmospheric pressure near the triple point the model reproduces the **density** of liquid argon to better than 1 %, overestimates the **enthalpy of vaporization** by 3 %, and underestimates the **self-diffusion coefficient** by about 10 % once the box-size correction is applied. Each comparison needs one specific technical step: the pressure check of the sampled model, the non-ideality of the vapour, and the hydrodynamic finite-size correction.

**How this note gets there.** It fixes the model and the experimental states, describes the three calculations and their checks, and tabulates the comparison.

## Model and states

- **Potential.** Lennard-Jones with $\varepsilon/k_B=120$ K, $\sigma=0.340$ nm, $m=39.948$ u. Units: $\tau=2.151$ ps, $\varepsilon/\sigma^3=42.15$ MPa, density unit $m/\sigma^3=1.6877$ g/cm³.
- **Cutoff.** For thermodynamics the potential is truncated at $r_c=3\sigma$ and the long-range corrections are included in the energy at every volume ([[periodic-boundary-conditions-and-cutoffs]]); this approximates the untruncated model. For dynamics the same cutoff is used with the potential shifted, which leaves the forces unchanged.
- **States.** 85 K and 100 kPa (density); the normal boiling point, 87.28 K and 101.325 kPa (enthalpy of vaporization); 84.31 K and 87.7 kPa (diffusion), the conditions of the experiment compared with. In reduced units the pressures are $P^*\approx0.002$, effectively zero for a liquid.

## Density from isothermal–isobaric Monte Carlo

256 atoms; per sweep, 256 displacements and one $\ln V$ move ([[npt-and-grand-canonical-monte-carlo]]); 8000 sweeps after 2000, the first 300 at $T^*=2$ to melt the starting lattice.

**Checking the pressure.** The sampled model has energy $U_{\rm trunc}+Ne_{\rm LRC}(\rho)$. Its pressure is the virial of the truncated forces, plus the impulsive term of the energy step at $r_c$, $\tfrac{2\pi}3\rho^2r_c^3v(r_c)g(r_c)$, plus $-\partial(Ne_{\rm LRC})/\partial V=\rho e_{\rm LRC}$. Integrating the usual long-range pressure correction by parts shows that it equals $\rho e_{\rm LRC}+\tfrac{2\pi}3\rho^2r_c^3v(r_c)$, so the virial plus that correction differs from the model's pressure by $\tfrac{2\pi}3\rho^2r_c^3v(r_c)[g(r_c)-1]$. At $3\sigma$, $g(r_c)\approx1.11$, not 1, and this term is $-0.024$ in $P^*$, ten times the imposed pressure. With all terms included the averages agree with the imposed pressure within about 2 standard errors (table below).

## Enthalpy of vaporization

At coexistence, $\Delta H_{\rm vap}=H_{\rm gas}-H_{\rm liq}$ per atom. The kinetic energies cancel. For the liquid, $H/N=\tfrac32k_BT+U/N+P/\rho$. For the vapour at low pressure, the second-virial equation of state $PV/Nk_BT=1+B_2P/k_BT$ gives $H/N=\tfrac52k_BT+P\,(B_2-T\,dB_2/dT)$. Hence

$$
\Delta H_{\rm vap}\approx k_BT-\frac{U_{\rm liq}}N-\frac P{\rho_{\rm liq}}+P\left(B_2-T\frac{dB_2}{dT}\right),
\qquad B_2(T)=-2\pi\int_0^\infty\left(e^{-v(r)/k_BT}-1\right)r^2dr ,
\label{dhvap}
$$

with $B_2$ of the full Lennard-Jones potential computed by quadrature. Vapour–liquid coexistence is not simulated here; the liquid is simulated at the experimental boiling temperature and pressure, which is sufficient because $\Delta H_{\rm vap}$ depends only weakly on the exact pressure.

## Diffusion from molecular dynamics

Microcanonical runs at the density found at 84.31 K, velocity Verlet with $\delta t=0.005\tau$ (10.8 fs), $150\tau$ (320 ps) after melting and equilibration: two runs of 256 atoms and one of 864. $D_L$ is the slope of the mean-square displacement between 2 and $8\tau$, split into thirds for errors ([[diffusion-msd-and-velocity-autocorrelation]]). The finite-size correction $\xi k_BT/(6\pi\eta L)$ uses the shear viscosity $\eta^*\approx3.2$ obtained from the size dependence of $D$ at the neighbouring state point in that note.

## Results

!!! example "Liquid argon: Lennard-Jones model against experiment"
    **Simulation outputs** (reduced units; errors by blocking):

    | state | $\langle\rho^*\rangle$ | $\langle U\rangle/N\varepsilon$ | pressure of the sampled model | $g(r_c)$ |
    |---|---|---|---|---|
    | 85 K, 100 kPa ($P^*=0.0024$) | 0.8402(8) | −6.071(7) | 0.008(13) | 1.109 |
    | 87.28 K, 101.325 kPa ($P^*=0.0024$) | 0.8327(10) | −6.001(8) | 0.014(12) | 1.102 |
    | 84.31 K, 87.7 kPa ($P^*=0.0021$) | 0.8447(9) | −6.111(8) | −0.018(11) | 1.115 |

    **Enthalpy of vaporization at 87.28 K.** $B_2^*=-9.23$ and $T\,dB_2^*/dT=16.08$ at $T^*=0.7273$; the vapour non-ideality term is $-0.061\varepsilon$. Eq. [[#dhvap]] gives $6.665\varepsilon$; with an ideal vapour it would be $6.726\varepsilon$.

    **Diffusion at $\rho^*=0.8447$.** $D_L^*=0.0290(3)$ for 256 atoms ($T_{\rm kin}=85.2$ K average of two runs) and $0.0318(2)$ for 864 atoms ($T_{\rm kin}=84.7$ K): the 10 % size effect seen before. Corrected with $\eta^*=3.2$, the two sizes give $D_\infty^*=0.0339$ and $0.0351$; the larger system, with the smaller correction, is the more reliable. Varying $\eta^*$ over its uncertainty (2.9–3.7) moves the 864-atom value between 0.0347 and 0.0355.

    **Comparison with experiment** ($D^*=1$ corresponds to $5.373\times10^{-4}$ cm²/s):

    | property | Lennard-Jones model | published experiment | deviation |
    |---|---|---|---|
    | density, 85 K, 100 kPa | 1.418(1) g/cm³ | 1.410 g/cm³ | +0.6 % |
    | $\Delta H_{\rm vap}$ at the normal boiling point | 6.65(1) kJ/mol | 6.44 kJ/mol (161.1 kJ/kg) | +3.3 % |
    | self-diffusion, 84.3 K | $1.89(2)\times10^{-5}$ cm²/s | $2.07(6)\times10^{-5}$ cm²/s | −9 % |

    The density, to which effective parameters are sensitive, is reproduced closely. The liquid is slightly over-bound (larger $\Delta H_{\rm vap}$) and slightly too sluggish (smaller $D$), consistent with each other. The quoted model errors are statistical only; the diffusion coefficient also carries the uncertainty of the viscosity used in the correction (±1 %) and the 0.4 K higher temperature of the simulation (which, if anything, raises $D$).

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 1.3 (argon Lennard-Jones parameters), Sec. 2.8 (long-range corrections), Sec. 4.5 (NPT Monte Carlo, including tail corrections at every volume and the virial pressure check). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 6.6.1 (virial expansion, $B_2$ as an integral over the pair potential, Eq. (6.26)). Published experimental values: liquid density 1.410 g/cm³ at 85 K and 100 kPa, and latent heat of vaporization 161.1 kJ/kg at the normal boiling point, as tabulated in the review "Status and New Ideas Regarding Liquid Argon Detectors", arXiv:1307.6918 (to verify against a primary thermophysical-property source); normal boiling point 87.28 K from the NIST Index of Semiconductor Process Gases; self-diffusion $(2.07\pm0.06)\times10^{-5}$ cm²/s at $84.31\pm0.13$ K and $658\pm12$ mmHg from "Self-Diffusion in Liquid Argon", *J. Chem. Phys.* **25**, 422–425 (1956), doi:10.1063/1.1742938 (capillary method; authors to verify). The pressure of the sampled truncated model, Eq. [[#dhvap]] with the second-virial vapour, and the conversions are derived here. Calculations in `Claude outputs/part7_molecular_simulation_batch5b.py`, section T, with routines in `Claude outputs/md_lib.py`.
