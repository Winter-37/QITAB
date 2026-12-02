---
id: numerical-integration-of-odes
title: Stiffness, implicit methods and choosing an ODE solver
summary: The accuracy of an ODE integrator is set by its order, but the largest usable step is often set by stability. For y' = λy every explicit method has a bounded stability region, so a system with decay rates much faster than the time scale of interest (stiff) forces tiny steps long after the fast modes have died out. Implicit methods (backward Euler, BDF, Radau IIA) are stable for any step on decaying modes, at the price of a Newton solve with the Jacobian at each step. General-purpose integrators also drift slowly in the energy of a Hamiltonian system, which motivates symplectic integrators for dynamics. The note ends with a guide to choosing a solver: explicit Runge–Kutta pairs for non-stiff problems, Adams methods when f is expensive and smooth, BDF or Radau for stiff problems, and symplectic methods for long Hamiltonian runs. Worked examples: a stiff consecutive reaction, the explicit stability limit, and RK4 energy drift.
status: in-progress
kind: theory
level: intermediate
tags: [ode-integration, stiffness, stability-region, implicit-euler, bdf, radau, a-stability, implicit-methods, newton-iteration, energy-drift, ode-solver-choice, kinetics]
prerequisites: [runge-kutta-methods, linear-multistep-methods]
related: [euler-methods-and-convergence, velocity-verlet-and-symplectic-integration, first-order-differential-equations, laplace-transform]
key: bestab
order: 40
date: 2026-12-02
---

## Introduction

The previous notes built explicit integrators of increasing order and showed how to control their accuracy. Accuracy, however, is not always what limits the step. In chemical kinetics, in electronic dynamics coupled to nuclei, and in discretized diffusion, the equations contain processes on wildly different time scales, and explicit methods then need absurdly small steps for reasons that have nothing to do with accuracy.

**The familiar picture.** Filming a snail crawling past a hummingbird's feeder: the hummingbird leaves within a second, but if the camera's frame rate is tied to the fastest thing that was ever in the scene, the snail's hour-long journey costs millions of frames.

**The result.** A problem is **stiff** when its fastest decay rate is much larger than the rate at which the solution of interest changes. Every explicit method is then limited by its bounded **stability region**. **Implicit methods**, which evaluate the right-hand side at the new time and solve for it, can be stable for any step on decaying modes (**A-stability**). A separate long-time issue arises for Hamiltonian systems, where non-symplectic methods **drift** in energy. Together these considerations, plus cost and smoothness, decide which solver to use.

**How this note gets there.** It recalls the one-step and multistep methods, analyses stability on the test equation, defines stiffness, introduces implicit methods, discusses long-time behaviour, and closes with a guide to solver choice and worked examples.

## The methods so far

- **Euler methods** and the convergence argument (local error $O(h^{p+1})$, global error $O(h^p)$, round-off floor): [[euler-methods-and-convergence]].
- **Runge–Kutta methods**, their order conditions, stability functions and embedded pairs with adaptive steps: [[runge-kutta-methods]].
- **Linear multistep methods** (Adams, BDF), zero-stability and Dahlquist's barriers: [[linear-multistep-methods]].

Notation as there: $y' = f(t, y)$, step $h$, test equation $y' = \lambda y$ with $z = h\lambda$.

## Stability and stiffness

**The test equation.** Applied to $y' = \lambda y$ with $\mathrm{Re}\,\lambda < 0$, whose exact solution decays, a one-step method multiplies $y$ by its stability function $R(z)$ at every step. The numerical solution decays only if $|R(z)| < 1$, which defines the **stability region**. For explicit Euler $R = 1 + z$, a disc of radius 1 around $-1$: on the real axis, $h < 2/|\lambda|$. For RK4 the real interval is $h|\lambda| < 2.785$. Every explicit method has a bounded stability region, because $R$ is a polynomial.

**Systems.** For $\mathbf y' = \mathbf A\mathbf y$ with $\mathbf A$ diagonalizable, each eigenvalue $\lambda_i$ gives an independent mode, and $h\lambda_i$ must lie in the stability region for every $i$. For a nonlinear system the eigenvalues of the Jacobian $\partial\mathbf f/\partial\mathbf y$ play this role locally.

**Stiffness.** A system is stiff when it contains decay rates much faster than the time scale of interest. The fast modes die out almost at once, but an explicit method must still keep $h|\lambda_{\max}|$ inside its stability region for the entire run. The step is then set by stability, not accuracy, and the integration costs about $|\lambda_{\max}|/|\lambda_{\min}|$ times more than accuracy alone would require. Examples:

- chemical kinetics with fast pre-equilibria;
- radical chain mechanisms;
- the electronic and nuclear time scales in Ehrenfest dynamics;
- diffusion equations on fine grids, where the fastest mode scales as $1/\Delta x^2$.

A practical symptom: an adaptive explicit solver takes many small steps through a stretch where the solution is visibly smooth.

## Implicit methods

**Backward Euler** evaluates $f$ at the new point:

$$
y_{n+1} = y_n + hf(t_{n+1}, y_{n+1}),\qquad R(z) = \frac1{1 - z} .
\label{bestab}
$$

$|R| < 1$ for every $h > 0$ when $\mathrm{Re}\,\lambda < 0$: the method is **A-stable**. Moreover $R(z)\to0$ as $z\to-\infty$ (**L-stability**), so very fast modes are damped in a single step instead of oscillating. The trapezoid rule is A-stable but has $R\to-1$, so stiff components flip sign from step to step without decaying.

**The price.** Each step requires solving $\mathbf y_{n+1} - h\mathbf f(t_{n+1}, \mathbf y_{n+1}) = \mathbf y_n$, by Newton's method with the matrix $\mathbf I - h\,\partial\mathbf f/\partial\mathbf y$. Production codes reuse the Jacobian and its factorization over many steps. Simple fixed-point iteration would converge only for $|h\lambda|\lesssim1$, defeating the purpose.

**Higher order.** Backward Euler is only first order. Stiff solvers use:

- **BDF** methods of orders 1–5 ([[linear-multistep-methods]]): cheap per step, stable in a wedge around the negative real axis; BDF1 and BDF2 are A-stable.
- **Implicit Runge–Kutta**, especially Radau IIA (order 5 with three stages): L-stable, more expensive per step, robust for very stiff or oscillatory-stiff problems.
- **Rosenbrock methods**, which linearize the implicit stages so that each step needs only linear solves.

## Long-time behaviour of Hamiltonian systems

**Energy drift.** A general-purpose integrator has no reason to respect the structure of Hamilton's equations. For an oscillator RK4 has $|R(i\omega h)| < 1$ ([[runge-kutta-methods]]), so it damps the motion slightly at every step. The energy drifts steadily downward, by an amount that grows linearly in time. Over the millions of steps of a molecular-dynamics run this is unacceptable, even though each step is very accurate. Symplectic integrators, whose energy error stays bounded for exponentially long times, are the subject of [[velocity-verlet-and-symplectic-integration]]; the first-order prototype, symplectic Euler, is in [[euler-methods-and-convergence]].

## Choosing a solver

| situation | method | SciPy `solve_ivp` |
|---|---|---|
| non-stiff, moderate accuracy | explicit RK pair, order 5(4) | `RK45` |
| non-stiff, loose tolerance or cheap $f$ | explicit RK pair, order 3(2) | `RK23` |
| non-stiff, very tight tolerance | high-order RK pair | `DOP853` |
| expensive, smooth $f$ | Adams predictor–corrector (variable order) | `LSODA` (non-stiff mode) |
| stiff | BDF or Radau IIA, with Jacobian | `BDF`, `Radau` |
| stiffness unknown or changing | automatic switching | `LSODA` |
| long Hamiltonian dynamics | symplectic, fixed step | velocity Verlet (not in `solve_ivp`) |

Two practical rules: always pass the Jacobian (or its sparsity pattern) to a stiff solver when it is cheap to form; and test a result by tightening the tolerance by a factor of 10 and checking that it changes by about that factor times the tolerance.

## Worked examples

!!! example "Stiffness and drift (computed for this note)"
    **A stiff consecutive reaction.** $A\to B$ ($k_1 = 10^4$), $B\to C$ ($k_2 = 1$), integrated to $t = 5$ with tolerance $10^{-6}$:

    | method | steps | evaluations of $f$ | error in $[B](5)$ |
    |---|---:|---:|---:|
    | RK45 (explicit) | 15 157 | 106 034 | $7\times10^{-11}$ |
    | Radau (implicit) | 181 | 1 281 | $2\times10^{-12}$ |
    | BDF (implicit) | 235 | 511 | $7\times10^{-8}$ |

    The explicit method spends nearly all its steps resolving a decay that ended at $t\approx10^{-3}$.

    **The stability limit.** Explicit Euler with $h = 1.9\times10^{-4}$, just under $2/k_1$, gives $[A](0.02)\approx-2\times10^{-5}$ (oscillating, but bounded). With $h = 2.1\times10^{-4}$ it gives $-8.6\times10^3$. Backward Euler, Eq. [[#bestab]], with $h = 0.1$, 500 times the explicit limit, is stable and gives $[B](5) = 0.00852$ against the exact 0.00674: stable, but first-order accurate.

    **RK4 energy drift.** Harmonic oscillator, $\omega = 1$, $h = 0.2$: the energy falls from 0.5 to 0.497794 after 5000 steps ($t = 1000$) and to 0.478371 after 50 000 steps. The drift is steady and grows linearly in time.

## Source

Standard numerical analysis of stiff ODEs (stability regions, A- and L-stability, BDF, Radau and Rosenbrock methods), written and checked here. Arfken and Weber, *Mathematical Methods for Physicists* (Elsevier, 2005), Sec. 9.2, covers the analytic methods for first-order equations, not their numerical integration. The solvers used are `scipy.integrate.solve_ivp` (RK45 = Dormand–Prince, Radau IIA order 5, variable-order BDF) and hand-written Euler and RK4. Calculations in `Claude outputs/part0_math_batchG.py`, section C.
