---
id: numerical-solution-of-classical-systems
title: Numerical solution of classical equations of motion - pendulum, Kepler orbit, Morse oscillator and Hénon–Heiles with Euler, RK4 and velocity Verlet
summary: Hamilton's equations are integrated numerically for four model systems, comparing forward Euler, classical RK4 and velocity Verlet at equal cost (equal numbers of force evaluations). Forward Euler pumps energy in until the motion changes character: the pendulum starts rotating, the Kepler orbit spirals outward, the Hénon–Heiles particle escapes. RK4 is accurate per step but its energy drifts steadily, here downward until the pendulum comes to rest. Velocity Verlet keeps the energy error bounded and of order h² for as long as the run lasts, conserves the angular momentum of a central-force orbit exactly, and reproduces the anharmonic period of a Morse oscillator; its residual error appears as a phase error (perihelion precession). In the chaotic regime of the Hénon–Heiles potential, Poincaré sections and Lyapunov exponents separate regular from chaotic orbits: none of 60 starting points is chaotic at E = 1/12, 16 at E = 1/8 and 42 at E = 1/6.
status: in-progress
kind: comparison
level: intermediate
tags: [numerical-integration, equations-of-motion, pendulum, kepler-problem, morse-oscillator, henon-heiles, chaos, poincare-section, lyapunov-exponent, energy-conservation, velocity-verlet, runge-kutta, euler-method, symplectic-integrator, angular-momentum-conservation]
prerequisites: [hamiltonian-mechanics-and-phase-space, runge-kutta-methods, velocity-verlet-and-symplectic-integration]
related: [euler-methods-and-convergence, numerical-integration-of-odes, diatomic-vibration-and-anharmonicity, numerov-method, harmonic-oscillator-analytic-solution]
key: morseT
order: 30
date: 2026-12-02
---

## Introduction

Few mechanical problems can be solved in closed form. A pendulum at large amplitude needs elliptic integrals, three gravitating bodies or a vibrating polyatomic molecule need a computer. Molecular dynamics is nothing but the numerical solution of Hamilton's equations for many atoms, so the behaviour of integrators on small, well-understood systems is the best guide to what they will do on large ones.

**The familiar picture.** A simulated planet should come back to where it started after one year, and keep doing so. A simple stepping scheme that makes a small error every step may instead send it slowly spiralling outward or inward. Accuracy per step is not the same thing as fidelity over a long time.

**The result.** At equal cost, **forward Euler** destroys the qualitative character of the motion within a few periods. **RK4** is very accurate per step but its errors accumulate as a steady **energy drift**. **Velocity Verlet**, a symplectic method, has a larger error per step yet keeps the energy within a fixed band forever and preserves exactly the symmetries built into its splitting (angular momentum for central forces). Its error shows up as a **phase error** instead. In a **chaotic** system no integrator follows an individual trajectory for long, and the useful questions become statistical: which parts of phase space are regular, and how fast nearby trajectories separate (**Lyapunov exponent**).

**How this note gets there.** It sets up the comparison, then treats the pendulum (amplitude-dependent period, separatrix), the Kepler orbit (two extra constants of motion), the Morse oscillator (anharmonic vibration of H₂) and the Hénon–Heiles system (transition to chaos).

## Setting up the comparison

**Equations.** For $H = \sum_i p_i^2/2m_i + V(\mathbf q)$, Hamilton's equations are $\dot q_i = p_i/m_i$, $\dot p_i = F_i(\mathbf q) = -\partial V/\partial q_i$ ([[hamiltonian-mechanics-and-phase-space]]).

**Methods.**

- **Forward Euler:** $\mathbf q_{n+1} = \mathbf q_n + h\mathbf p_n/m$, $\mathbf p_{n+1} = \mathbf p_n + h\mathbf F(\mathbf q_n)$. First order, one force per step ([[euler-methods-and-convergence]]).
- **RK4** applied to the $2n$ first-order equations. Fourth order, four forces per step ([[runge-kutta-methods]]).
- **Velocity Verlet:** half kick, drift, new force, half kick. Second order, symplectic, time reversible, one force per step ([[velocity-verlet-and-symplectic-integration]]).

**Equal cost.** Force evaluations dominate the cost of molecular dynamics, so the methods are compared at the same number of force evaluations: the RK4 step is four times the Verlet and Euler step.

**Diagnostics.**

- maximum energy error over the run, and the final error, which separates a bounded oscillation from a drift;
- other constants of motion (angular momentum);
- the period or orbit orientation, which measures phase error.

**Exact angular momentum in Verlet.** For a central force $\mathbf F\parallel\mathbf q$, a kick $\mathbf p\to\mathbf p + \tfrac h2\mathbf F$ does not change $\mathbf q\times\mathbf p$, and a drift $\mathbf q\to\mathbf q + h\mathbf p/m$ does not either. Each substep conserves $\mathbf L$ exactly, so the whole step does, to round-off. RK4 mixes the stages and conserves $\mathbf L$ only to its truncation error.

## The pendulum

$H = p^2/2 - \cos q$ (units $m = l = g = 1$, small-amplitude period $2\pi$). At amplitude $\theta_0$ the energy is $E_0 = -\cos\theta_0$, and the period is $T = 4K(\sin^2\tfrac{\theta_0}2)$ ([[lagrangian-mechanics]]). Near the separatrix ($\theta_0\to\pi$) the motion slows strongly at the turning points, a demanding test. A small energy error can also push the trajectory across the separatrix, from libration to rotation: a qualitative failure.

## The Kepler orbit

$H = \mathbf p^2/2 - 1/r$ in the plane (units $GM = 1$, semi-major axis $a = 1$, period $2\pi$). Constants of motion: $E = -1/2a$, $L_z = \sqrt{a(1 - e^2)}$, and the Laplace–Runge–Lenz vector $\mathbf A = \mathbf p\times\mathbf L - \mathbf r/r$, which points to the perihelion and has length $e$. A constant $\mathbf A$ means a closed, non-precessing ellipse. The direction of $\mathbf A$ is a sensitive measure of phase error: a numerical method that keeps $E$ and $L_z$ but not $\mathbf A$ produces a rosette orbit.

## The Morse oscillator

**Model.** The H₂ bond as a Morse oscillator, $V(r) = D_e\big(1 - e^{-a(r - R_e)}\big)^2$, with the parameters of [[numerov-method]] ($D_e/hc = 38\,297$ cm⁻¹, $\omega_e/2\pi c = 4403.2$ cm⁻¹), reduced mass $\mu = m_{\rm H}/2 = 918.58\,m_e$ and $a = \omega_e\sqrt{\mu/2D_e} = 1.0293$ bohr⁻¹, in atomic units.

**Exact classical period.** With $x = r - R_e$ and the substitution $u = e^{-ax}$,

$$
T(E) = 2\int_{x_-}^{x_+}\frac{dx}{\sqrt{2(E - V)/\mu}}
= \frac2a\sqrt{\frac\mu2}\int_{u_-}^{u_+}\frac{du}{u\sqrt{E - D_e(1 - u)^2}}
= \frac{2\pi}{a}\sqrt{\frac{\mu}{2(D_e - E)}} = \frac{T_0}{\sqrt{1 - E/D_e}},
\label{morseT}
$$

with $T_0 = 2\pi/\omega_e$ the harmonic period. The last integral is elementary ($\int du/(u\sqrt{\alpha + \beta u + \gamma u^2})$ between the two roots is $\pi/\sqrt{-\alpha}$ for $\alpha = E - D_e < 0$). The classical frequency falls linearly in $\sqrt{D_e - E}$ and vanishes at dissociation, the classical counterpart of the converging vibrational levels in [[diatomic-vibration-and-anharmonicity]].

**Time-step limit.** For a harmonic force Verlet is stable for $h\omega < 2$. For an anharmonic bond the relevant frequency is the local one at the stiffest point visited, the repulsive inner turning point, which is higher than $\omega_e$.

## The Hénon–Heiles system

Two coupled oscillators with cubic coupling (Goldstein's dimensionless form):

$$
H = \tfrac12(p_x^2 + p_y^2) + \tfrac12(x^2 + y^2) + x^2y - \tfrac13y^3,\qquad
\ddot x = -x - 2xy,\quad\ddot y = -y - x^2 + y^2 .
$$

For $E < 1/6$ the motion is confined inside a closed equipotential; at $E = 1/6$ it becomes a triangle with saddle points at its corners, through which the particle can escape. Apart from $H$ there is no second constant of motion in general.

**Poincaré section.** Record $(y, p_y)$ each time the trajectory crosses $x = 0$ with $p_x > 0$. On the section a regular (quasi-periodic) orbit lies on a closed curve, the trace of an invariant torus, while a chaotic orbit fills an area.

**Lyapunov exponent.** Propagate a small deviation $\delta\boldsymbol\eta$ with the linearized equations along the trajectory, renormalizing it periodically, and average the logarithmic growth:

$$
\lambda = \lim_{t\to\infty}\frac1t\ln\frac{|\delta\boldsymbol\eta(t)|}{|\delta\boldsymbol\eta(0)|}.
$$

$\lambda > 0$ means exponential separation of neighbouring trajectories (chaos); for regular orbits the finite-time estimate decays toward zero like $\ln t/t$. An integration error of $\varepsilon$ is then amplified to order 1 after a time of about $\ln(1/\varepsilon)/\lambda$, after which the computed trajectory is no longer the true one from the same start. Statistical properties (which region is chaotic, average energies) remain reliable when the integrator conserves energy well.

## Worked examples

!!! example "Four systems, three integrators (computed for this note)"
    **Pendulum at $\theta_0 = 150°$** ($E_0 = 0.866025$, period 11.0722525815), 1000 periods. Maximum energy error:

    | force evaluations per period | forward Euler | RK4 | velocity Verlet |
    |---:|---:|---:|---:|
    | 40 | 67 (rotating) | 1.9 (comes to rest) | $2.5\times10^{-2}$ |
    | 80 | 250 (rotating) | 1.9 (comes to rest) | $6.2\times10^{-3}$ |
    | 160 | 330 (rotating) | 0.19 (drift) | $1.5\times10^{-3}$ |

    Forward Euler crosses the separatrix within the first periods and then whirls ever faster. RK4 loses energy steadily: at 40 and 80 evaluations per period the pendulum ends hanging at rest ($E\approx-1$). The Verlet error falls by 4 for each halving of the step, as for a second-order method, and does not grow with time.

    **Kepler orbit, $e = 0.5$,** 100 orbits ($E_0 = -0.5$, $L_0 = 0.866025$):

    | evaluations per orbit | method | max $|\Delta E|$ | final $\Delta E$ | max $|\Delta L_z|$ | perihelion rotation after 100 orbits |
    |---:|---|---:|---:|---:|---:|
    | 200 | Euler | 0.54 | +0.54 | 0.54 | +11.9° |
    | 200 | RK4 | $4.8\times10^{-2}$ | $-4.8\times10^{-2}$ | $1.3\times10^{-2}$ | +6.8° |
    | 200 | Verlet | $1.3\times10^{-3}$ | $+1.3\times10^{-3}$ | $1.7\times10^{-14}$ | −22.2° |
    | 800 | Euler | 0.46 | +0.46 | 0.44 | +3.2° |
    | 800 | RK4 | $4.7\times10^{-5}$ | $-4.6\times10^{-5}$ | $1.2\times10^{-5}$ | +0.029° |
    | 800 | Verlet | $8.4\times10^{-5}$ | $+2.3\times10^{-5}$ | $1.5\times10^{-14}$ | −1.39° |

    Verlet conserves $L_z$ to round-off, as shown above, and its energy error oscillates without drifting. Its error appears as a slow rotation of the orbit, shrinking 16-fold (as $h^2$) when the step is quartered. At 800 evaluations RK4 is more accurate in orientation, but its energy and angular momentum drift in one direction: run long enough, its orbit decays.

    **Morse H₂.** $T_0 = 2\pi/\omega_e = 313.181$ a.u. = 7.575 fs. Velocity Verlet with $h = T_0/200$, 20 periods, period from successive inner turning points:

    | $E/D_e$ | exact period, Eq. [[#morseT]] | Verlet | max $|\Delta E|/D_e$ | range of $r$ (bohr) |
    |---:|---:|---:|---:|---|
    | 0.1 | 330.122 a.u. (7.985 fs) | 330.107 | $3.3\times10^{-5}$ | 1.134–1.770 |
    | 0.5 | 442.905 a.u. (10.713 fs) | 442.839 | $2.5\times10^{-4}$ | 0.881–2.594 |
    | 0.9 | 990.366 a.u. (23.956 fs) | 988.964 | $5.6\times10^{-4}$ | 0.753–4.283 |

    The period grows as $(1 - E/D_e)^{-1/2}$, and the orbit becomes strongly asymmetric, reaching far out on the soft side. At $E = 0.1D_e$, the maximum energy error over 4000 steps against the number of steps per harmonic period:

    | steps per $T_0$ | 40 | 20 | 10 | 7 | 6 |
    |---|---:|---:|---:|---:|---:|
    | $h\omega_e$ | 0.157 | 0.314 | 0.628 | 0.898 | 1.047 |
    | max $|\Delta E|/D_e$ | $8.2\times10^{-4}$ | $3.3\times10^{-3}$ | $1.3\times10^{-2}$ | $3.5\times10^{-2}$ | 0.11 |

    The error follows $h^2$ for small steps and then rises faster: at the inner turning point the curvature of the Morse potential is 2.15 times the harmonic value, so the local frequency is $1.47\,\omega_e$ and the effective $h\omega$ approaches the stability limit sooner than $\omega_e$ suggests.

    **Hénon–Heiles.** Single orbit at $E = 1/8$ ($x = 0$, $y = 0.1$, $p_y = 0$), to $t = 2000$, equal cost: forward Euler ($h = 0.01$) gains energy until it passes the escape energy 1/6 at $t\approx26$ and leaves the well. Velocity Verlet ($h = 0.05$) has maximum energy error $9.0\times10^{-5}$. RK4 ($h = 0.2$) drifts to $-3.2\times10^{-3}$.

    For the sections, 60 starting points on the line $x = 0$, $p_y = 0$ across the accessible range of $y$, integrated with RK4 at $h = 0.02$ to $t = 3000$ (energy error below $10^{-7}$), with the Lyapunov exponent from the linearized equations, renormalized every 50 steps:

    | $E$ | chaotic starts ($\lambda > 0.01$) | $\lambda$ of regular orbits | median $\lambda$ of chaotic orbits |
    |---|---:|---|---:|
    | 1/12 | 0 of 60 | $\le3\times10^{-4}$ | – |
    | 1/8 | 16 of 60 | $\le1.6\times10^{-3}$ | 0.050 |
    | 1/6 | 42 of 60 | $\le8.3\times10^{-3}$ | 0.129 |

    ![Poincaré sections of the Hénon–Heiles system at three energies](henon-heiles-sections.png)

    At $E = 1/12$ every orbit lies on a closed curve. At $E = 1/8$ the islands of regular motion survive, but a chaotic sea fills the space between them. At $E = 1/6$ only small islands remain. The separation into regular and chaotic orbits is the same whichever stable integrator is used. The particular sequence of points of a chaotic orbit is not: with $\lambda\approx0.13$, an error of $10^{-8}$ grows to order 1 by $t\approx140$.

## Lessons for molecular dynamics

- **Bounded energy error matters more than error per step** for long runs; this is why velocity Verlet is the default MD integrator.
- **The time step is set by the fastest local motion**, usually bond stretches involving hydrogen near their repulsive turning points, not by the harmonic frequency.
- **Exact conservation laws** that the integrator respects by construction (angular momentum for central forces, total momentum for pair forces) are free checks of an implementation.
- **Chaos** makes individual many-atom trajectories unreproducible after picoseconds; MD results are averages, which is the subject of statistical mechanics.

## Source

Goldstein, Poole and Safko, *Classical Mechanics*, 3rd ed. (Addison-Wesley, 2002), Sec. 3.7 (Kepler orbits; semi-major axis $a = -k/2E$ and eccentricity, Eqs. (3.55)–(3.64)), Sec. 3.9 (Laplace–Runge–Lenz vector, Eqs. (3.82)–(3.87)), Sec. 11.4 (Liapunov exponents, the book's spelling), Sec. 11.6 (Hénon–Heiles Hamiltonian and its Poincaré sections, Eqs. (11.17)–(11.24); the sections at E = 1/12, 1/8 and 1/6 are Goldstein's Figs. 11.8(a)–(c), from Hénon's 1983 Les Houches lectures, recomputed here). Goldstein describes the chaotic region of Hénon–Heiles as a cross section of a "strange attractor"; Hamiltonian flows have no attractors (Liouville), so this note says "chaotic sea". The Morse period formula, Eq. [[#morseT]], is derived here; the H₂ Morse parameters are those of [[numerov-method]]. The integrators, the Lyapunov-exponent estimate (tangent-vector propagation with renormalization) and all numbers are computed here; the figure is produced by the same script. Calculations in `Claude outputs/part1_classical_mechanics_batch2.py`, section C.
