---
id: npt-and-grand-canonical-monte-carlo
title: NPT and grand canonical Monte Carlo - volume moves in scaled coordinates, insertion and deletion moves, their acceptance rules from detailed balance, Widom test-particle insertion for the chemical potential, and consistency checks between ensembles
summary: Monte Carlo is not tied to the canonical ensemble: any ensemble whose probability density is known up to a constant can be sampled by adding moves for its fluctuating variables. In the isothermal–isobaric ensemble the volume is sampled with the weight V^N exp[−β(U + PV)] in scaled coordinates, and a random walk in ln V adds one more power of V. In the grand canonical ensemble particles are created at random positions and destroyed at random, with acceptance ratios zV/(N+1) and N/(zV) times the Boltzmann factor, z being the activity. Widom's test-particle insertion gives the excess chemical potential from a canonical run. Worked examples: NPT Monte Carlo of a Lennard-Jones fluid reproducing the density, the virial pressure and the compressibility of the molecular-dynamics barostat runs; Widom insertion at ρ* = 0.5 giving μ_ex* = −0.21, and grand canonical Monte Carlo at the corresponding μ giving back ρ* = 0.501 ± 0.002.
status: in-progress
kind: algorithm
level: intermediate
tags: [npt-monte-carlo, grand-canonical-monte-carlo, volume-moves, particle-insertion, widom-insertion, chemical-potential, activity, detailed-balance, isothermal-isobaric-ensemble, grand-canonical-ensemble, lennard-jones-fluid, monte-carlo]
prerequisites: [metropolis-algorithm-and-detailed-balance, statistical-ensembles-and-partition-functions]
related: [barostats, fluctuations-and-response-functions, periodic-boundary-conditions-and-cutoffs]
key: gcacc
order: 130
date: 2026-12-03
---

## Introduction

Phase equilibria, adsorption in porous materials and solvation free energies need simulations at fixed pressure or fixed chemical potential, and the chemical potential itself is not a mechanical average that canonical sampling provides directly. Monte Carlo handles other ensembles by adding moves that change the extra variables, accepted with rules that follow, as for displacements, from detailed balance.

**The familiar picture.** [[metropolis-algorithm-and-detailed-balance]] accepts a displacement with probability $\min(1,\rho_n/\rho_m)$, the ratio of canonical weights. In the isothermal–isobaric and grand canonical ensembles ([[statistical-ensembles-and-partition-functions]]) the weights contain $e^{-\beta PV}$ and $e^{\beta\mu N}$; only the weights change, not the logic.

**The result.** **Volume moves** rescale the box and all coordinates and are accepted with the ratio of isothermal–isobaric weights, which in scaled coordinates contain $V^N$. **Insertion** and **deletion** moves change $N$ and are accepted with factors $zV/(N+1)$ and $N/zV$, where $z$ is the **activity**. **Widom insertion** of ghost particles into a canonical run gives the **excess chemical potential**. The three methods can check one another.

**How this note gets there.** It writes the weights of the two ensembles, derives the acceptance rules, gives the test-particle formula, lists practical points, and checks the ensembles against each other for a Lennard-Jones fluid.

## Notation

- Scaled coordinates $\mathbf s_i=\mathbf r_i/L$, $V=L^3$; $U(\mathbf s^N;V)$: potential energy.
- $\Lambda$: thermal de Broglie wavelength; $\mu$: chemical potential; activity $z=e^{\beta\mu}/\Lambda^3$.
- $m$, $n$: old and new states; $\mu_{\rm ex}=\mu-\mu_{\rm id}$ with $\mu_{\rm id}=k_BT\ln(\rho\Lambda^3)$.

## Isothermal–isobaric Monte Carlo

The configurational weight in scaled coordinates is

$$
\rho_{NPT}(V,\mathbf s^N)\propto\exp\left[-\beta\left(U(\mathbf s^N;V)+PV\right)+N\ln V\right].
\label{nptw}
$$

A trial move changes $V$ by a uniform amount in $[-\delta V_{\max},\delta V_{\max}]$, a symmetric proposal, and scales all positions. It is accepted with $\min(1,e^{-\beta\delta H})$, where

$$
\delta H=\delta U+P(V_n-V_m)-Nk_BT\ln\frac{V_n}{V_m}.
\label{nptacc}
$$

For a random walk in $\ln V$ the proposal is symmetric in $\ln V$, and $dV=V\,d\ln V$ adds one power of $V$: $N$ is replaced by $N+1$. A volume move changes every pair distance, so it costs a full energy evaluation, unless the potential is a sum of inverse powers whose parts scale as $L^{-n}$ (the 12 and 6 terms of Lennard-Jones scaled separately). Tail corrections depend on the density and must be included in $\delta U$. A useful check: the average virial pressure must equal the imposed $P$. Typically one volume move is attempted per sweep of $N$ displacements.

## Grand canonical Monte Carlo

For fixed $\mu$, $V$, $T$ the weight of a configuration with $N$ particles is

$$
\rho_{\mu VT}(N,\mathbf s^N)\propto\frac{(zV)^N}{N!}\exp\left[-\beta U(\mathbf s^N)\right].
\label{gcw}
$$

Moves are of three kinds: displacements (Metropolis as usual), **creation** of a particle at a uniformly random position, and **destruction** of a randomly chosen particle. With creation and destruction attempted with equal probability, the proposal probabilities are $1/V$ per unit volume for creating and $1/(N+1)$ for picking the particle to destroy in the reverse move. Detailed balance gives the acceptance probabilities

$$
\text{create: }\min\left[1,\frac{zV}{N+1}e^{-\beta\delta U}\right],\qquad
\text{destroy: }\min\left[1,\frac{N}{zV}e^{-\beta\delta U}\right],
\label{gcacc}
$$

with $\delta U$ the energy of adding or removing the particle. Only the combination $z$ enters, so $\Lambda$ need not be known separately if $\mu$ is quoted relative to it. In dense liquids insertions are rarely accepted, because a random point almost always overlaps an existing particle; grand canonical Monte Carlo works well for gases, supercritical fluids, adsorption and moderate densities, and needs bias methods for dense liquids.

## Widom test-particle insertion

The chemical potential is $\mu=-k_BT\ln(Q_{N+1}/Q_N)$. Writing the ratio of configuration integrals as an average over the $N$-particle system gives

$$
\mu_{\rm ex}=-k_BT\ln\left\langle e^{-\beta U_{\rm test}}\right\rangle_{N},
\label{widom}
$$

where $U_{\rm test}$ is the interaction energy of a ghost particle inserted at a random position. The ghost does not stay; the $N$ real particles never feel it. The method is cheap (a few ghost insertions per sweep) and fails for the same reason as grand canonical insertions at high density: the average is dominated by rare insertions into cavities. In the microcanonical and isothermal–isobaric ensembles the formula acquires temperature or volume weights.

## Worked examples

!!! example "NPT Monte Carlo against the molecular-dynamics barostat"
    256 Lennard-Jones atoms (force-shifted, $r_c=2.5\sigma$), $T^*=1.5$, $P^*=2.456$ (the pressure that constant-volume runs in [[barostats]] give at $\rho^*=0.70$). One $\ln V$ move (maximum 0.03) per sweep of 256 displacements (maximum 0.15), 6000 sweeps after 1500:

    | | Monte Carlo | MD, Langevin + volume moves | from constant-volume runs |
    |---|---|---|---|
    | $\langle\rho^*\rangle$ | 0.6992(10) | 0.6978(10) | 0.70 |
    | $\kappa_T=\langle\delta V^2\rangle/k_BT\langle V\rangle$ | 0.097 | 0.100 | 0.102 (±10 %) |
    | virial pressure | 2.454(17) | | 2.456 imposed |

    Acceptance: 0.47 for displacements, 0.54 for volume moves. The average virial pressure equals the imposed one, the standard check of an NPT code.

!!! example "Widom insertion and grand canonical Monte Carlo"
    Same model at $T^*=1.5$. A canonical Monte Carlo run at $\rho^*=0.5$ (256 atoms, 5000 sweeps, 50 ghost insertions per sweep, $2.5\times10^5$ in all) gives $\langle e^{-\beta U_{\rm test}}\rangle=1.154$, so $\mu^*_{\rm ex}=-0.214\pm0.017$. With $\Lambda=\sigma$, $\mu^*=T^*\ln\rho^*+\mu^*_{\rm ex}=-1.254$.

    Grand canonical Monte Carlo at that $\mu$ in the same volume ($V=512\sigma^3$): 7000 sweeps, half of the moves displacements and a quarter each creations and destructions. Acceptance 0.078 for both creation and destruction, as balance requires on average. Result: $\langle N\rangle=256.6\pm0.7$, so $\langle\rho^*\rangle=0.501\pm0.002$, recovering the density of the canonical run. The particle-number fluctuations $\langle\delta N^2\rangle/\langle N\rangle=0.38$ equal $\rho k_BT\kappa_T$ ([[fluctuations-and-response-functions]]), so this state is about 2.6 times less compressible than an ideal gas.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.4 (test-particle insertion, Eqs. (2.74)–(2.76)), Sec. 4.5 (isothermal–isobaric Monte Carlo: scaled coordinates, Eqs. (4.30)–(4.31); trial moves, Eq. (4.32), acceptance via $\delta H$, Eq. (4.33); the $\ln V$ walk with $N+1$; tail corrections; scaling of the Lennard-Jones terms, Eqs. (4.34)–(4.37); the virial pressure check; Code 4.5), Sec. 4.6 (grand canonical Monte Carlo: Eqs. (4.38)–(4.39); ghost-particle methods; the Norman–Filinov creation and destruction moves, Eqs. (4.40)–(4.42)). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Ch. 7 (Sec. 7.2, NPT ensemble, Eqs. (7.1)–(7.12), the random walk in $\ln V$; Sec. 7.3, grand canonical ensemble, Eqs. (7.13)–(7.19), fugacity), Sec. 9.4 (Widom test-particle method). The proposal probabilities behind Eq. [[#gcacc]] are written out here. Calculations in `Claude outputs/part7_molecular_simulation_batch5a.py`, section S.
