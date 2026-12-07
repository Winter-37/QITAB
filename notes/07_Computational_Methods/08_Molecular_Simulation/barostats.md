---
id: barostats
title: Barostats - the isothermal–isobaric ensemble, the instantaneous pressure, Berendsen weak coupling, the Andersen piston and the Martyna–Tobias–Klein equations, flexible cells, and Monte Carlo volume moves
summary: Constant-pressure simulation lets the box volume fluctuate, with the isothermal–isobaric distribution V^N exp[−(U+PV)/k_BT] in scaled coordinates and volume fluctuations ⟨δV²⟩ = k_BT V κ_T. Berendsen weak coupling scales the box towards the target pressure; it gets the mean density right but suppresses the volume fluctuations. Andersen made the volume a dynamical variable with a piston mass; the Martyna–Tobias–Klein equations, combined with thermostat chains, generate the exact isothermal–isobaric ensemble, and the Parrinello–Rahman extension lets the box change shape. An exact and simple alternative combines thermostatted dynamics with Monte Carlo volume moves accepted with min[1, exp(−βΔU − βPΔV + (N+1)ln(V′/V))]. Worked example: a Lennard-Jones fluid at T* = 1.5, where both barostats reproduce the density from constant-volume runs, Monte Carlo volume moves give the compressibility of the equation of state (0.100 against 0.102), and Berendsen gives a third of it.
status: in-progress
kind: comparison
level: intermediate
tags: [barostat, isothermal-isobaric-ensemble, npt, berendsen-barostat, andersen-barostat, martyna-tobias-klein, parrinello-rahman, volume-fluctuations, compressibility, monte-carlo-volume-moves, molecular-dynamics]
prerequisites: [thermostats, fluctuations-and-response-functions]
related: [statistical-ensembles-and-partition-functions, npt-and-grand-canonical-monte-carlo, metropolis-algorithm-and-detailed-balance, periodic-boundary-conditions-and-cutoffs]
key: nptdist
order: 85
date: 2026-12-03
---

## Introduction

Densities of liquids, phase transitions and the structure of solids are measured at fixed pressure, not fixed volume. A constant-volume simulation at the wrong density is under stress, and an experimental density is often not known in advance. A **barostat** lets the simulation box change volume, and possibly shape, so that the pressure is controlled instead.

**The familiar picture.** A gas in a cylinder with a weighted piston: the piston moves until the internal pressure balances the external one, then oscillates about that position as molecules hit it. In the isothermal–isobaric ensemble ([[statistical-ensembles-and-partition-functions]]) the volume fluctuates, and the size of the fluctuations measures the compressibility ([[fluctuations-and-response-functions]]).

**The result.** A correct barostat samples the **isothermal–isobaric distribution**, which includes volume fluctuations $\langle\delta V^2\rangle=k_BTV\kappa_T$. **Berendsen weak coupling** relaxes the pressure towards the target but suppresses the fluctuations. **Extended-system** methods (Andersen's piston, the Martyna–Tobias–Klein equations, Parrinello–Rahman for flexible cells) make the box a dynamical variable. **Monte Carlo volume moves** inserted into thermostatted dynamics are exact and need no new equations of motion.

**How this note gets there.** It writes the target distribution and the instantaneous pressure, then describes weak coupling, extended systems and volume moves (deriving the acceptance rule), and tests two of them on a Lennard-Jones fluid against constant-volume results.

## Notation

- $N$ atoms in a cubic box of side $L$, volume $V=L^3$; scaled coordinates $\mathbf s_i=\mathbf r_i/L$.
- $P$: target pressure; $\mathcal P$: instantaneous pressure; $\beta=1/k_BT$.
- $\kappa_T=-V^{-1}(\partial V/\partial P)_T$: isothermal compressibility; $W$: barostat ("piston") mass; $\varepsilon=\tfrac13\ln(V/V_0)$: logarithmic strain.

## The target distribution and the instantaneous pressure

In scaled coordinates the configurational part of the isothermal–isobaric distribution is

$$
\rho(V,\mathbf s^N)\propto V^N\exp\{-\beta[U(L\mathbf s^N)+PV]\},
\label{nptdist}
$$

the factor $V^N$ coming from $d\mathbf r^N=V^Nd\mathbf s^N$. Its volume fluctuations follow from the second derivative of the Gibbs energy:

$$
\langle V^2\rangle-\langle V\rangle^2=k_BT\langle V\rangle\kappa_T .
\label{vfluct}
$$

The **instantaneous pressure** that a barostat compares with $P$ is the virial expression

$$
\mathcal P=\frac1{3V}\left(\sum_i\frac{p_i^2}{m_i}+\sum_i\mathbf r_i\cdot\mathbf f_i\right),
\label{pinst}
$$

with the pair form $\sum_{i<j}\mathbf r_{ij}\cdot\mathbf f_{ij}$ of the virial for periodic systems, and tail corrections included whenever the volume changes ([[periodic-boundary-conditions-and-cutoffs]]).

## Weak coupling

The **Berendsen barostat** scales coordinates and box length at each step by

$$
\mu=\left[1-\frac{\beta_T\,\delta t}{\tau_P}\,(P-\mathcal P)\right]^{1/3},
\label{berendsenP}
$$

where $\beta_T$ is an estimate of the compressibility and $\tau_P$ a relaxation time. The pressure then relaxes exponentially to $P$. Like its thermostat counterpart it is robust for equilibration, but its ensemble is not the isothermal–isobaric one and is not known; volume fluctuations are too small.

## Extended systems

**Andersen's piston.** Treat $V$ as a dynamical coordinate with kinetic energy $\tfrac12W\dot V^2$ and potential energy $PV$, and write the particle coordinates as $L\mathbf s_i$. The Lagrangian of the extended system yields equations whose trajectories conserve $K+U+PV+\tfrac12W\dot V^2$ and sample the isoenthalpic–isobaric ensemble; adding a thermostat gives the isothermal–isobaric one. The piston mass sets the period of volume oscillations: too light gives fast oscillations, too heavy gives slow equilibration.

**Martyna–Tobias–Klein (MTK).** In real coordinates, with the strain rate $\xi_\varepsilon=p_\varepsilon/W$,

$$
\dot{\mathbf r}_i=\frac{\mathbf p_i}{m_i}+\xi_\varepsilon\mathbf r_i,\qquad
\dot{\mathbf p}_i=\mathbf f_i-\left(1+\frac3g\right)\xi_\varepsilon\mathbf p_i-\xi_1\mathbf p_i,\qquad
\dot V=3V\xi_\varepsilon,\qquad
\dot p_\varepsilon=3V(\mathcal P'-P)-\xi_1'p_\varepsilon ,
\label{mtk}
$$

where $\mathcal P'$ is the instantaneous pressure with the kinetic term enlarged by the factor $1+3/g$, and $\xi_1$, $\xi_1'$ are the first variables of two Nosé–Hoover chains ([[thermostats]]), one on the particles and one on the barostat. These equations generate the isothermal–isobaric distribution exactly, and they are integrated by a Liouville splitting in which every factor is exactly solvable. Earlier real-space variants are exact only when the total momentum is zero.

**Flexible cells.** **Parrinello and Rahman** replaced $V$ by the full $3\times3$ matrix of box vectors, so that the shape changes in response to the stress tensor. This is essential for solids (phase transformations, relaxation of stress) and for membranes and interfaces, and of little use for liquids, where nothing stops the box from becoming very thin.

## Monte Carlo volume moves

Between dynamics steps, propose a new volume by a random walk in $\ln V$, $\ln V'=\ln V+\Delta$ with $\Delta$ uniform in $[-\Delta_{\max},\Delta_{\max}]$, scaling all coordinates by $(V'/V)^{1/3}$. In the variables $(\ln V,\mathbf s^N)$ the distribution Eq. [[#nptdist]] acquires a further factor $V$ from $dV=V\,d\ln V$. The proposal is symmetric in $\ln V$, so the Metropolis rule ([[metropolis-algorithm-and-detailed-balance]]) accepts with probability

$$
\min\left\{1,\ \exp\left[-\beta(U'-U)-\beta P(V'-V)+(N+1)\ln\frac{V'}{V}\right]\right\}.
\label{vmove}
$$

Momenta are left unchanged and refreshed by a stochastic thermostat. The combination samples the isothermal–isobaric ensemble exactly, at the cost of one energy evaluation per move and some disturbance of the dynamics.

## Worked example

!!! example "Lennard-Jones fluid at T* = 1.5"
    256 atoms, force-shifted Lennard-Jones ($r_c=2.5\sigma$), Langevin thermostat (BAOAB, $\gamma=1$), $\delta t=0.005\tau$.

    **Equation of state at constant volume** ($12\,000$ steps per density, errors by blocking):

    | $\rho^*$ | 0.66 | 0.68 | 0.70 | 0.72 | 0.74 |
    |---|---|---|---|---|---|
    | $P^*$ | 1.974(18) | 2.232(16) | 2.446(22) | 2.740(23) | 3.123(24) |

    A quadratic fit gives $P^*(0.70)=2.456$ and $dP/d\rho=14.0$ at $\rho^*=0.70$, so $\kappa_T=1/(\rho\,dP/d\rho)=0.102$; the uncertainty of the slope is about 10 %. Eq. [[#vfluct]] then predicts a volume standard deviation of 7.47 at $V=365.7$ (2.0 %).

    **Constant pressure** $P^*=2.456$, $40\,000$ steps after $4000$:

    | barostat | $\langle\rho^*\rangle$ | std$(V)$ | $\kappa_T$ from Eq. [[#vfluct]] |
    |---|---|---|---|
    | Berendsen, $\tau_P=1$, $\beta_T=0.102$ | 0.6985(10) | 4.42 | 0.036 |
    | Langevin + MC volume moves every 5 steps, $\Delta_{\max}=0.03$, acceptance 0.53 | 0.6978(10) | 7.43 | 0.100 |
    | expected from the constant-volume runs | 0.70 | 7.47 | 0.102 |

    Both barostats give the density of the equation of state within 2 standard errors. Only the Monte Carlo volume moves give the right volume fluctuations; with Berendsen coupling the compressibility deduced from fluctuations is too small by a factor of 3.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.9 (Andersen's constant-pressure method with a piston mass and the isoenthalpic ensemble; the MTK equations in $d$ dimensions, Eq. (3.78), with the factor $\alpha=1+d/g$ and the modified pressure $\mathcal P'$; thermostat chains on particles and barostat, Eq. (3.79), and the conserved quantity; the measure-preserving splitting, Eqs. (3.80)–(3.81); Parrinello–Rahman flexible cells; Monte Carlo volume moves combined with stochastic thermostats; Langevin barostats; the Berendsen barostat and its unknown ensemble). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 6.4 (the virial pressure). The Berendsen scaling factor Eq. [[#berendsenP]] is the standard form from H. J. C. Berendsen et al., *J. Chem. Phys.* **81**, 3684 (1984), as listed in A&T's bibliography (paper not in the library; to verify). The acceptance rule Eq. [[#vmove]] is derived here from Eq. [[#nptdist]]; Monte Carlo in other ensembles is treated in [[npt-and-grand-canonical-monte-carlo]]. Calculations in `Claude outputs/part7_molecular_simulation_batch4c.py`, section K.
