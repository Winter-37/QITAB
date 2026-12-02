---
id: molecular-dynamics-integrators
title: Molecular dynamics integrators - the Verlet family (position Verlet, leapfrog, velocity Verlet) as one algorithm, Liouville-operator splitting, the Gear predictor-corrector, and choosing the time step in a Lennard-Jones liquid
summary: Molecular dynamics advances Newton's equations for many atoms with one force evaluation per step. The classic (position) Verlet algorithm follows from adding two Taylor expansions; leapfrog stores half-step velocities; velocity Verlet stores on-step velocities. All three generate the same positions, differing only in round-off and in how the velocity is reported. Writing the propagator as an exponential of the Liouville operator and splitting it symmetrically gives velocity Verlet (kick–drift–kick) and its mirror image (drift–kick–drift), both time-reversible and symplectic. The Gear predictor–corrector is of higher order and more accurate at small steps, but it is neither reversible nor symplectic, and its energy drifts at the step sizes used in practice. In a Lennard-Jones liquid at the triple point the Verlet energy fluctuation scales as δt², the Gear drift grows rapidly with δt, and the Einstein frequency gives a rough upper bound of about 0.04τ.
status: in-progress
kind: algorithm
level: intermediate
tags: [molecular-dynamics, verlet-algorithm, leapfrog, velocity-verlet, position-verlet, liouville-operator, operator-splitting, trotter-factorization, gear-predictor-corrector, nordsieck-vector, time-step, energy-conservation, lennard-jones-liquid, einstein-frequency]
prerequisites: [velocity-verlet-and-symplectic-integration, hamiltonian-mechanics-and-phase-space, force-fields-and-model-potentials]
related: [numerical-solution-of-classical-systems, linear-multistep-methods, ergodicity-and-time-correlation-functions, constraint-dynamics-shake-and-rattle, multiple-time-step-integration, periodic-boundary-conditions-and-cutoffs]
key: verlet
order: 20
date: 2026-12-02
---

## Introduction

A molecular-dynamics program spends almost all its time computing forces. The integrator, the rule that turns forces into new positions and velocities, is a few lines of code, but it decides how large a time step is possible, whether the energy stays constant over millions of steps, and whether the trajectory samples the intended ensemble.

**The familiar picture.** [[velocity-verlet-and-symplectic-integration]] derived velocity Verlet and showed why it is the standard choice: it is time-reversible and symplectic, so its energy error stays bounded. [[numerical-solution-of-classical-systems]] compared it with Euler and Runge–Kutta on single particles. This note turns to the many-atom case and to the algorithms found in simulation codes.

**The result.** The **Verlet**, **leapfrog** and **velocity Verlet** algorithms are one algorithm written three ways: they generate the same positions and differ in how velocities are stored. All are obtained by **splitting the Liouville propagator** into drift and kick factors, which is also how constrained, multiple-time-step and thermostatted integrators are built. The older **Gear predictor–corrector** is of higher order but neither reversible nor symplectic; its energy drifts.

**How this note gets there.** It derives the Verlet algorithm from Taylor series, shows the equivalence of the three forms, rederives them by operator splitting, describes the Gear method, and gives the practical rules for the time step. The examples check orders on the oscillator and compare all methods in a 256-atom Lennard-Jones liquid.

## Notation

- $\mathbf r_i(t)$, $\mathbf v_i(t)$, $m_i$: position, velocity and mass of atom $i$; $\mathbf a_i=\mathbf f_i/m_i$ with $\mathbf f_i=-\nabla_{\mathbf r_i}V$.
- $\delta t$: time step. A quantity at step $n$ is written $\mathbf r(t)$, at the next step $\mathbf r(t+\delta t)$.
- $\mathcal H=K+V$: total energy, the conserved quantity of exact Newtonian dynamics.
- In the examples: reduced Lennard-Jones units ([[force-fields-and-model-potentials]]), with time unit $\tau$.

## The Verlet algorithm from Taylor series

Expand the position forward and backward in time:

$$
\mathbf r(t\pm\delta t)=\mathbf r(t)\pm\delta t\,\mathbf v(t)+\tfrac12\delta t^2\mathbf a(t)\pm\tfrac16\delta t^3\dddot{\mathbf r}(t)+O(\delta t^4).
$$

Adding the two expansions cancels the odd terms:

$$
\mathbf r(t+\delta t)=2\mathbf r(t)-\mathbf r(t-\delta t)+\delta t^2\,\mathbf a(t)+O(\delta t^4).
\label{verlet}
$$

This is the **Verlet algorithm** (also called position or Störmer–Verlet). It needs one force evaluation per step and no velocities. Subtracting the expansions gives the velocity, needed only for the kinetic energy:

$$
\mathbf v(t)=\frac{\mathbf r(t+\delta t)-\mathbf r(t-\delta t)}{2\delta t}+O(\delta t^2).
\label{verletv}
$$

The local error of Eq. [[#verlet]] is $O(\delta t^4)$, but errors accumulate over $t/\delta t$ steps, so the global error in positions is $O(\delta t^2)$: the method is second order.

**Round-off.** Eq. [[#verlet]] adds a small term $\delta t^2\mathbf a$ to the difference of two nearly equal large numbers, which loses significant digits. The two other forms avoid this.

## Leapfrog and velocity Verlet

**Leapfrog** stores velocities at half steps:

$$
\mathbf v(t+\tfrac12\delta t)=\mathbf v(t-\tfrac12\delta t)+\delta t\,\mathbf a(t),\qquad
\mathbf r(t+\delta t)=\mathbf r(t)+\delta t\,\mathbf v(t+\tfrac12\delta t).
\label{leapfrog}
$$

Eliminating the velocities reproduces Eq. [[#verlet]]: write the position update at two consecutive steps, subtract, and use the velocity update,
$\mathbf r(t+\delta t)-\mathbf r(t)=\mathbf r(t)-\mathbf r(t-\delta t)+\delta t[\mathbf v(t+\tfrac12\delta t)-\mathbf v(t-\tfrac12\delta t)]=\mathbf r(t)-\mathbf r(t-\delta t)+\delta t^2\mathbf a(t)$.
The on-step velocity, for the kinetic energy, is the average

$$
\mathbf v(t)=\tfrac12\left[\mathbf v(t-\tfrac12\delta t)+\mathbf v(t+\tfrac12\delta t)\right],
\label{lfvel}
$$

which equals the central difference Eq. [[#verletv]].

**Velocity Verlet** stores on-step velocities ([[velocity-verlet-and-symplectic-integration#vv]]):

$$
\mathbf v(t+\tfrac12\delta t)=\mathbf v(t)+\tfrac12\delta t\,\mathbf a(t),\quad
\mathbf r(t+\delta t)=\mathbf r(t)+\delta t\,\mathbf v(t+\tfrac12\delta t),\quad
\mathbf v(t+\delta t)=\mathbf v(t+\tfrac12\delta t)+\tfrac12\delta t\,\mathbf a(t+\delta t).
\label{vvsteps}
$$

The first and third lines of two consecutive steps combine into the leapfrog velocity update, so the position sequence is again that of Eq. [[#verlet]], and the on-step velocity $\mathbf v(t)=\mathbf v(t-\tfrac12\delta t)+\tfrac12\delta t\,\mathbf a(t)$ is the same as Eq. [[#lfvel]]. The three forms are one algorithm. Velocity Verlet is the most convenient: positions and velocities are available at the same time, and it starts from $\mathbf r(0)$, $\mathbf v(0)$ alone.

## The same algorithm from the Liouville operator

For a Hamiltonian system the time evolution of any phase function is generated by the **Liouville operator** ([[hamiltonian-mechanics-and-phase-space]]),

$$
iL=\sum_i\left[\mathbf v_i\cdot\frac{\partial}{\partial\mathbf r_i}+\frac{\mathbf f_i}{m_i}\cdot\frac{\partial}{\partial\mathbf v_i}\right]\equiv iL_r+iL_p,
\qquad A(t)=e^{iLt}A(0).
\label{liouville}
$$

Each part alone is exactly solvable. $e^{iL_r\tau}$ shifts positions at constant velocity (a **drift**, $\mathbf r\to\mathbf r+\tau\mathbf v$); $e^{iL_p\tau}$ shifts velocities at fixed positions (a **kick**, $\mathbf v\to\mathbf v+\tau\mathbf f/m$). The two parts do not commute, but the symmetric (Trotter or Strang) factorization

$$
e^{iL\delta t}=e^{iL_p\delta t/2}\,e^{iL_r\delta t}\,e^{iL_p\delta t/2}+O(\delta t^3)
\label{split}
$$

is accurate to second order, the $O(\delta t^2)$ commutator terms cancelling by symmetry. Read from right to left, it is a half kick, a full drift and a half kick: velocity Verlet, Eq. [[#vvsteps]]. Each factor is the exact flow of a Hamiltonian ($K$ or $V$), so it preserves phase-space volume; a product of such maps is symplectic, and the symmetric product is time-reversible because its inverse is the same product with $\delta t\to-\delta t$.

Exchanging the roles gives the **drift–kick–drift** variant,

$$
e^{iL\delta t}\approx e^{iL_r\delta t/2}\,e^{iL_p\delta t}\,e^{iL_r\delta t/2},
\label{dkd}
$$

which is also second order, symplectic and reversible, with one force evaluation per step. Repeated steps of either variant alternate full drifts and full kicks; the difference is where the force is evaluated. Drift–kick–drift evaluates it at positions half a drift away from its reported on-step positions, so its reported trajectory differs from that of velocity Verlet by $O(\delta t^2)$.

The splitting view is the general recipe of modern molecular dynamics: constraint forces ([[constraint-dynamics-shake-and-rattle]]), fast and slow forces ([[multiple-time-step-integration]]) and thermostat variables are added as further factors in a symmetric product.

## The Gear predictor–corrector

Before symplectic methods were understood, the standard high-accuracy choice was Gear's predictor–corrector. It carries the scaled time derivatives of the positions (a **Nordsieck vector**)

$$
\mathbf r_0=\mathbf r,\quad \mathbf r_1=\delta t\,\dot{\mathbf r},\quad \mathbf r_2=\tfrac{\delta t^2}{2!}\ddot{\mathbf r},\quad \mathbf r_3=\tfrac{\delta t^3}{3!}\dddot{\mathbf r},\quad \mathbf r_4=\tfrac{\delta t^4}{4!}\mathbf r^{(4)}.
$$

**Predict** by Taylor series, which in these variables is multiplication by Pascal's triangle:

$$
\begin{pmatrix}\mathbf r_0^p\\ \mathbf r_1^p\\ \mathbf r_2^p\\ \mathbf r_3^p\\ \mathbf r_4^p\end{pmatrix}=
\begin{pmatrix}1&1&1&1&1\\0&1&2&3&4\\0&0&1&3&6\\0&0&0&1&4\\0&0&0&0&1\end{pmatrix}
\begin{pmatrix}\mathbf r_0\\ \mathbf r_1\\ \mathbf r_2\\ \mathbf r_3\\ \mathbf r_4\end{pmatrix}.
\label{gearpred}
$$

**Evaluate** the force at the predicted positions and form the discrepancy between the predicted and the actual scaled acceleration, $\Delta\mathbf r_2=\tfrac12\delta t^2\,\mathbf f(\mathbf r_0^p)/m-\mathbf r_2^p$. **Correct** every component in proportion:

$$
\mathbf r_k=\mathbf r_k^p+c_k\,\Delta\mathbf r_2,\qquad (c_0,c_1,c_2,c_3,c_4)=\left(\tfrac{19}{120},\tfrac34,1,\tfrac12,\tfrac1{12}\right).
\label{gearcorr}
$$

These are the coefficients of the five-value method for second-order equations; they are chosen to make the scheme stable and of high order. The method uses one force evaluation per step, like Verlet, but more memory, and it is neither time-reversible nor symplectic. Its local accuracy is higher, so at very small steps its energy fluctuations are smaller; at the step sizes that make simulations affordable, its energy drifts steadily. Modern texts and codes have dropped it for that reason.

## Choosing the time step

- **Physical scale.** The fastest motion sets the step. For an atomic liquid a useful measure is the **Einstein frequency**, the frequency of an atom vibrating in the frozen cage of its neighbours, $\omega_E^2=\langle|\mathbf f_i|^2\rangle/(3m_ik_BT)$ ([[ergodicity-and-time-correlation-functions#einsteinfreq]]). A first estimate is $\delta t\approx t_E/10$ with $t_E=2\pi/\omega_E$. For molecules the fastest bond vibration dominates (about 10 fs for an X–H stretch), which is why bonds to hydrogen are often constrained.
- **Energy test.** Switch off any thermostat and run in the microcanonical ensemble. For a Lennard-Jones system, energy fluctuations of about one part in $10^4$ are usually considered acceptable. For a symplectic method the rms fluctuation should scale as $\delta t^2$ (the shadow Hamiltonian differs from $\mathcal H$ by $O(\delta t^2)$): run the same physical time with several $\delta t$ and check that $\sqrt{\langle\delta\mathcal H^2\rangle}$ against $\delta t^2$ is a straight line.
- **Drift.** A slow systematic drift indicates a discontinuity in the potential or forces (for example at a cutoff, [[periodic-boundary-conditions-and-cutoffs]]), too large a step, or a program error. It must be absent over tens of thousands of steps.

## Worked examples

!!! example "Orders on the harmonic oscillator"
    $\omega=1$, $q(0)=1$, $p(0)=0$, error $|q(10)-\cos 10|$:

    | $\delta t$ | 0.1 | 0.05 | 0.025 | 0.0125 |
    |---|---|---|---|---|
    | velocity Verlet | 2.28e-3 | 5.67e-4 | 1.42e-4 | 3.54e-5 |
    | drift–kick–drift | 2.28e-3 | 5.67e-4 | 1.42e-4 | 3.54e-5 |
    | Gear, five values | 3.15e-6 | 8.52e-8 | 1.93e-9 | 1.70e-11 |

    Both Verlet variants are second order (ratio 4 per halving). Gear's error is three to six orders of magnitude smaller, with observed orders 5.2, 5.5 and 6.8 for the successive halvings. Over long times the picture reverses: at $\omega\delta t=0.1$ the velocity-Verlet energy ratio $E(t)/E(0)$ is 0.99945, 0.99758, 0.99763 at $t=10^2,10^3,10^4$ (bounded oscillation), while Gear's is 1.00007, 1.00074, 1.00743, growing linearly with time.

!!! example "Integrators in a Lennard-Jones liquid"
    256 atoms, $\rho^*=0.8442$, force-shifted Lennard-Jones with $r_c=2.5\sigma$ (so that energy changes come from the integrator alone), melted at $T^*=1.5$ and equilibrated at $T^*=0.722$ (mean-square displacement 0.37$\sigma^2$ over $t=2\tau$, a liquid); then microcanonical runs of $t=4\tau$ from the same state, $E/N=-3.451$. Fluctuation $\sqrt{\langle\delta\mathcal H^2\rangle}/N$ and drift of $\mathcal H/N$ per $\tau$:

    | $\delta t/\tau$ | Verlet (all three forms) rms | drift | drift–kick–drift rms | Gear rms | Gear drift |
    |---|---|---|---|---|---|
    | 0.001 | 4.94e-6 | +1.4e-7 | 5.86e-6 | 7.57e-7 | +3.5e-8 |
    | 0.002 | 2.09e-5 | +2.2e-7 | 2.57e-5 | 4.03e-6 | +2.3e-6 |
    | 0.004 | 8.16e-5 | +4.2e-6 | 1.01e-4 | 8.75e-5 | +7.5e-5 |
    | 0.005 | 1.29e-4 | +3.9e-6 | 1.61e-4 | 2.41e-4 | +2.1e-4 |
    | 0.008 | 3.34e-4 | +1.0e-5 | 3.55e-4 | 1.94e-3 | +1.7e-3 |

    - **Scaling.** Halving the step reduces the Verlet fluctuation by 3.91 and 4.23 (from 0.004 to 0.002 and from 0.002 to 0.001): the $\delta t^2$ law. At $\delta t=0.005\tau$ (10.8 fs for argon) the relative fluctuation is $3.7\times10^{-5}$, well inside the one-in-$10^4$ guide.
    - **Gear.** Better by a factor of 6.5 at $\delta t=0.001$, comparable at 0.004, and worse beyond, where its drift per $\tau$ exceeds its fluctuation: after 1000 $\tau$ at $\delta t=0.005$ the energy would have risen by about 0.2$\varepsilon$ per atom.
    - **One algorithm.** After 10 and 100 steps of $\delta t=0.004$, positions from leapfrog differ from velocity Verlet by at most $9\times10^{-16}$ and $5\times10^{-15}$, those from the position form Eq. [[#verlet]] by $3\times10^{-14}$ and $3\times10^{-13}$ (more round-off, as expected). The drift–kick–drift trajectory differs by $2\times10^{-4}$ and $8\times10^{-4}$: a genuinely different method. After $t=4\tau$ even the round-off differences have grown (to $10^{-9}$ and $10^{-7}$) through the chaos of the many-body dynamics, while the energies agree.
    - **Einstein frequency.** Averaged over an equilibrium run ($T_{\rm kin}=0.737$), $\omega_E=16.44\,\tau^{-1}$, so $t_E=0.382\tau$ and the rough guide $t_E/10$ gives $0.038\tau$ (82 fs for argon). The guide is an upper estimate: at $\delta t=0.008\tau$ the fluctuation is already $10^{-4}$ of $|\mathcal H|$, and the step sizes used in practice ($0.002$–$0.005\tau$) are well below it.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.2 (desirable properties of an algorithm; velocity Verlet, Eqs. (3.11)–(3.12); Verlet, Eqs. (3.13)–(3.15); leapfrog, Eqs. (3.16)–(3.17); Liouville splitting, Eqs. (3.18)–(3.21); the remark that predictor–corrector methods (Gear, 1966, 1971) were used historically, and the reasons for preferring Verlet), Sec. 3.6 (checks on accuracy: one part in $10^4$; the rms-versus-$\delta t^2$ test attributed to Andersen; $\delta t$ about a tenth of the Einstein period, with $\omega_E$ from Eq. (2.135); causes of drift). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 10.4 (Verlet from Taylor series, Eqs. (10.5)–(10.8)), Sec. 10.5 (Euler, leapfrog and velocity Verlet, Eqs. (10.11)–(10.18); the equivalence of Verlet and velocity Verlet is their Question 80). The Gear five-value corrector coefficients (19/120, 3/4, 1, 1/2, 1/12) are the standard values for second-order equations from C. W. Gear, *Numerical Initial Value Problems in Ordinary Differential Equations* (Prentice-Hall, 1971), which is not in the library: to verify. They are consistent with the high order observed in the oscillator test above. The equivalence proofs and the splitting argument are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4a.py`, section B, with routines in `Claude outputs/md_lib.py`.
