---
id: linear-multistep-methods
title: Linear multistep methods - Adams-Bashforth, Adams-Moulton and BDF formulas, order and error constants, zero-stability and the root condition, Dahlquist's barriers, absolute stability, and predictor-corrector pairs
summary: A k-step method Σ αⱼ y_{n+j} = h Σ βⱼ f_{n+j} reuses the last k values instead of evaluating f several times per step. Adams–Bashforth (explicit) and Adams–Moulton (implicit) formulas integrate the interpolating polynomial of past slopes; backward differentiation formulas (BDF) differentiate the interpolant of past solution values. Order follows from matching Taylor moments, which also give the error constant. Consistency is not enough for convergence: the characteristic polynomial ρ must satisfy the root condition (zero-stability), and Dahlquist's equivalence theorem says the two together are equivalent to convergence. Dahlquist's barriers limit the order of zero-stable methods (k + 2 at most) and of A-stable ones (2 at most). Explicit Adams methods have small stability intervals (−1 for AB2, −0.3 for AB4); BDF2 is A-stable. In practice an explicit predictor and an implicit corrector are combined (PECE), with the difference giving an error estimate.
status: in-progress
kind: theory
level: intermediate
tags: [linear-multistep-methods, adams-bashforth, adams-moulton, bdf, backward-differentiation-formula, zero-stability, root-condition, dahlquist-barrier, dahlquist-equivalence-theorem, absolute-stability, a-stability, predictor-corrector, error-constant, ode-integration]
prerequisites: [runge-kutta-methods, polynomial-interpolation]
related: [euler-methods-and-convergence, numerical-integration-of-odes, gaussian-quadrature]
key: lmm
order: 36
date: 2026-12-02
---

## Introduction

A Runge–Kutta method throws away its intermediate slopes at the end of every step. When evaluating the right-hand side is expensive (a force from an electronic-structure calculation, a large kinetic network), that is wasteful. Multistep methods instead keep the values from the last few steps and fit a polynomial through them, so each new step costs only one or two new evaluations.

**The familiar picture.** To predict where a ball will be a moment from now, one can either probe the trajectory several times within the next moment (Runge–Kutta) or extrapolate the curve already traced by the last few positions (multistep). The second is cheaper but relies on the past being a good guide to the immediate future.

**The result.** **Adams** methods integrate a polynomial through past slopes; **backward differentiation formulas** differentiate a polynomial through past values. Their order is found by matching Taylor series, as for any method. But a multistep method carries extra, spurious solutions of its difference equation, and these must not grow: the **root condition** (**zero-stability**). **Dahlquist's theorems** say that consistency plus zero-stability is exactly convergence, and they put hard limits on the attainable order. Explicit and implicit formulas are paired as **predictor and corrector**.

**How this note gets there.** It defines the general method, derives the Adams and BDF families from interpolation, sets up the order conditions, analyses zero-stability and absolute stability, and builds a fourth-order predictor–corrector, checking each step numerically.

## The general linear multistep method

For $y' = f(t, y)$ with step $h$ and $f_n = f(t_n, y_n)$, a **linear $k$-step method** is

$$
\sum_{j=0}^k\alpha_jy_{n+j} = h\sum_{j=0}^k\beta_jf_{n+j},\qquad\alpha_k = 1 .
\label{lmm}
$$

It is **explicit** if $\beta_k = 0$ and **implicit** otherwise. Its **characteristic polynomials** are

$$
\rho(\zeta) = \sum_j\alpha_j\zeta^j,\qquad\sigma(\zeta) = \sum_j\beta_j\zeta^j .
$$

It needs $k$ starting values $y_0, \dots, y_{k-1}$, which are supplied by a one-step method of sufficient order ([[runge-kutta-methods]]).

## Three families from interpolation

**Adams–Bashforth (explicit).** Integrate $y' = f$ over $[t_{n+k-1}, t_{n+k}]$ with $f$ replaced by its interpolating polynomial through $f_n, \dots, f_{n+k-1}$ ([[polynomial-interpolation]]). For $k = 2$, the line through $(t_n, f_n)$ and $(t_{n+1}, f_{n+1})$ integrated over the next interval gives

$$
\text{AB2:}\quad y_{n+2} = y_{n+1} + h\big(\tfrac32f_{n+1} - \tfrac12f_n\big).
$$

AB3 has weights $(23, -16, 5)/12$ and AB4 $(55, -59, 37, -9)/24$ (newest first).

**Adams–Moulton (implicit).** The same, but the interpolant also passes through the unknown $f_{n+k}$. One step: the trapezoid rule, $y_{n+1} = y_n + \tfrac h2(f_n + f_{n+1})$. Two steps (AM3): weights $(5, 8, -1)/12$; three steps (AM4): $(9, 19, -5, 1)/24$.

**Backward differentiation formulas (BDF, implicit).** Interpolate $y$ through $y_n, \dots, y_{n+k}$, differentiate at $t_{n+k}$, and set the result equal to $f_{n+k}$. For $k = 2$, $y'(t_{n+2})\approx(3y_{n+2} - 4y_{n+1} + y_n)/(2h)$ ([[finite-difference-derivatives]]), so

$$
\text{BDF2:}\quad y_{n+2} - \tfrac43y_{n+1} + \tfrac13y_n = \tfrac23hf_{n+2}.
$$

BDF1 is backward Euler. BDF methods are the basis of the classic stiff solvers (Gear's DIFSUB and its successors).

## Order and error constant

Insert the exact solution into Eq. [[#lmm]] and expand about $t_n$. The residual is $\sum_qC_qh^qy^{(q)}(t_n)$ with

$$
C_0 = \sum_j\alpha_j,\qquad C_q = \frac1{q!}\sum_jj^q\alpha_j - \frac1{(q-1)!}\sum_jj^{q-1}\beta_j\quad(q\ge1).
\label{Cq}
$$

The method has **order** $p$ if $C_0 = \cdots = C_p = 0$ and $C_{p+1}\ne0$; $C_{p+1}$ is the **error constant** (in this unnormalized form). **Consistency** ($p\ge1$) means $\rho(1) = 0$ and $\rho'(1) = \sigma(1)$.

## Zero-stability and convergence

**Parasitic solutions.** For $f = 0$, Eq. [[#lmm]] becomes a linear recurrence with solutions $y_n = \zeta^n$, $\rho(\zeta) = 0$. One root, $\zeta = 1$, carries the true solution (consistency). The other $k - 1 $ roots are **parasitic**: excited by starting errors and round-off, they must not grow.

**Root condition.** All roots of $\rho$ satisfy $|\zeta|\le1$, and those with $|\zeta| = 1$ are simple. A method satisfying it is **zero-stable**.

**Dahlquist's equivalence theorem.** A consistent linear multistep method converges (global error $\to0$ as $h\to0$ for every Lipschitz $f$ and consistent starting values) if and only if it is zero-stable. It is the multistep counterpart of the argument in [[euler-methods-and-convergence]], where zero-stability came for free.

**First Dahlquist barrier.** A zero-stable $k$-step method has order at most $k + 1$ ($k$ odd) or $k + 2$ ($k$ even), and at most $k$ if explicit. Maximizing the order with all $2k$ free coefficients produces unstable methods. Example: the explicit two-step method

$$
y_{n+2} + 4y_{n+1} - 5y_n = h(4f_{n+1} + 2f_n)
$$

has order 3, above the explicit limit of 2, and $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$: the parasitic root $-5$ multiplies any error by $-5$ per step.

Adams methods have $\rho(\zeta) = \zeta^k - \zeta^{k-1}$, with parasitic roots at 0, the most stable choice possible. BDF methods are zero-stable for $k\le6$ only.

## Absolute stability

For $y' = \lambda y$, $z = h\lambda$, the recurrence has characteristic polynomial $\pi(\zeta; z) = \rho(\zeta) - z\sigma(\zeta)$. The method is absolutely stable at $z$ if all roots of $\pi$ lie inside the unit circle.

- **Explicit Adams methods** have small regions: real intervals $(-1, 0]$ (AB2), $(-\tfrac6{11}, 0]$ (AB3), $(-0.3, 0]$ (AB4), shrinking with order, against $(-2.785, 0]$ for RK4. Even per function evaluation AB4 (0.3 per evaluation) is less stable than RK4 (2.785 over four evaluations, 0.70 per evaluation); its advantage is accuracy per evaluation on smooth problems.
- **Implicit Adams** do better: AM3 has $(-6, 0]$.
- **A-stability** (stable for all $\mathrm{Re}\,z < 0$) holds for the trapezoid rule, BDF1 and BDF2. **Second Dahlquist barrier:** an A-stable linear multistep method has order at most 2, and among second-order ones the trapezoid rule has the smallest error constant. Higher-order BDF methods are stable in a wedge around the negative real axis ($A(\alpha)$-stability), which is enough for most stiff chemistry.

## Predictor–corrector pairs

An implicit formula needs $f_{n+k}$, which depends on the unknown $y_{n+k}$. For non-stiff problems the standard approach is:

1. **P**redict $y_{n+k}^{(0)}$ with an explicit formula (AB4);
2. **E**valuate $f^{(0)} = f(t_{n+k}, y^{(0)}_{n+k})$;
3. **C**orrect with the implicit formula (AM4), using $f^{(0)}$ in place of $f_{n+k}$;
4. **E**valuate $f$ at the corrected value for the next step.

This **PECE** scheme costs two evaluations per step, keeps the order of the corrector, and gains much of its larger stability region. The difference between predictor and corrector estimates the local error (Milne's device): with error constants $C^{\rm P} = \tfrac{251}{720}$ and $C^{\rm C} = -\tfrac{19}{720}$ for AB4/AM4, the corrector's error is about $\tfrac{C^{\rm C}}{C^{\rm P} - C^{\rm C}}(y^{\rm C} - y^{\rm P}) = -\tfrac{19}{270}(y^{\rm C} - y^{\rm P})$. For stiff problems the corrector is solved by Newton iteration instead, because fixed-point iteration converges only for $|h\lambda|$ of order 1.

The predictor–corrector schemes of Gear, long used in molecular dynamics, belong to this class; they are usually written in terms of a vector of scaled time derivatives (the Nordsieck representation) rather than past values, and are taken up with the molecular-dynamics integrators in Part 7.

## Worked examples

!!! example "Orders, roots, stability and a blow-up (computed for this note)"
    **Order and roots**, from Eq. [[#Cq]] in exact arithmetic:

    | method | order | error constant | roots of $\rho$ |
    |---|---:|---:|---|
    | AB2 | 2 | $5/12$ | 1, 0 |
    | AB3 | 3 | $3/8$ | 1, 0, 0 |
    | AB4 | 4 | $251/720$ | 1, 0, 0, 0 |
    | trapezoid (AM2) | 2 | $-1/12$ | 1 |
    | AM3 | 3 | $-1/24$ | 1, 0 |
    | BDF2 | 2 | $-2/9$ | 1, $1/3$ |
    | explicit 2-step, order 3 | 3 | $1/6$ | 1, $-5$ |

    **Absolute stability.** A direct scan of the roots of $\pi(\zeta; z)$ on the negative real axis gives $(-1.0000, 0]$ for AB2, $(-0.5454, 0]$ for AB3, $(-0.3000, 0]$ for AB4 and $(-6.0000, 0]$ for AM3. For BDF2 the largest root modulus over a grid covering $-50\le\mathrm{Re}\,z\le0$, $|\mathrm{Im}\,z|\le50$, is 1.000000 (attained at $z = 0$): A-stable, as stated.

    **Convergence.** $y' = -y + t$, $y(0) = 1$, exact starting values, error at $t = 2$ with 20, 40, 80, 160 steps:

    | method | errors |
    |---|---|
    | AB2 | $2.3\times10^{-3}$, $5.7\times10^{-4}$, $1.4\times10^{-4}$, $3.5\times10^{-5}$ |
    | AB4 | $1.9\times10^{-5}$, $1.2\times10^{-6}$, $7.4\times10^{-8}$, $4.6\times10^{-9}$ |
    | ABM4 (PECE) | $2.1\times10^{-6}$, $1.1\times10^{-7}$, $6.2\times10^{-9}$, $3.7\times10^{-10}$ (orders 4.25, 4.14, 4.08) |
    | explicit 2-step, order 3 | $2.5\times10^8$, $1.6\times10^{21}$, $9.5\times10^{47}$, $5.0\times10^{102}$ |

    The predictor–corrector is 9 to 12 times more accurate than AB4 alone, close to the ratio of the AB4 and AM4 error constants, $\tfrac{251}{19}\approx13$. The unstable method diverges faster the smaller the step, the signature of a zero-instability: more steps means more multiplications by $-5$.

    **Stiffness.** $y' = -1000(y - \cos t)$, $y(0) = 0$, $h = 0.01$ ($h\lambda = -10$), to $t = 1$: BDF2 gives 0.541143, against the exact $0.541143$ ($\approx\cos1 + 10^{-3}\sin1$). AB2 with the same step gives $|y| = 8.4\times10^{113}$.

## Limitations

- **Starting and restarting.** $k - 1$ extra values are needed at the start and after any change of step size; variable-step multistep codes rescale their interpolation data, which complicates them.
- **Discontinuities** in $f$ spoil the polynomial model across several steps.
- **Long Hamiltonian runs.** Like general Runge–Kutta methods, Adams methods drift in energy; symmetric multistep methods exist but suffer from parasitic instabilities.

## Source

Standard numerical analysis of linear multistep methods (Adams and BDF families, order conditions, root condition, Dahlquist's equivalence theorem and barriers, predictor–corrector pairs), not from a book in the library; derived and checked here. Calculations in `Claude outputs/part0_numerics_course_batch1.py`, section H.
