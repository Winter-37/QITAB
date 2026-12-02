---
id: fluctuations-and-response-functions
title: Fluctuations and response functions - energy, volume and number fluctuations, heat capacity and compressibility from fluctuations, the 1/√N law, and the ensemble dependence of fluctuations
summary: In the canonical ensemble the variance of the energy equals kT²C_V, because both are second derivatives of ln Q. The same structure holds for every pair of conjugate variables: volume fluctuations at constant pressure give the isothermal compressibility, ⟨δV²⟩ = VkTβ_T; particle-number fluctuations at constant chemical potential give it too, ⟨δN²⟩ = kT(∂N/∂μ); enthalpy fluctuations give C_P. Since the mean grows as N and the variance as N, relative fluctuations fall as N^{-1/2}, which is why thermodynamics works. Fluctuations depend on the ensemble even when averages do not: in a microcanonical simulation the total energy does not fluctuate, and the kinetic-energy fluctuations are reduced by the factor 1 − 3Nk/2C_V (Lebowitz, Percus and Verlet). These formulas are how simulations obtain response functions. Worked examples check them exactly on two-level systems, an ideal gas at constant pressure and a harmonic solid in the microcanonical ensemble, and show the statistical error of a sampled heat capacity.
status: in-progress
kind: theory
level: intermediate
tags: [fluctuations, heat-capacity, compressibility, fluctuation-response, energy-fluctuations, volume-fluctuations, number-fluctuations, thermodynamic-limit, ensemble-equivalence, lebowitz-percus-verlet, statistical-mechanics]
prerequisites: [statistical-ensembles-and-partition-functions]
related: [error-analysis-and-propagation-of-uncertainty, concentration-inequalities-and-sampling, ergodicity-and-time-correlation-functions]
key: cvfluct
order: 20
date: 2026-12-02
---

## Introduction

A thermometer in contact with a small system does not read a perfectly steady value: the energy of a system in contact with a bath fluctuates. For a macroscopic system those fluctuations are imperceptibly small, but they are not meaningless. Their size is fixed by how strongly the system responds to a change of temperature, pressure or chemical potential. In a simulation of a few hundred molecules the fluctuations are large and easy to measure, and they are the usual route to heat capacities and compressibilities.

**The familiar picture.** A material with a large heat capacity can absorb a lot of energy for a small rise in temperature. In contact with a bath it can therefore also borrow and lend a lot of energy without much effect: its energy wanders more.

**The result.** Each **response function** (a derivative of an average with respect to a field such as $T$, $P$ or $\mu$) equals a **variance** in the ensemble where that field is fixed: $\langle\delta E^2\rangle = kT^2C_V$ at constant $T$, $\langle\delta V^2\rangle = VkT\beta_T$ at constant $P$, $\langle\delta N^2\rangle = kT(\partial N/\partial\mu)$ at constant $\mu$. Relative fluctuations fall as $N^{-1/2}$ (the **thermodynamic limit**). The fluctuation formulas are **ensemble dependent**, and a formula derived in one ensemble gives wrong answers in another unless corrected.

**How this note gets there.** It derives the energy formula and its general fluctuation–response form, applies it to volume, enthalpy and particle number, discusses the $N^{-1/2}$ scaling and the Gaussian shape of the distributions, and gives the ensemble corrections, with exact checks on solvable models.

## Notation

$\delta A = A - \langle A\rangle$; variance $\sigma^2(A) = \langle\delta A^2\rangle = \langle A^2\rangle - \langle A\rangle^2$. $C_V = (\partial U/\partial T)_V$, $C_P = (\partial H/\partial T)_P$, isothermal compressibility $\beta_T = -V^{-1}(\partial V/\partial P)_T$. Other notation as in [[statistical-ensembles-and-partition-functions]].

## Energy fluctuations and the heat capacity

From $Q = \sum_ke^{-\beta E_k}$, $\langle E\rangle = -\partial_\beta\ln Q$, and differentiating again:

$$
\frac{\partial^2\ln Q}{\partial\beta^2} = \frac1Q\frac{\partial^2Q}{\partial\beta^2} - \Big(\frac1Q\frac{\partial Q}{\partial\beta}\Big)^2 = \langle E^2\rangle - \langle E\rangle^2 .
$$

Since $\partial/\partial\beta = -kT^2\,\partial/\partial T$,

$$
\langle\delta E^2\rangle_{NVT} = kT^2C_V .
\label{cvfluct}
$$

**Kinetic and potential parts.** In the classical canonical ensemble the momenta and positions are independent, so $\langle\delta K\,\delta\mathcal V\rangle = 0$ and $\langle\delta E^2\rangle = \langle\delta K^2\rangle + \langle\delta\mathcal V^2\rangle$. For $N$ atoms $K$ is a sum of $3N$ independent squared Gaussian momenta, so $\langle\delta K^2\rangle = \tfrac32N(kT)^2$, the ideal-gas part. Hence

$$
\langle\delta\mathcal V^2\rangle_{NVT} = kT^2\big(C_V - \tfrac32Nk\big),
$$

the formula used in configurational Monte Carlo, which never sees the momenta.

## The general fluctuation–response relation

**Statement.** Let $\mathcal H_f = \mathcal H_0 - fB$, with $f$ a field coupled to an observable $B$, in a canonical ensemble. Differentiating $\langle A\rangle_f = \mathrm{Tr}\,Ae^{-\beta\mathcal H_f}/\mathrm{Tr}\,e^{-\beta\mathcal H_f}$, for classical variables (or operators commuting with $\mathcal H$),

$$
\frac{\partial\langle A\rangle}{\partial f} = \beta\langle\delta A\,\delta B\rangle .
\label{fdr}
$$

The static response of $A$ to the field conjugate to $B$ is the equilibrium cross-correlation of their fluctuations. Eq. [[#cvfluct]] is the case $A = B = E$ with $\beta$ as the field. The dynamic generalization, with time-correlation functions, is the fluctuation–dissipation theorem behind [[ergodicity-and-time-correlation-functions]].

**Volume fluctuations.** In the isothermal–isobaric ensemble the weight is $e^{-\beta(\mathcal H + PV)}$, so $P$ plays the role of a field coupled to $-V$:

$$
\langle\delta V^2\rangle_{NPT} = -kT\Big(\frac{\partial\langle V\rangle}{\partial P}\Big)_T = VkT\beta_T .
\label{vfluct}
$$

The fluctuating "instantaneous enthalpy" $\mathcal H + PV$ gives $\langle\delta(\mathcal H + PV)^2\rangle_{NPT} = kT^2C_P$, and its cross-correlation with $V$ gives the thermal expansion coefficient.

**Number fluctuations.** In the grand canonical ensemble $\mu$ is the field coupled to $N$:

$$
\langle\delta N^2\rangle_{\mu VT} = kT\Big(\frac{\partial\langle N\rangle}{\partial\mu}\Big)_{V,T} = \frac{\langle N\rangle^2}{V}kT\beta_T ,
\label{nfluct}
$$

the last step from the Gibbs–Duhem relation. Density fluctuations in an open subvolume, measured by small-angle scattering, therefore give the compressibility.

## The thermodynamic limit

**Scaling.** Both $\langle E\rangle$ and $C_V$ are extensive ($\propto N$), so

$$
\frac{\sigma(E)}{\langle E\rangle} = \frac{\sqrt{kT^2C_V}}{\langle E\rangle}\propto\frac1{\sqrt N}.
$$

The same holds for volume and number. For $N\sim10^{23}$ the relative fluctuations are about $10^{-12}$, which is why a macroscopic system has a definite energy. For a simulation with $N\sim10^3$ they are a few per cent, which is why simulations can measure them.

**Shape.** The distribution of $E$ in the canonical ensemble is $P(E)\propto\Omega(E)e^{-\beta E}$: a rapidly rising density of states times a falling exponential. Its peak is sharp, and by the central limit theorem ([[probability-and-random-variables]]) it is Gaussian near the peak with variance Eq. [[#cvfluct]]. Exceptions occur near critical points, where $C_V$ or $\beta_T$ diverge and fluctuations become macroscopic (critical opalescence), and at first-order transitions, where the distribution is bimodal.

## Fluctuations depend on the ensemble

**Averages versus fluctuations.** Averages of ordinary observables agree between ensembles to $O(1/N)$. Fluctuations do not: they are differences of two large terms, and the $O(1/N)$ corrections to $\langle A^2\rangle$ and $\langle A\rangle^2$ are of the same order as the fluctuation itself. The transformation between ensembles (Lebowitz, Percus and Verlet) relates them: going from an ensemble with fixed field $f$ to one with fixed conjugate variable $F$ (e.g. from $T$ to $E$),

$$
\langle\delta A\,\delta B\rangle_F = \langle\delta A\,\delta B\rangle_f + \Big(\frac{\partial f}{\partial F}\Big)\Big(\frac{\partial\langle A\rangle}{\partial f}\Big)\Big(\frac{\partial\langle B\rangle}{\partial f}\Big),
\label{lebowitz}
$$

to leading order in $1/N$, the derivatives taken in the constant-$f$ ensemble. The correction is of the same order as the fluctuations. With $A = B = F = E$ and $f = \beta$: $\langle\delta E^2\rangle_{NVE} = \langle\delta E^2\rangle_{NVT} + \partial\langle E\rangle/\partial\beta = kT^2C_V - kT^2C_V = 0$, as it must.

**Microcanonical heat capacity.** In molecular dynamics at constant $E$ the total energy cannot fluctuate, but its parts can. For $N$ atoms the result is

$$
\langle\delta K^2\rangle_{NVE} = \langle\delta\mathcal V^2\rangle_{NVE} = \tfrac32N(kT)^2\Big(1 - \frac{3Nk}{2C_V}\Big),
\label{lpv}
$$

with $T$ the average kinetic temperature. The kinetic fluctuations are smaller than the canonical $\tfrac32N(kT)^2$, and the reduction measures $C_V$. Using the canonical formula on microcanonical data is a classic mistake.

## Worked examples

!!! example "Fluctuation formulas, checked (computed for this note)"
    **Two-level systems** (gap $\varepsilon = 1$, $k = 1$). $C_V/N$ from a numerical derivative of $U(T)$ and from Eq. [[#cvfluct]] agree to all digits: 0.16620142 at $T = 0.2$, 0.43922866 at $T = 0.417$ (near the Schottky maximum), 0.19661193 at $T = 1$, 0.02702024 at $T = 3$. Relative energy fluctuation at $T = 1$: $1.65\times10^{-1}$, $1.65\times10^{-2}$, $1.65\times10^{-3}$ for $N = 10^2, 10^4, 10^6$, falling exactly as $N^{-1/2}$.

    **Sampling a heat capacity.** $N = 100$ two-level systems at $T = 0.5$ (exact $C_V = 41.997$), estimated from the variance of $M$ independently sampled energies, with the error from 20 blocks:

    | $M$ | 100 | 1000 | 10 000 | 100 000 |
    |---|---:|---:|---:|---:|
    | $C_V$ | $40.3\pm4.3$ | $41.5\pm1.9$ | $41.6\pm0.8$ | $42.02\pm0.23$ |

    A variance converges slowly: the relative error of $C_V$ is about $\sqrt{2/M}$ here, ten times that of the mean energy for the same samples. In a simulation the samples are also correlated, which reduces the effective $M$ ([[ergodicity-and-time-correlation-functions]]).

    **Ideal gas at constant pressure.** The volume distribution is $P(V)\propto V^Ne^{-\beta PV}$, a Gamma distribution with $\langle V\rangle = (N + 1)kT/P$ and $\langle\delta V^2\rangle = (N + 1)(kT/P)^2$. Eq. [[#vfluct]] with $\beta_T = 1/P$ gives $\langle V\rangle kT/P$, the same number exactly: 11.0, 101.0, 1001.0 for $N = 10, 100, 1000$ ($kT = P = 1$), relative fluctuations 0.30, 0.099, 0.032.

    **Microcanonical kinetic fluctuations.** $N$ atoms in a harmonic potential (3N kinetic and 3N potential quadratic degrees of freedom, so $C_V = 3Nk$ and Eq. [[#lpv]] gives half the canonical value). On the energy shell $K/E$ follows a Beta(3N/2, 3N/2) distribution, giving the exact variance. With $E = 1$:

    | $N$ | exact $\mathrm{Var}(K)$ | Eq. [[#lpv]] | canonical $\tfrac32N(kT)^2$ | sampled on the shell ($2\times10^4$ points) |
    |---:|---:|---:|---:|---:|
    | 10 | $8.06\times10^{-3}$ | $8.33\times10^{-3}$ | $1.67\times10^{-2}$ | $7.99\times10^{-3}$ |
    | 100 | $8.31\times10^{-4}$ | $8.33\times10^{-4}$ | $1.67\times10^{-3}$ | $8.36\times10^{-4}$ |
    | 1000 | $8.331\times10^{-5}$ | $8.333\times10^{-5}$ | $1.667\times10^{-4}$ | $8.26\times10^{-5}$ |

    The Lebowitz–Percus–Verlet formula is right to leading order (the exact result has an extra factor $3N/(3N + 1)$); the canonical formula is wrong by a factor of 2.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.3 (transformation between ensembles and the $O(1/N)$ corrections, Eqs. (2.41)–(2.50)), Sec. 2.5 (fluctuation formulas: Eqs. (2.77)–(2.80) for $C_V$ in NVT, Eq. (2.89) for the microcanonical kinetic and potential fluctuations, Eqs. (2.92)–(2.94) for NPT, Eq. (2.95) for $\mu VT$). Eq. [[#lebowitz]] is A&T Eq. (2.50), which A&T attribute to Lebowitz, Percus and Verlet, "Ensemble dependence of fluctuations with application to machine computations", *Phys. Rev.* **153**, 250–254 (1967), as listed in A&T's bibliography (the paper itself was not consulted; DOI to verify). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 2.3 (energy fluctuations and the 1/√N law, central limit theorem, Eqs. 2.17–2.23). The derivations of Eqs. [[#fdr]], [[#vfluct]] and [[#nfluct]], and all checks, are written here. Calculations in `Claude outputs/part1_statistical_mechanics_batch3.py`, section B.
