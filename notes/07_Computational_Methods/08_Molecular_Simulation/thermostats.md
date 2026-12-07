---
id: thermostats
title: Thermostats - velocity rescaling, Berendsen, Andersen, Langevin (BAOAB), Nosé–Hoover and its chains, stochastic velocity rescaling, which ensemble each samples, and their effect on dynamics
summary: Molecular dynamics conserves energy; a thermostat modifies it so that the canonical ensemble is sampled at a prescribed temperature. In the canonical ensemble the kinetic energy fluctuates, with relative variance 2/g for g momentum degrees of freedom, so a correct thermostat must reproduce those fluctuations, not fix the temperature. Isokinetic rescaling removes them and Berendsen weak coupling damps them: both give a non-canonical ensemble. Andersen collisions, Langevin friction plus noise, Nosé–Hoover chains and stochastic velocity rescaling all sample the canonical distribution; the generalized Liouville equation shows why for Nosé–Hoover. A single Nosé–Hoover thermostat is not ergodic for a harmonic oscillator, and strong stochastic coupling slows diffusion. Worked examples: the oscillator under Nosé–Hoover, a chain and Langevin; ten thermostats on a Lennard-Jones liquid, comparing kinetic-energy fluctuations with sqrt(2/g) and diffusion coefficients with the unthermostatted value.
status: in-progress
kind: comparison
level: intermediate
tags: [thermostat, canonical-ensemble, velocity-rescaling, berendsen-thermostat, andersen-thermostat, langevin-dynamics, baoab, nose-hoover, nose-hoover-chains, stochastic-velocity-rescaling, ergodicity, kinetic-energy-fluctuations, molecular-dynamics]
prerequisites: [molecular-dynamics-integrators, fluctuations-and-response-functions, statistical-ensembles-and-partition-functions]
related: [barostats, ergodicity-and-time-correlation-functions, diffusion-msd-and-velocity-autocorrelation, hamiltonian-mechanics-and-phase-space, multiple-time-step-integration]
key: nh
order: 80
date: 2026-12-03
---

## Introduction

Newtonian dynamics conserves the energy, so a molecular-dynamics run samples the microcanonical ensemble. Experiments are done at constant temperature, many properties are easier to interpret in the canonical ensemble, and heat must be removed when a simulation is driven out of equilibrium. A **thermostat** couples the system to a heat bath.

**The familiar picture.** In the canonical ensemble the temperature $T$ is fixed but the kinetic energy is not ([[statistical-ensembles-and-partition-functions]]). Each momentum component is Gaussian with variance $mk_BT$, so the kinetic energy fluctuates, and its fluctuations are a property of the ensemble ([[fluctuations-and-response-functions]]).

**The result.** A thermostat should produce the **canonical distribution**, including the kinetic-energy fluctuations, and should disturb the dynamics as little as possible. **Isokinetic rescaling** and **Berendsen weak coupling** control the average temperature but suppress the fluctuations; their ensemble is not canonical. The **Andersen** and **Langevin** thermostats add random collisions or friction with noise; the **Nosé–Hoover** thermostat adds a deterministic friction variable with its own equation of motion, and **chains** of such variables repair its lack of ergodicity in small or stiff systems. **Stochastic velocity rescaling** combines a global rescaling with a random kinetic-energy update that has the canonical distribution.

**How this note gets there.** It states the target distribution of the kinetic energy, then treats each thermostat: equations, the ensemble it samples (with the generalized Liouville argument for Nosé–Hoover), its integrator, and its effect on dynamics. The examples test the claims on a harmonic oscillator and a Lennard-Jones liquid.

## Notation

- $N$ atoms, masses $m_i$, momenta $\mathbf p_i$; $K=\sum_ip_i^2/2m_i$; $g$: number of momentum degrees of freedom ($3N$, or $3N-3$ when total momentum is conserved, minus constraints).
- $T$: prescribed temperature; $T_{\rm kin}=2K/gk_B$: instantaneous kinetic temperature; $\bar K=\tfrac12gk_BT$.
- $\xi$: friction variable; $Q$: thermostat "mass" (units energy × time²); $\gamma$: Langevin friction rate; $\nu$: Andersen collision rate per particle; $\tau$: a coupling time.

## What a canonical thermostat must produce

In the canonical ensemble the momenta are independent Gaussians, so $2K/k_BT$ is a sum of $g$ squared standard normal variables, a $\chi^2_g$ variable. Its mean is $g$ and its variance $2g$, so

$$
\langle K\rangle=\tfrac12gk_BT,\qquad\frac{\langle\delta K^2\rangle}{\langle K\rangle^2}=\frac2g,\qquad
P(K)\propto K^{g/2-1}e^{-K/k_BT}.
\label{kcanon}
$$

For 108 atoms the relative standard deviation of $K$ is 7.9 %. A thermostat that keeps $T_{\rm kin}$ constant is therefore not canonical. In the microcanonical ensemble the kinetic-energy fluctuations are smaller still, because potential and kinetic energy exchange at fixed total energy.

## Thermostats that are not canonical

**Isokinetic rescaling.** Multiplying all velocities after each step by $\sqrt{T/T_{\rm kin}}$ fixes $T_{\rm kin}$ exactly. In the limit of small steps this is the Gaussian isokinetic dynamics $\dot{\mathbf p}=\mathbf f-\xi\mathbf p$ with $\xi=\sum_i\mathbf p_i\cdot\mathbf f_i/m_i\big/\sum_ip_i^2/m_i$, a Lagrange multiplier that makes $\dot K=0$. The configurational distribution is canonical, $\propto e^{-V/k_BT}$, and the momentum distribution sits on the surface $K=\bar K$.

**Berendsen weak coupling.** Scaling by

$$
\lambda=\left[1+\frac{\delta t}{\tau}\left(\frac{T}{T_{\rm kin}}-1\right)\right]^{1/2}
\label{berendsen}
$$

makes $T_{\rm kin}$ relax towards $T$ with time constant $\tau$, equivalent to a friction $\xi=(1-T/T_{\rm kin})/2\tau$. It is simple and stable, which makes it a good tool for equilibration. Its ensemble is not canonical and depends on $\tau$: isokinetic as $\tau\to0$, microcanonical as $\tau\to\infty$. Kinetic-energy fluctuations are always too small, and the equations are not time-reversible.

## Stochastic thermostats

**Andersen.** At each step every atom, with probability $\nu\delta t$, receives a new velocity drawn from the Maxwell–Boltzmann distribution, a collision with a bath particle. Between collisions the dynamics is Newtonian, moving the system along a constant-energy surface; the collisions move it between surfaces with the Boltzmann weight. The combined process leaves the canonical distribution invariant: Newtonian flow preserves any function of $\mathcal H$, and resampling a velocity from its exact conditional distribution is a move that keeps the joint distribution stationary. Total momentum is not conserved, so $g=3N$.

**Langevin.** Each momentum obeys

$$
d\mathbf p=\mathbf f\,dt-\gamma\mathbf p\,dt+\sqrt{2\gamma mk_BT}\,d\mathbf w ,
\label{langevin}
$$

with $d\mathbf w$ a Wiener increment (independent Gaussians of variance $dt$). The amplitude of the noise is fixed by the fluctuation–dissipation relation so that the Maxwell–Boltzmann distribution is stationary. The force-free friction-plus-noise part has the exact solution $\mathbf p\to e^{-\gamma\delta t}\mathbf p+\sqrt{(1-e^{-2\gamma\delta t})mk_BT}\,\boldsymbol\zeta$, with $\boldsymbol\zeta$ standard normal. The **BAOAB** splitting places it between two half drifts inside velocity Verlet: half kick (B), half drift (A), friction and noise (O), half drift (A), half kick (B). Of the simple splittings of Eq. [[#langevin]] it is the one with the smallest step-size errors in configurational averages.

**Stochastic velocity rescaling.** All velocities are rescaled by a common factor, as in Berendsen, but the target kinetic energy is itself random: $K$ evolves by

$$
dK=(\bar K-K)\frac{dt}{\tau}+2\sqrt{\frac{K\bar K}{g\tau}}\,dW ,
\label{svr}
$$

whose stationary distribution is Eq. [[#kcanon]]. The update over one step can be sampled exactly. Being a global rescaling, it conserves total momentum and barely perturbs individual trajectories, while giving canonical fluctuations.

**Effect on dynamics.** Stochastic thermostats destroy momentum memory at rate $\gamma$ or $\nu$. For collision or friction rates comparable to or larger than the inverse velocity-correlation time, diffusion coefficients and other transport properties are reduced; for small rates they are nearly unaffected, but the canonical distribution is reached slowly.

## Nosé–Hoover

Add one dynamical variable, the friction $\xi=p_\eta/Q$:

$$
\dot{\mathbf r}_i=\frac{\mathbf p_i}{m_i},\qquad\dot{\mathbf p}_i=\mathbf f_i-\xi\mathbf p_i,\qquad
\dot\xi=\frac1Q\left(\sum_i\frac{p_i^2}{m_i}-gk_BT\right),\qquad\dot\eta=\xi .
\label{nh}
$$

When the system is too hot, $\xi$ grows and damps the momenta; when too cold, $\xi$ becomes negative and heats them. The equations are not Hamiltonian, but they conserve

$$
\mathcal H_{\rm NH}=K+V+\frac{Q\xi^2}{2}+gk_BT\eta ,
\label{nhcons}
$$

which serves to check the integration.

**Why the distribution is canonical.** For a flow $\dot{\mathbf x}=\mathbf G(\mathbf x)$ in the extended space $\mathbf x=(\mathbf r,\mathbf p,\xi)$, a stationary density $f$ satisfies $\nabla\cdot(f\mathbf G)=0$, that is, $\dot f=-\kappa f$ along trajectories, where $\kappa=\nabla\cdot\mathbf G$ is the phase-space compressibility. Here only the momentum equations depend on their own variables: $\kappa=\sum_i\partial\dot{\mathbf p}_i/\partial\mathbf p_i=-g\xi$. Try $f\propto\exp[-(K+V+Q\xi^2/2)/k_BT]$. Along a trajectory, $\frac{d}{dt}(K+V+\tfrac12Q\xi^2)=-\xi\sum_ip_i^2/m_i+\xi\left(\sum_ip_i^2/m_i-gk_BT\right)=-gk_BT\xi$, so $\dot f=g\xi f=-\kappa f$. The density is stationary, and integrating out $\xi$ leaves the canonical distribution in $(\mathbf r,\mathbf p)$. This assumes the dynamics is ergodic on the extended space, which is where Nosé–Hoover can fail.

**Choosing $Q$.** Writing $\dot\xi=\tau^{-2}(T_{\rm kin}/T-1)$ with $\tau^2=Q/gk_BT$ shows that $\tau$ is the oscillation period of the thermostat; it should be comparable to the physical time scales of the system. Too small a $Q$ gives fast oscillations that need a small step; too large a $Q$ gives slow equilibration.

**Chains.** For small or stiff systems (an oscillator, a single molecule, a crystal at low temperature) the single thermostat is not ergodic: the trajectory stays on a subset of phase space. A **Nosé–Hoover chain** thermostats $\xi$ itself with a second variable, that one with a third, and so on, with driving forces $G_1=\sum_ip_i^2/m_i-gk_BT$ and $G_j=Q_{j-1}\xi_{j-1}^2-k_BT$. Masses $Q_1=gk_BT\tau^2$ and $Q_j=k_BT\tau^2$ are the usual choice, with $M=3$–5. Chains are integrated by splitting the Liouville operator into thermostat and Newtonian parts, with the thermostat propagators placed outside velocity Verlet ([[molecular-dynamics-integrators]]). Nosé–Hoover conserves total momentum only when it is zero initially, and then $g=3N-3$.

## Which thermostat

- **Equilibration**: Berendsen or rescaling, then switch to a canonical method.
- **Canonical sampling of structure and thermodynamics**: any canonical method. Langevin with BAOAB is robust and accurate; Nosé–Hoover chains and stochastic velocity rescaling are deterministic or nearly so.
- **Dynamical properties**: microcanonical runs started from canonical states, or a weakly coupled global thermostat (stochastic velocity rescaling, Nosé–Hoover chains); compare with an unthermostatted run.
- **Never** report canonical fluctuation properties (heat capacity, compressibility) from rescaling or Berendsen runs.

## Worked examples

!!! example "One harmonic oscillator"
    $m=\omega=k_BT=1$, started at $q=1$, $p=0$. Nosé–Hoover ($Q=1$) and a chain ($M=3$, all $Q_j=1$) integrated to $t=2\times10^4$ with an adaptive eighth-order Runge–Kutta method; Langevin (BAOAB, $\gamma=1$, $\delta t=0.05$) for 2000 independent oscillators. Canonical values: $\langle q^2\rangle=\langle p^2\rangle=1$, $\langle q^4\rangle/3\langle q^2\rangle^2=1$, $P(|q|>2)=0.0455$.

    | thermostat | $\langle q^2\rangle$ | $\langle q^4\rangle/3\langle q^2\rangle^2$ | $\langle p^2\rangle$ | $P(\lvert q\rvert>2)$ | max $\lvert q\rvert$ | phase-plane cells visited |
    |---|---|---|---|---|---|---|
    | Nosé–Hoover | 0.792 | 0.513 | 1.000 | 0.000 | 1.44 | 0.10 |
    | Nosé–Hoover chain, $M=3$ | 0.983 | 0.980 | 0.997 | 0.042 | 3.94 | 0.77 |
    | Langevin, $\gamma=1$ | 0.997 | 1.000 | 0.998 | 0.045 | 5.15 | 0.80 |

    (cells: fraction of a 40×40 grid on $[-4,4]^2$ visited; a canonical sample of the same length has at least one expected visit in 0.77 of the cells). The single thermostat gives the right $\langle p^2\rangle$, as its equation for $\xi$ enforces, but the trajectory never leaves $|q|<1.44$: it is confined to a torus in the extended phase space and is not ergodic. The chain and the Langevin thermostat are canonical within the statistics.

!!! example "Ten thermostats on a Lennard-Jones liquid"
    108 atoms, $\rho^*=0.8442$, $T^*=0.722$, force-shifted Lennard-Jones ($r_c=2.5\sigma$), $\delta t=0.005\tau$; each run $300\tau$ after $10\tau$ from the same state. Canonical $\sqrt{2/g}=0.0786$ ($g=3N$) or 0.0789 ($g=3N-3$). Errors from 10 blocks (fluctuations) and 6 blocks (diffusion, MSD slope between 1 and $4\tau$).

    | thermostat | $\langle T_{\rm kin}\rangle$ | std$(K)/\langle K\rangle$ | $\langle U\rangle/N$ | $D$ |
    |---|---|---|---|---|
    | none (microcanonical) | 0.7304 | 0.0510(6) | −4.554 | 0.0290(6) |
    | isokinetic rescaling | 0.7220 | 0 | −4.563 | 0.0282(4) |
    | Berendsen, $\tau=0.1$ | 0.7220 | 0.0408(2) | −4.563 | 0.0283(3) |
    | Berendsen, $\tau=1$ | 0.7220 | 0.0500(4) | −4.565 | 0.0286(8) |
    | Andersen, $\nu=1$ | 0.7223 | 0.0762(16) | −4.562 | 0.0285(5) |
    | Andersen, $\nu=10$ | 0.7198 | 0.0790(8) | −4.563 | 0.0092(3) |
    | Langevin, $\gamma=1$ | 0.7280 | 0.0794(16) | −4.557 | 0.0303(12) |
    | Langevin, $\gamma=10$ | 0.7226 | 0.0792(7) | −4.561 | 0.0099(3) |
    | Nosé–Hoover chain, $M=3$, $\tau=0.5$ | 0.7234 | 0.0805(14) | −4.565 | 0.0290(8) |
    | stochastic rescaling, $\tau=0.1$ | 0.7231 | 0.0796(10) | −4.566 | 0.0281(6) |

    - **Fluctuations.** Andersen, Langevin, the chain and stochastic rescaling give std$(K)/\langle K\rangle$ within 1–2 standard errors of 0.0786–0.0789. Berendsen gives 0.041–0.050 depending on $\tau$, between isokinetic (0) and microcanonical (0.051): not canonical, as stated.
    - **Averages.** All thermostats give the same $\langle U\rangle/N$ to about 0.01, because the configurational distribution is close to canonical in every case (the microcanonical run is at a slightly higher temperature).
    - **Dynamics.** With $\nu=10$ or $\gamma=10\,\tau^{-1}$ the diffusion coefficient drops to a third of its value; at rates of $1\,\tau^{-1}$ it is unchanged within the errors.
    - **Conservation.** The chain's conserved quantity Eq. [[#nhcons]] (with the chain terms) fluctuates by $2.0\times10^{-4}$ per atom without drift, the same as the energy of the microcanonical run.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.8 (thermostats and their effect on dynamics; Andersen collisions and the choice of $\nu$; Langevin; Lowe–Andersen; Gaussian isokinetic equations, Eqs. (3.62)–(3.63), and their integration; Nosé and Nosé–Hoover equations, Eqs. (3.64)–(3.65), stationary distribution, Liouville splitting, Eqs. (3.66)–(3.67), and the choice of $Q$; lack of ergodicity for the harmonic oscillator; Nosé–Hoover chains, Eqs. (3.68)–(3.75), with $Q_1\approx gk_BT\tau^2$, $Q_j\approx k_BT\tau^2$; momentum conservation; configurational thermostats, Eq. (3.76); Berendsen weak coupling, Eq. (3.77), and its non-canonical, $\tau$-dependent ensemble), Sec. 12.2 (the Langevin equation, Eq. (12.1), fluctuation–dissipation, and the BAOAB algorithm, Eq. (12.3)). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 10.8 (canonical kinetic-energy fluctuations, Eqs. (10.41)–(10.45); the Andersen thermostat). Stochastic velocity rescaling, Eq. [[#svr]], is G. Bussi, D. Donadio and M. Parrinello, "Canonical sampling through velocity rescaling", *J. Chem. Phys.* **126**, 014101 (2007), cited in A&T Sec. 3.8 but not in the library: the exact one-step update used in the example is taken from that paper's appendix (to verify; DOI to verify); the canonical fluctuation it produces in the example is consistent with it. The $\chi^2$ derivation of Eq. [[#kcanon]] and the compressibility argument for the Nosé–Hoover distribution are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4c.py`, section J.
