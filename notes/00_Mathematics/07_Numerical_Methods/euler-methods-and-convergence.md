---
id: euler-methods-and-convergence
title: Euler methods and convergence - forward, backward and symplectic Euler, local truncation error, consistency, the Lipschitz error bound, and round-off accumulation
summary: Forward Euler replaces y' by a forward difference and advances y_{n+1} = y_n + h f(t_n, y_n); backward Euler evaluates f at the new point and must solve for y_{n+1}. Both have local truncation error (h/2)y'' and are first order. The convergence proof is a template for every one-step method: consistency (truncation error → 0) plus a Lipschitz bound on f gives the global error bound |e_n| ≤ (hM/2L)(e^{L(t_n − t₀)} − 1). The bound is rigorous but pessimistic for decaying problems. Round-off adds an error growing like u/h, so very small steps do not help. On a harmonic oscillator forward Euler multiplies the energy by 1 + h²ω² per step and backward Euler divides by it, while semi-implicit (symplectic) Euler, a kick followed by a drift, conserves a nearby quadratic invariant exactly and keeps the energy bounded forever.
status: in-progress
kind: theory
level: intermediate
tags: [euler-method, backward-euler, symplectic-euler, semi-implicit-euler, local-truncation-error, global-error, consistency, convergence, lipschitz-condition, gronwall-inequality, round-off-error, ode-integration]
prerequisites: [first-order-differential-equations, finite-difference-derivatives]
related: [runge-kutta-methods, numerical-integration-of-odes, velocity-verlet-and-symplectic-integration, floating-point-and-numerical-error]
key: gbound
order: 32
date: 2026-12-02
---

## Introduction

Newton's equations, rate equations of chemical kinetics and the time-dependent Schrödinger equation are all initial-value problems: the state is known now, and its rate of change is known as a function of the state. Integrating them numerically means stepping forward in time. Euler's method is the simplest way to do it, and its analysis contains every idea needed for better methods.

**The familiar picture.** A car's position an hour from now is estimated as current position plus current speed times one hour. If the speed changes during the hour, the estimate is off by about half the acceleration times the hour squared. Making the steps shorter and updating the speed at each step makes the estimate as good as desired.

**The result.** **Forward Euler** uses the slope at the start of the step; **backward Euler** uses the slope at the end, which requires solving an equation but behaves better on decaying problems. Both make a **local truncation error** proportional to $h^2$ per step, and the errors of $T/h$ steps add up to a **global error** proportional to $h$: they are **first-order** methods. A Lipschitz condition on the right-hand side turns this counting argument into a rigorous bound. Over long times the methods differ qualitatively: on an oscillator forward Euler pumps energy in, backward Euler drains it, and **symplectic Euler** keeps it bounded.

**How this note gets there.** It derives the two methods, defines local error and consistency, proves the convergence bound, adds round-off, and compares the three Euler variants on an oscillator.

## The problem and notation

Initial-value problem $y' = f(t, y)$, $y(t_0) = y_0$, on $[t_0, t_0 + T]$, with $y$ a scalar or a vector. Steps $t_n = t_0 + nh$; $y_n\approx y(t_n)$; global error $e_n = y(t_n) - y_n$.

**Lipschitz condition.** $|f(t, y) - f(t, z)|\le L|y - z|$ for all $t$ and $y, z$ in the region of interest. It guarantees a unique solution ([[first-order-differential-equations]]) and is the only property of $f$ the convergence proof needs. For a linear system $y' = Ay$, $L = \|A\|$.

## Forward and backward Euler

Replacing $y'(t_n)$ by the forward difference $(y_{n+1} - y_n)/h$ ([[finite-difference-derivatives]]):

$$
\text{forward Euler:}\qquad y_{n+1} = y_n + h\,f(t_n, y_n).
\label{fe}
$$

Using the backward difference at $t_{n+1}$ instead:

$$
\text{backward Euler:}\qquad y_{n+1} = y_n + h\,f(t_{n+1}, y_{n+1}).
\label{be}
$$

Forward Euler is **explicit**: the new value is computed directly. Backward Euler is **implicit**: Eq. [[#be]] is an equation for $y_{n+1}$, solved by Newton's method with the Jacobian $\mathbf I - h\,\partial f/\partial y$ (or exactly, for linear $f$). Both can also be read as quadrature: $y(t_{n+1}) = y(t_n) + \int_{t_n}^{t_{n+1}}f\,dt$ with the left- or right-endpoint rectangle rule.

## Local truncation error and consistency

The **local truncation error** is the amount by which the exact solution fails to satisfy the method, per unit step. For forward Euler, by Taylor's theorem,

$$
\tau_{n+1} = \frac{y(t_{n+1}) - y(t_n)}h - f(t_n, y(t_n)) = \frac h2y''(\xi_n),\qquad|\tau_{n+1}|\le\frac h2M,\quad M = \max|y''| .
\label{tau}
$$

Backward Euler has $\tau = -\tfrac h2y''$ to the same order. A method is **consistent** if $\tau\to0$ as $h\to0$, and has **order** $p$ if $\tau = O(h^p)$. The error committed in a single step from exact data is $h\tau = O(h^{p+1})$.

## Convergence

**Theorem.** For forward Euler with $f$ Lipschitz with constant $L$ and $|y''|\le M$,

$$
|e_n|\le\frac{hM}{2L}\big(e^{L(t_n - t_0)} - 1\big).
\label{gbound}
$$

**Proof.** Subtract Eq. [[#fe]] from the identity $y(t_{n+1}) = y(t_n) + hf(t_n, y(t_n)) + h\tau_{n+1}$:

$$
e_{n+1} = e_n + h\big[f(t_n, y(t_n)) - f(t_n, y_n)\big] + h\tau_{n+1},\qquad
|e_{n+1}|\le(1 + hL)|e_n| + h\tau_{\max} .
$$

With $e_0 = 0$, this recursion gives $|e_n|\le h\tau_{\max}\sum_{k=0}^{n-1}(1 + hL)^k = \tau_{\max}\big[(1 + hL)^n - 1\big]/L$. Since $1 + hL\le e^{hL}$ and $nh = t_n - t_0$, and $\tau_{\max}\le hM/2$, Eq. [[#gbound]] follows. $\square$

**What the proof shows.**

- **Order is preserved.** Local errors $O(h^2)$, summed over $O(1/h)$ steps, give a global error $O(h)$.
- **Consistency plus stability gives convergence.** The factor $(1 + hL)$ is the method's stability: errors made earlier are amplified by at most $e^{LT}$, independently of $h$. For one-step methods this zero-stability follows from the Lipschitz condition alone. For multistep methods it does not, and must be checked separately ([[linear-multistep-methods]]).
- **The bound is pessimistic for decaying problems.** It lets errors grow as $e^{LT}$ even when the equation damps them ($\partial f/\partial y < 0$). For such problems a sharper bound uses the one-sided Lipschitz constant, which can be negative.
- **Backward Euler** satisfies the same bound for $hL < 1$, with $(1 - hL)^{-1}$ in place of $1 + hL$.

## Round-off

Each step also adds a round-off error of about $u|y|$ ($u$ the unit round-off, [[floating-point-and-numerical-error]]). Over $T/h$ steps these accumulate to roughly $uT|y|/h$ (worst case), so the total error behaves like $c_1h + c_2u/h$, smallest at $h\sim\sqrt{u}$. In double precision ($u = 1.1\times10^{-16}$) that floor is rarely reached with a first-order method, because the number of steps becomes impractical first. In single precision ($u = 6\times10^{-8}$) it is reached easily.

## Euler methods on a Hamiltonian system

**The oscillator.** $q' = p$, $p' = -\omega^2q$ (unit mass), energy $E = \tfrac12(p^2 + \omega^2q^2)$. One step of each method is a linear map:

- **Forward Euler:** $q_{n+1} = q_n + hp_n$, $p_{n+1} = p_n - h\omega^2q_n$. Then $p_{n+1}^2 + \omega^2q_{n+1}^2 = (1 + h^2\omega^2)(p_n^2 + \omega^2q_n^2)$: the energy grows geometrically, $E_n = (1 + h^2\omega^2)^nE_0$.
- **Backward Euler:** the inverse growth, $E_n = (1 + h^2\omega^2)^{-n}E_0$: an artificial damping.
- **Symplectic (semi-implicit) Euler:** kick then drift,

$$
p_{n+1} = p_n - h\omega^2q_n,\qquad q_{n+1} = q_n + hp_{n+1}.
\label{symp}
$$

**Why the third is different.** The map of Eq. [[#symp]] has determinant 1: it preserves phase-space area, which is the defining property of a **symplectic** map. For the oscillator it conserves the quadratic form

$$
\tilde H = \tfrac12\big(p^2 + \omega^2q^2 - h\,\omega^2qp\big)
\label{modH}
$$

exactly, as substitution of Eq. [[#symp]] confirms. $\tilde H$ differs from $E$ by $O(h)$, so $E$ oscillates within a band of width $O(h)$ around its initial value and never drifts. For the general nonlinear case this conserved "shadow" Hamiltonian is a series in $h$; the symmetric, second-order version of the same kick–drift idea is velocity Verlet ([[velocity-verlet-and-symplectic-integration]]), the workhorse of molecular dynamics.

## Worked examples

!!! example "Convergence, energy and round-off (computed for this note)"
    **First-order convergence and the bound.** $y' = -y + t$, $y(0) = 1$, exact $y = t - 1 + 2e^{-t}$, error at $t = 2$. Here $L = 1$ and $M = \max|y''| = 2$.

    | $h$ | forward Euler | backward Euler | bound, Eq. [[#gbound]] |
    |---|---:|---:|---:|
    | 0.2 | $-5.59\times10^{-2}$ | $+5.23\times10^{-2}$ | 1.28 |
    | 0.1 | $-2.75\times10^{-2}$ | $+2.66\times10^{-2}$ | 0.639 |
    | 0.05 | $-1.37\times10^{-2}$ | $+1.34\times10^{-2}$ | 0.319 |
    | 0.025 | $-6.80\times10^{-3}$ | $+6.74\times10^{-3}$ | 0.160 |
    | 0.0125 | $-3.39\times10^{-3}$ | $+3.38\times10^{-3}$ | 0.0799 |

    Halving $h$ halves the error. The two methods err by nearly equal amounts in opposite directions, as their opposite truncation errors predict. Averaging the two update formulas gives the trapezoid rule, $y_{n+1} = y_n + \tfrac h2(f_n + f_{n+1})$, in which the $O(h)$ terms cancel and which is second order. The bound holds with a factor of 23 to spare, because the equation is contracting.

    **Oscillator energy.** $\omega = 1$, $h = 0.1$, $q_0 = 1$, $p_0 = 0$, $E_0 = 0.5$:

    | steps | forward Euler | backward Euler | symplectic Euler, range of $E$ |
    |---:|---:|---:|---|
    | 10 | 0.552311 | 0.452643 | [0.476270, 0.495050] |
    | 100 | 1.352407 | 0.184856 | [0.476190, 0.526310] |
    | 1000 | 10479.58 | $2.4\times10^{-5}$ | [0.476190, 0.526316] |

    The forward and backward values equal $0.5(1.01)^{\pm n}$ to all digits shown. For symplectic Euler, $\tilde H$ of Eq. [[#modH]] stays at 0.500000000000 over $10^4$ steps, and $\tilde H = \tfrac12$ confines $E$ exactly to $[\tfrac{0.5}{1 + h/2}, \tfrac{0.5}{1 - h/2}] = [0.476190, 0.526316]$, the band observed.

    **Round-off.** Forward Euler for $y' = -y$, $y(0) = 1$, error at $t = 1$:

    | $h$ | $10^{-1}$ | $10^{-2}$ | $10^{-3}$ | $10^{-4}$ | $10^{-5}$ | $10^{-6}$ |
    |---|---|---|---|---|---|---|
    | single precision | $1.9\times10^{-2}$ | $1.9\times10^{-3}$ | $1.8\times10^{-4}$ | $7.9\times10^{-5}$ | $5.0\times10^{-4}$ | $5.2\times10^{-3}$ |
    | double precision | $1.9\times10^{-2}$ | $1.9\times10^{-3}$ | $1.8\times10^{-4}$ | $1.8\times10^{-5}$ | $1.8\times10^{-6}$ | $1.8\times10^{-7}$ |

    In single precision the error is smallest near $h = 10^{-4}$, close to $\sqrt{u}$, and grows like $1/h$ below it.

## Limitations

- **First order** means an error of $10^{-6}$ needs about $10^6$ steps; higher-order methods ([[runge-kutta-methods]]) reach it in tens.
- **Forward Euler is unstable** on stiff problems unless $h$ is tiny; backward Euler is stable but strongly damping ([[numerical-integration-of-odes]]).
- **Symplectic Euler** is only first order and not time-reversible; velocity Verlet is preferred for dynamics.

## Source

Standard numerical analysis of one-step methods (consistency, the Lipschitz error bound, symplectic Euler), not from a book in the library; derived and checked here. Calculations in `Claude outputs/part0_numerics_course_batch1.py`, section F.
