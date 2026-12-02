---
id: ergodicity-and-time-correlation-functions
title: Ergodicity and time-correlation functions - time versus ensemble averages, the Liouville operator, correlation functions and their properties, Green–Kubo and Einstein relations, and the statistical error of time averages
summary: A simulation follows one system in time, while statistical mechanics averages over an ensemble; they agree only if the trajectory explores the whole of the relevant phase space (ergodicity). A single harmonic oscillator is the simplest counterexample: its time average of x² equals E/k, not kT/k. Time-correlation functions C_AB(t) = ⟨δA(t) δB(0)⟩ describe how fluctuations decay. They are stationary, bounded by their value at t = 0, even in t for autocorrelations of classical variables, and their Fourier transforms are non-negative spectra. Their short-time expansion is fixed by static averages (the Einstein frequency of the velocity autocorrelation function). Their time integrals give transport coefficients (Green–Kubo relations), equivalently the long-time slope of a mean-square displacement (Einstein relations), e.g. D = ⅓∫⟨v(t)·v(0)⟩dt. The integrated correlation time also sets the statistical error of any time average: a correlated run of n steps has only about n/2τ independent samples. Worked examples on oscillators and Langevin particles check each statement against exact results.
status: in-progress
kind: theory
level: intermediate
tags: [ergodicity, ergodic-hypothesis, time-average, ensemble-average, liouville-operator, time-correlation-function, velocity-autocorrelation-function, green-kubo, einstein-relation, diffusion-coefficient, mean-square-displacement, einstein-frequency, wiener-khinchin, statistical-inefficiency, correlation-time, langevin-dynamics]
prerequisites: [fluctuations-and-response-functions, fourier-transforms-and-the-dirac-delta]
related: [numerical-solution-of-classical-systems, hamiltonian-mechanics-and-phase-space, error-analysis-and-propagation-of-uncertainty, heisenberg-picture-and-time-translation, exact-state-response-functions]
key: gk
order: 30
date: 2026-12-02
---

## Introduction

Molecular dynamics computes the average of a property along one long trajectory. Statistical mechanics defines it as an average over an ensemble of independent systems. The two are assumed to be equal. When they are not, a simulation silently gives the wrong answer, and when they are, the trajectory carries more than averages: the way fluctuations decay in time contains the transport coefficients (diffusion, viscosity, conductivity) and the spectra.

**The familiar picture.** To learn how crowded a beach is on summer afternoons, one can photograph every beach at 3 pm on one day (an ensemble average) or watch one beach every afternoon for years (a time average). The two agree if one beach, given enough time, goes through all the situations that the collection of beaches shows at once. A beach that is always closed on Sundays would break the equivalence.

**The result.** A system is **ergodic** if time averages along almost every trajectory equal ensemble averages. Isolated small systems (oscillators, integrable or nearly integrable systems) are not, and many large systems are ergodic only on impractically long time scales. **Time-correlation functions** $C_{AB}(t) = \langle\delta A(t)\delta B(0)\rangle$ measure how a fluctuation in $B$ at time 0 is remembered by $A$ at time $t$. Their integrals give **transport coefficients** (**Green–Kubo relations**), equivalently long-time slopes of mean-square displacements (**Einstein relations**). Their integrals also measure how many independent samples a trajectory contains, which sets the **statistical error** of every simulated average.

**How this note gets there.** It formalizes time and ensemble averages with the Liouville operator, discusses ergodicity and how it fails, defines correlation functions and derives their general properties, derives the Green–Kubo/Einstein equivalence, and ends with the error of a time average. Langevin models with exact solutions provide the checks.

## Notation

$\Gamma(t)$ a phase-space trajectory; $A(t)\equiv A(\Gamma(t))$; $\delta A = A - \langle A\rangle$. $\langle\cdot\rangle$ is an equilibrium ensemble average; $\overline{A}^{\,\tau}$ a time average over a run of length $\tau$.

## Time averages and ensemble averages

**Time average.** Along a trajectory,

$$
\overline A = \lim_{\tau\to\infty}\frac1\tau\int_0^\tau A\big(\Gamma(t)\big)\,dt ,
$$

estimated in molecular dynamics by a sum over a finite number of time steps.

**Liouville operator.** For a function without explicit time dependence, $\dot A = \sum_i(\dot q_i\partial_{q_i} + \dot p_i\partial_{p_i})A = [A, \mathcal H]\equiv iLA$ ([[hamiltonian-mechanics-and-phase-space]]). Formally $A(t) = e^{iLt}A(0)$, while an ensemble density evolves as $\rho(t) = e^{-iLt}\rho(0)$. The relation mirrors the Heisenberg and Schrödinger pictures of quantum mechanics ([[heisenberg-picture-and-time-translation]]). An equilibrium density satisfies $iL\rho = 0$.

**Ergodic hypothesis.** For an ergodic system $\overline A = \langle A\rangle$ for almost every starting point. In the microcanonical ensemble this requires the trajectory to come arbitrarily close to every point of the energy shell. A Monte Carlo chain is a stochastic "trajectory" for which the same requirement applies.

**How ergodicity fails.**

- **Extra constants of motion.** An integrable system keeps each trajectory on its own invariant torus. A single harmonic oscillator conserves its energy, so its time average is a microcanonical average at that energy, never a canonical one. In the Hénon–Heiles system, orbits in the regular islands stay there forever ([[numerical-solution-of-classical-systems]]).
- **Practical broken ergodicity.** A system that is ergodic in principle may need longer than any simulation to cross an energy barrier: conformational isomers, a crystal that should melt, a glass, a protein fold. Time averages then describe the starting basin only.
- **Remedies.** Coupling to a heat bath with random forces (Langevin and Andersen thermostats) destroys spurious constants of motion. Many independent runs from different starting points expose trapping. Enhanced-sampling methods lower barriers.

## Time-correlation functions

**Definition.**

$$
C_{AB}(t) = \langle\delta A(t)\,\delta B(0)\rangle,\qquad c_{AA}(t) = \frac{C_{AA}(t)}{C_{AA}(0)} .
\label{tcf}
$$

The average is over equilibrium initial conditions, each propagated by the true equations of motion. In practice one averages over all time origins of a long trajectory (and over particles, for single-particle functions). Like static fluctuations ([[fluctuations-and-response-functions]]), correlation functions depend slightly on the ensemble used for the initial conditions.

**General properties.** For an equilibrium (stationary) ensemble:

1. **Stationarity:** $\langle\delta A(t + s)\delta B(s)\rangle$ does not depend on $s$. Hence $C_{AB}(t) = C_{BA}(-t)$.
2. **Bound:** $|C_{AA}(t)|\le C_{AA}(0)$, by the Cauchy–Schwarz inequality.
3. **Time reversal:** for classical variables with definite parity under momentum reversal ($\epsilon_A = +1$ for positions, $-1$ for velocities), $C_{AB}(t) = \epsilon_A\epsilon_BC_{AB}(-t)$. In particular every classical autocorrelation function is even in $t$.
4. **Zero derivative at zero:** differentiating $\langle A(t + s)A(s)\rangle$ with respect to $s$ gives $\langle\dot AA\rangle = 0$, so $\dot C_{AA}(0) = 0$, and $\ddot C_{AA}(0) = -\langle\dot A^2\rangle$.
5. **Spectrum:** $\hat C_{AA}(\omega) = \int_{-\infty}^\infty C_{AA}(t)e^{i\omega t}dt\ge0$ (Wiener–Khinchin theorem; [[fourier-transforms-and-the-dirac-delta]]). The spectrum of the dipole-moment autocorrelation function gives the infrared spectrum; that of the velocity autocorrelation function (VACF) the vibrational density of states.

**Short-time expansion.** Properties 3 and 4 give, for the VACF of atom $i$,

$$
\langle\mathbf v_i(t)\cdot\mathbf v_i(0)\rangle = \langle v_i^2\rangle\Big(1 - \tfrac12\omega_E^2t^2 + \cdots\Big),\qquad
\omega_E^2 = \frac{\langle f_i^2\rangle}{m_i^2\langle v_i^2\rangle} = \frac{\langle\nabla_i^2\mathcal V\rangle}{3m_i},
\label{einsteinfreq}
$$

the second form by generalized equipartition. The **Einstein frequency** $\omega_E$ is the vibration frequency of an atom in the mean curvature of its surroundings. It is a static average, so it can be checked independently of the dynamics. Stochastic dynamics (Langevin) is not time-reversible, and its correlation functions have a cusp at $t = 0$; property 4 then does not hold.

## Transport coefficients: Green–Kubo and Einstein

**Green–Kubo relation.** A transport coefficient is the time integral of the autocorrelation function of a flux $\dot A$,

$$
\gamma = \int_0^\infty\langle\dot A(t)\dot A(0)\rangle\,dt .
\label{gk}
$$

The derivation uses linear-response theory and identifies $\gamma$ with the coefficient in a macroscopic equation (Fick's law, Navier–Stokes).

**Einstein relation.** The same coefficient appears in the growth of the mean-square displacement of $A$. Writing $A(t) - A(0) = \int_0^t\dot A(s)\,ds$ and using stationarity,

$$
\big\langle[A(t) - A(0)]^2\big\rangle = \int_0^t\!\!\int_0^tC_{\dot A\dot A}(s - s')\,ds\,ds' = 2\int_0^t(t - s)\,C_{\dot A\dot A}(s)\,ds .
$$

Differentiating, $\tfrac d{dt}\langle[A(t) - A(0)]^2\rangle = 2\int_0^tC_{\dot A\dot A}(s)\,ds\to2\gamma$. So at times long compared with the correlation time,

$$
\big\langle[A(t) - A(0)]^2\big\rangle\to2\gamma t .
\label{einstein}
$$

**Self-diffusion.** With $\dot A$ one Cartesian component of a particle velocity, and averaging the three components,

$$
D = \frac13\int_0^\infty\langle\mathbf v_i(t)\cdot\mathbf v_i(0)\rangle dt = \lim_{t\to\infty}\frac{\langle|\mathbf r_i(t) - \mathbf r_i(0)|^2\rangle}{6t},
\label{diffusion}
$$

averaged over all particles. In one dimension the factors become 1 and 2. Shear viscosity and thermal conductivity follow the same pattern with the off-diagonal pressure tensor and the heat flux, which are collective quantities and therefore much noisier. Practical evaluation in simulations, including periodic boundaries and unwrapped coordinates, belongs with the molecular-dynamics analysis tools (Part 7).

## The statistical error of a time average

**Correlated samples.** For $n$ successive samples $A_1, \dots, A_n$ with spacing $\Delta t$, normalized autocorrelation $\rho_k = c_{AA}(k\Delta t)$ and $n$ much longer than the correlation time,

$$
\mathrm{Var}\big(\overline A\big)\approx\frac{\sigma^2(A)}n\Big(1 + 2\sum_{k\ge1}\rho_k\Big) = \frac{\sigma^2(A)}{n}\,2\tau_{\rm int},\qquad\tau_{\rm int} = \tfrac12 + \sum_{k\ge1}\rho_k .
\label{statineff}
$$

The run contains about $n/2\tau_{\rm int}$ independent samples, and $2\tau_{\rm int}$ is the **statistical inefficiency**. Treating the samples as independent underestimates the error by $\sqrt{2\tau_{\rm int}}$. Block averaging estimates the same quantity without computing $\rho_k$; it is developed with the molecular-dynamics analysis tools in Part 7.

## Worked examples

!!! example "Ergodicity, correlation functions and transport (computed for this note)"
    **A non-ergodic oscillator.** $m = k = 1$, canonical $kT = 1$, so $\langle x^2\rangle_{NVT} = 1$. Time averages along single trajectories of energy $E$, over $t = 1000$: $\overline{x^2} = 0.2001$, 1.0005, 3.0014 for $E = 0.2$, 1, 3, i.e. $E/k$, whatever the temperature. Averaging $E/k$ over $10^5$ energies drawn from the canonical distribution $P(E) = e^{-E}$ gives 0.9963: the canonical value is recovered only by averaging over trajectories.

    **Langevin free particle,** $\dot v = -\gamma v + $ random force, $m = kT = 1$, $\gamma = 2$, exact Ornstein–Uhlenbeck steps of $\Delta t = 0.01$, 64 independent particles for $t = 1000$ each. Exact: $C(t) = (kT/m)e^{-\gamma t}$, $D = kT/m\gamma = 0.5$, $\langle\Delta x^2\rangle = 2D\big[t - (1 - e^{-\gamma t})/\gamma\big]$. Measured: $C(0) = 0.9973$, $C(0.5) = 0.3641$ (exact 0.3679), $C(1.5) = 0.0466$ (0.0498).

    | upper limit of Eq. [[#gk]] | $t = 1$ | $t = 2$ | $t = 3$ | $t = 6$ |
    |---|---:|---:|---:|---:|
    | Green–Kubo $D$ | $0.4288\pm0.0028$ | $0.4839\pm0.0046$ | $0.4885\pm0.0061$ | $0.4839\pm0.0092$ |
    | exact running integral | 0.4323 | 0.4908 | 0.4988 | 0.5000 |

    | $t$ | 0.1 | 1 | 4 | 16 |
    |---|---:|---:|---:|---:|
    | MSD | 0.0093 | 0.5645 | 3.445 | 15.23 |
    | exact | 0.0094 | 0.5677 | 3.500 | 15.50 |
    | MSD/2t | 0.047 | 0.282 | 0.431 | 0.476 |

    The Green–Kubo integral reaches its plateau after a few correlation times ($1/\gamma = 0.5$); integrating further only adds noise, as the growing error bar shows. MSD/2t approaches $D$ slowly, because of the $-D(1 - e^{-\gamma t})/\gamma$ offset. The slope between $t = 8$ and 16 removes it: $D = 0.494\pm0.012$.

    **Langevin oscillator,** $\omega_0 = 1$, $\gamma = 0.2$, $kT = 1$, symmetric splitting with $\Delta t = 0.01$, 64 chains for $t = 2000$. $\langle v^2\rangle = 1.0078$, $\langle x^2\rangle = 1.0084$ (both $kT = 1$). Einstein frequency from Eq. [[#einsteinfreq]] (force $-x$): $\omega_E^2 = \langle x^2\rangle/\langle v^2\rangle = 1.0006$, the oscillator's $\omega_0^2$. The VACF follows the exact damped form $e^{-\gamma t/2}\big[\cos\omega_1t - \tfrac\gamma{2\omega_1}\sin\omega_1t\big]$, $\omega_1 = \sqrt{\omega_0^2 - \gamma^2/4}$, to within 0.008 for $t < 15$ ($C(\pi) = -0.739$, exact $-0.732$). Its spectrum peaks at $\omega = 1.005$ and is non-negative to within the noise ($-0.014$ at its lowest).

    **Error of a correlated mean.** An autoregressive series $x_{n+1} = 0.95x_n + \xi_n$ ($\xi$ unit Gaussian), $2\times10^5$ steps: variance 10.33 (exact $1/(1 - 0.95^2) = 10.26$), $\rho_k = 0.95^k$, so $2\tau_{\rm int} = (1 + a)/(1 - a) = 39$. Error of the mean: naive $\sigma/\sqrt n = 0.0072$; with Eq. [[#statineff]] 0.045; observed spread of 20 block means 0.051. The naive error is six times too small.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.1 (time and ensemble averages, Liouville operator, ergodicity, Eqs. (2.1)–(2.10)), Sec. 2.7 (time-correlation functions, Eqs. (2.111)–(2.113); Green–Kubo and Einstein relations, Eqs. (2.114)–(2.118); short-time expansion and Einstein frequency, Eqs. (2.131)–(2.135)). The derivation of the Einstein relation from the Green–Kubo integral (which A&T describe as an integration by parts), the list of correlation-function properties, and the statistical-inefficiency formula are written here; the error analysis of correlated data is treated in A&T Ch. 8, to be cited with the Part 7 analysis notes. The Langevin examples use the exact Ornstein–Uhlenbeck solution and a symmetric kick–drift–friction splitting, standard results not taken from a book in the library. Calculations in `Claude outputs/part1_statistical_mechanics_batch3.py`, section C.
