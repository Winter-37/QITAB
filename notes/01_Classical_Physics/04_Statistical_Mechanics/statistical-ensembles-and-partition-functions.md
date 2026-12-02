---
id: statistical-ensembles-and-partition-functions
title: Statistical ensembles and partition functions - microcanonical, canonical, isothermal-isobaric and grand canonical ensembles, thermodynamics from the partition function, the classical limit and equipartition
summary: An ensemble is a probability distribution over the microstates of a system that is compatible with the macroscopic constraints. The microcanonical ensemble (fixed N, V, E) gives every accessible state equal weight, with entropy S = k ln Ω. A small system in contact with a large heat bath is found in state k with probability exp(−βE_k)/Q (canonical ensemble), and every thermodynamic quantity follows from Q(N, V, T) through A = −kT ln Q. Letting the volume or the particle number fluctuate as well gives the isothermal–isobaric and grand canonical ensembles, whose partition functions are Laplace transforms of Q and whose potentials (G, −PV) are Legendre transforms of A. In the classical limit Q becomes a phase-space integral divided by N! h^{3N}; the momenta integrate out to the thermal wavelength, leaving the configuration integral that Monte Carlo samples. Generalized equipartition, ⟨q ∂H/∂q⟩ = kT, gives the kinetic temperature and the virial pressure used in molecular dynamics. Worked examples: Einstein solid (microcanonical and canonical temperatures converge as N grows), quantum versus classical oscillator, the Sackur–Tetrode entropy of argon against the published value.
status: in-progress
kind: theory
level: intermediate
tags: [statistical-mechanics, ensemble, microcanonical-ensemble, canonical-ensemble, isothermal-isobaric-ensemble, grand-canonical-ensemble, partition-function, boltzmann-distribution, entropy, free-energy, classical-limit, thermal-wavelength, configuration-integral, equipartition, virial-pressure, sackur-tetrode]
prerequisites: [hamiltonian-mechanics-and-phase-space, probability-and-random-variables]
related: [fluctuations-and-response-functions, zero-point-energy-and-thermochemistry, harmonic-oscillator-ladder-operators, free-electron-gas, density-operators-and-mixed-states]
key: canon
order: 10
date: 2026-12-02
---

## Introduction

A glass of water contains about $10^{25}$ molecules, and its state is fixed by three numbers: amount, temperature, pressure. Statistical mechanics explains how so few numbers can describe so much, and how to compute thermodynamic quantities (energies, heat capacities, free energies, equilibrium constants) from the energy levels or the potential-energy surface of the molecules. In computational chemistry it is the bridge between an electronic-structure calculation, which gives energies, and a measured enthalpy or rate. It is also the theory behind every molecular-dynamics and Monte Carlo simulation.

**The familiar picture.** In the atmosphere, the density of air falls with height roughly as $\exp(-mgh/kT)$: the probability of finding a molecule at a place falls exponentially with its potential energy there, on the scale of the thermal energy $kT$. Raising the temperature makes high-energy places more accessible.

**The result.** The microscopic states compatible with the macroscopic conditions form an **ensemble**. For an isolated system every accessible state is equally likely (**microcanonical ensemble**). For a system exchanging energy with surroundings at temperature $T$ the probability of a state of energy $E_k$ is $e^{-E_k/kT}/Q$ (**canonical ensemble**). The normalizing sum $Q$, the **partition function**, contains all of the thermodynamics: the Helmholtz free energy is $A = -kT\ln Q$, and every other quantity is a derivative. Other ensembles (constant pressure, constant chemical potential) follow the same pattern. In the **classical limit** the sum over states becomes an integral over phase space, and the momenta can be integrated analytically.

**How this note gets there.** It defines ensembles and averages, derives the canonical distribution from the microcanonical one, extracts the thermodynamics from $Q$, introduces the other ensembles and their equivalence, takes the classical limit, and derives equipartition and the virial pressure. Worked examples check each step numerically.

## Notation

$\Gamma = (\mathbf r^N, \mathbf p^N)$ a point in phase space for $N$ atoms (or a set of quantum numbers $k$); $\mathcal H(\Gamma)$ the Hamiltonian; $\beta = 1/k_BT$ with $k_B$ written $k$ where unambiguous. $\langle A\rangle$ is an ensemble average. $A$ without brackets in a thermodynamic formula is the Helmholtz free energy only where stated.

## Ensembles and averages

An **ensemble** is a probability density $\rho(\Gamma)$ over microstates, fixed by the macroscopic constraints. The value of an observable is its ensemble average,

$$
\langle A\rangle = \int d\Gamma\,A(\Gamma)\rho(\Gamma)\quad\text{or}\quad\sum_kA_k\,P_k .
\label{avg}
$$

An **equilibrium** ensemble does not change in time. By Liouville's theorem ([[hamiltonian-mechanics-and-phase-space]]) this holds whenever $\rho$ is a function of the Hamiltonian (and of other constants of motion). Whether a single system followed in time samples $\rho$ is the separate question of ergodicity, treated in [[ergodicity-and-time-correlation-functions]].

It is convenient to write $\rho = w/Q$ with a weight $w$ and a normalization, the **partition function** $Q = \sum w$. The quantity $-\ln Q$ is a thermodynamic potential, minimal at equilibrium, which differs from ensemble to ensemble.

## The microcanonical ensemble

**Postulate.** For an isolated system with fixed $N$, $V$ and energy in $[E, E + \delta E]$, every accessible microstate is equally probable. With $\Omega(N, V, E)$ the number of such states,

$$
S(N, V, E) = k\ln\Omega(N, V, E),\qquad\frac1T = \Big(\frac{\partial S}{\partial E}\Big)_{N,V}.
\label{micro}
$$

$S$ is additive for weakly coupled subsystems because $\Omega$ is multiplicative. When two systems exchange energy, the most probable division of the energy maximizes $\Omega_1\Omega_2$, which equalizes $\partial\ln\Omega/\partial E$: equal temperatures.

## The canonical ensemble

**Derivation.** Let a system exchange energy with a much larger bath, the total energy $E_{\rm tot}$ fixed. The probability of a particular system state $k$ is proportional to the number of bath states compatible with it, $\Omega_B(E_{\rm tot} - E_k)$. Since $E_k\ll E_{\rm tot}$, expand $\ln\Omega_B$ to first order:

$$
\ln\Omega_B(E_{\rm tot} - E_k)\approx\ln\Omega_B(E_{\rm tot}) - \beta E_k,\qquad\beta = \frac{\partial\ln\Omega_B}{\partial E} = \frac1{kT}.
$$

The second-order term is of relative size $E_k/E_{\rm tot}$ and vanishes for a large bath. Hence

$$
P_k = \frac{e^{-\beta E_k}}Q,\qquad Q(N, V, T) = \sum_ke^{-\beta E_k}.
\label{canon}
$$

The **Boltzmann distribution** describes a state of the system, not a level: a level with degeneracy $g$ carries weight $ge^{-\beta E}$.

**Thermodynamics from $Q$.**

$$
U = \langle E\rangle = -\frac{\partial\ln Q}{\partial\beta},\qquad
A = U - TS = -kT\ln Q,\qquad
S = \frac UT + k\ln Q = -k\sum_kP_k\ln P_k ,
\label{thermo}
$$

$$
P = kT\Big(\frac{\partial\ln Q}{\partial V}\Big)_{T,N},\qquad
\mu = \Big(\frac{\partial A}{\partial N}\Big)_{T,V},\qquad
C_V = \Big(\frac{\partial U}{\partial T}\Big)_V = k\beta^2\frac{\partial^2\ln Q}{\partial\beta^2}.
$$

The last expression is a variance in disguise; that observation starts [[fluctuations-and-response-functions]].

**Factorization.** If the energy is a sum over independent parts (translation, rotation, vibration, electronic; or independent particles), $Q$ is a product and $\ln Q$ a sum. For $N$ independent, indistinguishable molecules in the dilute limit, $Q = q^N/N!$ with $q$ the molecular partition function. The thermal corrections of computational thermochemistry are built this way ([[zero-point-energy-and-thermochemistry]]).

## Other ensembles

Releasing a further constraint adds a Boltzmann-like factor for the conjugate variable and a sum or integral over it:

| ensemble | fixed | weight | partition function | potential |
|---|---|---|---|---|
| microcanonical | $N, V, E$ | $\delta(\mathcal H - E)$ | $\Omega$ | $-S/k = -\ln\Omega$ |
| canonical | $N, V, T$ | $e^{-\beta\mathcal H}$ | $Q$ | $\beta A = -\ln Q$ |
| isothermal–isobaric | $N, P, T$ | $e^{-\beta(\mathcal H + PV)}$ | $\Delta = \int\tfrac{dV}{V_0}e^{-\beta PV}Q(N, V, T)$ | $\beta G = -\ln\Delta$ |
| grand canonical | $\mu, V, T$ | $e^{-\beta(\mathcal H - \mu N)}$ | $\Xi = \sum_Ne^{\beta\mu N}Q(N, V, T)$ | $-\beta PV = -\ln\Xi$ |

$V_0$ is an arbitrary volume unit that only shifts the zero of $G$. Each partition function is a Laplace transform of the previous one, and correspondingly each potential is a Legendre transform of the previous one ($G = A + PV$, $-PV = A - \mu N$).

**Equivalence of ensembles.** For large $N$ the transforms are dominated by their maximum term (the distribution of $E$, $V$ or $N$ is sharply peaked, with relative width $\propto N^{-1/2}$), so all ensembles give the same thermodynamics. Simple averages differ between ensembles by $O(1/N)$. Fluctuations, however, differ at leading order: the energy does not fluctuate at all in the microcanonical ensemble. The choice of ensemble therefore matters for small systems, for fluctuation formulas, and for simulation methods, each of which samples one particular ensemble.

## The classical limit

**Phase-space integral.** When the level spacing is small compared with $kT$, the sum over states becomes an integral over phase space,

$$
Q = \frac1{N!\,h^{3N}}\int d\mathbf r^Nd\mathbf p^N\,e^{-\beta\mathcal H(\mathbf r, \mathbf p)} .
\label{classical}
$$

$h^{3N}$ counts one quantum state per phase-space cell of volume $h$ per degree of freedom. $1/N!$ removes the overcounting of permutations of identical particles; without it the entropy would not be extensive (the Gibbs paradox).

**Momenta integrate out.** For $\mathcal H = \sum_i\mathbf p_i^2/2m + \mathcal V(\mathbf r^N)$ each momentum integral is Gaussian:

$$
Q = \frac{Z}{N!\,\Lambda^{3N}},\qquad\Lambda = \frac h{\sqrt{2\pi mkT}},\qquad Z = \int d\mathbf r^N\,e^{-\beta\mathcal V(\mathbf r^N)} .
\label{config}
$$

$\Lambda$ is the **thermal de Broglie wavelength** and $Z$ the **configuration integral**. All the non-ideal thermodynamics is in $Z$, which is why Monte Carlo simulation can sample positions only. For the ideal gas $Z = V^N$, and Eq. [[#thermo]] gives $PV = NkT$ and the Sackur–Tetrode entropy $S = Nk\big[\ln\big(V/N\Lambda^3\big) + \tfrac52\big]$ (using $\ln N!\approx N\ln N - N$).

**Validity.** The classical limit needs $\Lambda$ small compared with the interparticle distance and $\hbar\omega\ll kT$ for every vibration. Light atoms at low temperature, and practically all molecular vibrations at room temperature, violate the second condition.

## Equipartition and the virial

**Generalized equipartition.** For a canonical classical ensemble, integration by parts over a phase-space coordinate $x_k$ (a $q_k$ or $p_k$), with vanishing boundary terms, gives

$$
\Big\langle x_k\frac{\partial\mathcal H}{\partial x_k}\Big\rangle = kT .
\label{equip}
$$

**Kinetic temperature.** With $x_k = p_k$ and $\mathcal H$ quadratic in the momenta, $\langle p_k^2/m_k\rangle = kT$: each quadratic degree of freedom carries $\tfrac12kT$. In molecular dynamics the instantaneous kinetic temperature $\mathcal T = 2K/(N_fk)$, with $N_f$ the number of unconstrained degrees of freedom, has average $T$.

**Virial pressure.** With $x_k$ the Cartesian positions, and separating the wall forces (which give $3PV$), Eq. [[#equip]] gives

$$
PV = NkT + \langle\mathcal W\rangle,\qquad\mathcal W = \frac13\sum_i\mathbf r_i\cdot\mathbf f_i ,
\label{virial}
$$

the pressure route used in simulations ($\mathbf f_i$ the interparticle force on atom $i$; for pair forces $\mathcal W = \tfrac13\sum_{i<j}\mathbf r_{ij}\cdot\mathbf f_{ij}$).

## Worked examples

!!! example "From counting states to thermodynamics (computed for this note)"
    **Einstein solid: two temperatures that converge.** $N$ independent quantum oscillators sharing $q$ quanta have $\Omega = \binom{q + N - 1}{q}$. The microcanonical $\beta = \partial\ln\Omega/\partial E$ (central difference in $q$, units $\hbar\omega = k = 1$) against the canonical $\beta$ that gives the same mean energy, $\beta = \ln(1 + N/q)$, at $q = 2N$:

    | $N$ | 5 | 10 | 100 | 1000 | $10^5$ |
    |---|---:|---:|---:|---:|---:|
    | microcanonical $\beta$ | 0.32331 | 0.36412 | 0.40130 | 0.40505 | 0.405461 |
    | canonical $\beta$ | 0.405465 | 0.405465 | 0.405465 | 0.405465 | 0.405465 |

    The ensembles agree as $N$ grows, with a difference of order $1/N$. For $N = 100$, $q = 200$, the probability that one chosen oscillator holds $n$ quanta, $\Omega(N - 1, q - n)/\Omega(N, q)$, is 0.33110, 0.22222, 0.14889, 0.04434, 0.00569 for $n = 0, 1, 2, 5, 10$. The Boltzmann distribution $(1 - e^{-\beta})e^{-\beta n}$ gives 0.33333, 0.22222, 0.14815, 0.04390, 0.00578: one oscillator in an isolated solid behaves canonically, with the rest of the solid as its bath.

    **Quantum versus classical oscillator.** With $x = \beta\hbar\omega$, the quantum $q = 1/(2\sinh\tfrac x2)$ and $C_V/k = \big(\tfrac{x/2}{\sinh(x/2)}\big)^2$; classically $q = 1/x$ and $C_V = k$:

    | $x$ | 0.1 | 0.5 | 1 | 2 | 5 | 10 |
    |---|---:|---:|---:|---:|---:|---:|
    | $q$ quantum | 9.9958 | 1.9793 | 0.9595 | 0.4255 | 0.0826 | 0.0067 |
    | $q$ classical | 10 | 2 | 1 | 0.5 | 0.2 | 0.1 |
    | $C_V/k$ quantum | 0.9992 | 0.9794 | 0.9207 | 0.7241 | 0.1707 | 0.0045 |

    An O–H stretch at 3700 cm⁻¹ has $x = 17.9$ at 298.15 K and $C_V/k = 5.6\times10^{-6}$: frozen, far from the classical value 1.

    **Sackur–Tetrode entropy of argon,** 298.15 K, 1 bar (2018 SI constants, $m = 39.948$ u): $\Lambda = 0.15997$ Å, $V/N = 41.164$ nm³, $V/N\Lambda^3 = 1.0056\times10^7$, and $S = R\big[\ln(V/N\Lambda^3) + \tfrac52\big] = 154.846$ J K⁻¹ mol⁻¹. Published (CODATA key value): $154.846\pm0.003$ J K⁻¹ mol⁻¹. Argon at room temperature is an ideal classical gas of structureless atoms, so Eq. [[#config]] is essentially exact.

    **Generalized equipartition** for the anharmonic $\mathcal H = p^2/2 + q^4/4$ at $kT = 0.7$: exact sampling of $q$ ($q^4/4kT$ is Gamma(1/4)-distributed) gives $\langle q\,\partial\mathcal H/\partial q\rangle = \langle q^4\rangle = 0.6988\pm0.0022$, and quadrature gives 0.7000000000, equal to $kT$ as Eq. [[#equip]] requires. The mean potential energy is $kT/4$, not $kT/2$: equipartition of $\tfrac12kT$ holds only for quadratic terms.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.1 (phase space, ensemble and time averages, Liouville operator, weight functions and partition functions, Eqs. (2.1)–(2.15)), Sec. 2.2 (microcanonical, canonical, isothermal–isobaric and grand canonical partition functions and potentials, Eqs. (2.16)–(2.33); thermal wavelength, Eq. (2.24); configuration integral, Eq. (2.26)), Sec. 2.3 (transforming between ensembles, Eqs. (2.39)–(2.47)), Sec. 2.4 (generalized equipartition, kinetic temperature and virial pressure, Eqs. (2.52)–(2.61)). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Ch. 1 (isolated systems of harmonic oscillators, Boltzmann entropy, Eqs. 1.1–1.21), Secs. 2.1–2.2 (Boltzmann probability and thermodynamics from Q, Eqs. 2.1–2.16), Sec. 3.1 (factorization, Q = q^N/N!, Eq. 3.6). The bath derivation of the canonical distribution and the equipartition proof are written here. Published entropy of argon: CODATA Key Values for Thermodynamics (Cox, Wagman and Medvedev, 1989), as listed on the CODATA key-values web page; the NIST-JANAF table for Ar gives 154.845 J K⁻¹ mol⁻¹. Calculations in `Claude outputs/part1_statistical_mechanics_batch3.py`, section A.
