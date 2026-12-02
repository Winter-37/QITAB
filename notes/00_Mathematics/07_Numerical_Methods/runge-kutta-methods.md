---
id: runge-kutta-methods
title: Runge-Kutta methods - Butcher tableaux, order conditions to fourth order, the second-order family, Kutta's third-order method, RK4 and the 3/8 rule, stability functions and intervals, embedded pairs and step-size control
summary: An explicit s-stage Runge–Kutta method evaluates f at s points inside the step and combines the slopes with weights chosen so that the result matches the Taylor series of the exact solution. The coefficients form a Butcher tableau (A, b, c). Matching the series gives one algebraic condition per rooted tree: 1, 2, 4 and 8 conditions for orders 1–4, satisfied with s = p stages up to order 4. The two-stage second-order methods form a one-parameter family (midpoint, Heun, Ralston); Kutta's three-stage method is third order; the classical RK4 and Kutta's 3/8 rule are fourth order. On y' = λy every method multiplies y by a polynomial R(hλ), which for p = s ≤ 4 is the truncated exponential; its stability interval on the negative real axis grows from 2 (orders 1, 2) to 2.51 and 2.785, and only orders 3 and 4 include part of the imaginary axis. An embedded pair computes two solutions of adjacent orders from the same stages; their difference estimates the error and drives the step size. Worked examples check all of this, including an adaptive Bogacki–Shampine 3(2) integrator on an eccentric Kepler orbit.
status: in-progress
kind: theory
level: intermediate
tags: [runge-kutta, butcher-tableau, order-conditions, rooted-trees, rk2, heun-method, midpoint-method, ralston-method, rk3, rk4, three-eighths-rule, stability-function, stability-region, embedded-runge-kutta, adaptive-step-size, bogacki-shampine, dormand-prince, ode-integration]
prerequisites: [euler-methods-and-convergence]
related: [numerical-integration-of-odes, linear-multistep-methods, velocity-verlet-and-symplectic-integration, multivariable-taylor-expansion, richardson-extrapolation]
key: rk4tab
order: 34
date: 2026-12-02
---

## Introduction

Euler's method is first order: to gain one more correct digit it needs ten times as many steps. Runge–Kutta methods are the standard way to do better without computing derivatives of the right-hand side. They are what general-purpose ODE solvers (`scipy.integrate.solve_ivp`, MATLAB's `ode45`) use by default.

**The familiar picture.** Euler's method uses the slope at the start of a step. A better guess first takes a trial half-step, measures the slope there, and uses that midpoint slope for the whole step. Sampling the slope at a few well-chosen points within the step, and averaging them with the right weights, reproduces more and more terms of the Taylor series.

**The result.** An $s$-stage method is specified by a **Butcher tableau** of coefficients. Its **order** is fixed by algebraic **order conditions**, one for each rooted tree: 8 conditions up to fourth order, met by the classical **RK4** with four stages. For $y' = \lambda y$ each step multiplies the solution by a **stability function** $R(h\lambda)$, which decides how large a step can be taken on decaying or oscillating problems. **Embedded pairs** give an error estimate at no extra cost, so the step size can be adapted to a tolerance.

**How this note gets there.** It defines the general method, derives the order conditions to third order and states the fourth-order ones, presents the standard methods, derives the stability functions, and builds an adaptive integrator.

## The general explicit method

For $y' = f(t, y)$ with step $h$:

$$
k_i = f\Big(t_n + c_ih,\; y_n + h\sum_{j<i}a_{ij}k_j\Big),\quad i = 1, \dots, s;\qquad
y_{n+1} = y_n + h\sum_{i=1}^sb_ik_i .
\label{rk}
$$

The coefficients are written as a **Butcher tableau**, $c$ in the first column, $A = (a_{ij})$ strictly lower triangular (explicit methods), $b^{\rm T}$ in the last row:

$$
\begin{array}{c|c}
\mathbf c & A\\\hline & \mathbf b^{\rm T}
\end{array}
$$

Throughout, $c_i = \sum_ja_{ij}$ (the **row-sum condition**): stage $i$ is evaluated at the time its argument approximates. It makes the method treat non-autonomous problems as autonomous ones in $(t, y)$. Implicit methods have a full $A$ and need a nonlinear solve per step; they are discussed with stiffness in [[numerical-integration-of-odes]].

## Order conditions

**Exact solution.** For an autonomous scalar problem $y' = f(y)$, differentiating repeatedly,

$$
y' = f,\qquad y'' = f_yf,\qquad y''' = f_{yy}f^2 + f_y^2f,
$$

so $y(t + h) = y + hf + \tfrac{h^2}2f_yf + \tfrac{h^3}6(f_{yy}f^2 + f_y^2f) + O(h^4)$, everything evaluated at $y_n$.

**Method.** Expand each stage about $y_n$: $k_i = f + hc_if_yf + h^2\big(\tfrac12c_i^2f_{yy}f^2 + \sum_ja_{ij}c_j\,f_y^2f\big) + O(h^3)$. Then

$$
y_{n+1} = y + h\Big(\sum b_i\Big)f + h^2\Big(\sum b_ic_i\Big)f_yf + h^3\Big[\tfrac12\Big(\sum b_ic_i^2\Big)f_{yy}f^2 + \Big(\sum_{ij}b_ia_{ij}c_j\Big)f_y^2f\Big] + O(h^4).
$$

**Matching** each independent combination of derivatives (an **elementary differential**) gives:

| order | condition(s) | tree count |
|---:|---|---:|
| 1 | $\sum b_i = 1$ | 1 |
| 2 | $\sum b_ic_i = \tfrac12$ | 1 |
| 3 | $\sum b_ic_i^2 = \tfrac13$, $\quad\sum b_ia_{ij}c_j = \tfrac16$ | 2 |
| 4 | $\sum b_ic_i^3 = \tfrac14$, $\;\sum b_ic_ia_{ij}c_j = \tfrac18$, $\;\sum b_ia_{ij}c_j^2 = \tfrac1{12}$, $\;\sum b_ia_{ij}a_{jk}c_k = \tfrac1{24}$ | 4 |

Butcher's theory labels each elementary differential by a **rooted tree**; the right-hand side of each condition is $1/\gamma(\text{tree})$, a product of tree sizes. The number of conditions for order $p$ is 1, 2, 4, 8, 17, 37 for $p = 1, \dots, 6$. Up to order 4, $s = p$ stages suffice; order 5 needs 6 stages, order 6 needs 7 (the **Butcher barriers**). For vector systems all the conditions above are independent; for scalar problems some trees coincide from order 5 on, so a method can look more accurate on a scalar test than it is on systems.

## The standard methods

**Second order, two stages.** With $c_2 = a_{21} = \alpha$, the conditions $b_1 + b_2 = 1$, $b_2\alpha = \tfrac12$ leave one free parameter:

$$
b_2 = \frac1{2\alpha},\qquad b_1 = 1 - \frac1{2\alpha}.
$$

- **Midpoint** ($\alpha = \tfrac12$): $y_{n+1} = y_n + hf\big(t_n + \tfrac h2, y_n + \tfrac h2k_1\big)$.
- **Heun** ($\alpha = 1$): the average of the slopes at the start and at an Euler-predicted end point; the explicit cousin of the trapezoid rule.
- **Ralston** ($\alpha = \tfrac23$): $b = (\tfrac14, \tfrac34)$, the choice that minimizes a bound on the third-order error terms.

**Third order (Kutta).** $c = (0, \tfrac12, 1)$, $a_{21} = \tfrac12$, $a_{31} = -1$, $a_{32} = 2$, $b = (\tfrac16, \tfrac23, \tfrac16)$. For $f$ independent of $y$ it reduces to Simpson's rule.

**Fourth order.** The classical method (RK4, first display) and Kutta's 3/8 rule (second display):

$$
\begin{array}{c|cccc}
0 &&&&\\
\tfrac12 & \tfrac12 &&&\\
\tfrac12 & 0 & \tfrac12 &&\\
1 & 0 & 0 & 1 &\\\hline
& \tfrac16 & \tfrac13 & \tfrac13 & \tfrac16
\end{array}
\label{rk4tab}
$$

$$
\begin{array}{c|cccc}
0 &&&&\\
\tfrac13 & \tfrac13 &&&\\
\tfrac23 & -\tfrac13 & 1 &&\\
1 & 1 & -1 & 1 &\\\hline
& \tfrac18 & \tfrac38 & \tfrac38 & \tfrac18
\end{array}
$$

RK4 needs only the previous stage in each line, which saves storage; the 3/8 rule has a slightly smaller error constant. Both reduce to quadrature rules (Simpson, Simpson's 3/8) when $f$ does not depend on $y$.

## Stability functions

**Derivation.** For $y' = \lambda y$, put $z = h\lambda$. Stacking the stages as a vector, $\mathbf k = \lambda(y_n\mathbf 1 + hA\mathbf k)$, so $h\mathbf k = z(\mathbf I - zA)^{-1}\mathbf 1\,y_n$ and

$$
y_{n+1} = R(z)\,y_n,\qquad R(z) = 1 + z\,\mathbf b^{\rm T}(\mathbf I - zA)^{-1}\mathbf 1 = 1 + \sum_{k\ge1}z^k\,\mathbf b^{\rm T}A^{k-1}\mathbf 1 .
\label{Rz}
$$

For an explicit method $A$ is nilpotent, so $R$ is a polynomial of degree $\le s$. The order conditions for the "tall" trees, $\mathbf b^{\rm T}A^{k-1}\mathbf 1 = 1/k!$, force

$$
R(z) = \sum_{k=0}^s\frac{z^k}{k!}\qquad(p = s\le4),
$$

the Taylor polynomial of $e^z$. All $p = s$ methods of the same order therefore have the same stability.

**Stability region.** The numerical solution of a decaying mode decays only if $|R(z)|\le1$. Every explicit method has a bounded region; the interval it covers on the negative real axis bounds the step on fast decays, and the part on the imaginary axis bounds the step on undamped oscillations:

| order $p = s$ | real interval | imaginary axis |
|---:|---|---|
| 1 (Euler) | $(-2, 0]$ | none ($|R(iy)| > 1$) |
| 2 | $(-2, 0]$ | none ($|R(iy)|^2 = 1 + y^4/4$) |
| 3 | $(-2.5127, 0]$ | $|y|\le\sqrt3$ |
| 4 | $(-2.7853, 0]$ | $|y|\le2\sqrt2$ |

The imaginary-axis entries follow from $|R(iy)|^2 = 1 - y^4/12 + y^6/36$ (order 3) and $1 - y^6/72 + y^8/576$ (order 4). Low-order explicit RK methods slowly pump energy into undamped oscillations at any step; RK3 and RK4 damp them slightly. Neither behaviour conserves energy over long times, which is the job of symplectic methods ([[velocity-verlet-and-symplectic-integration]]).

## Embedded pairs and step-size control

**Two solutions from one set of stages.** An embedded pair adds a second weight vector $\hat{\mathbf b}$ of order $\hat p = p - 1$ (or $p + 1$) using the same $k_i$. The difference

$$
\mathbf{err} = h\sum_i(b_i - \hat b_i)\mathbf k_i
$$

estimates the local error of the lower-order solution. Standard pairs: Bogacki–Shampine 3(2) (`RK23` in SciPy), Dormand–Prince 5(4) (`RK45`), with the higher-order result propagated ("local extrapolation").

**Bogacki–Shampine 3(2).**

$$
\begin{array}{c|cccc}
0 &&&&\\
\tfrac12 & \tfrac12 &&&\\
\tfrac34 & 0 & \tfrac34 &&\\
1 & \tfrac29 & \tfrac13 & \tfrac49 &\\\hline
\mathbf b & \tfrac29 & \tfrac13 & \tfrac49 & 0\\
\hat{\mathbf b} & \tfrac7{24} & \tfrac14 & \tfrac13 & \tfrac18
\end{array}
$$

Its last row of $A$ equals $\mathbf b$, so the fourth stage is $f$ at the accepted new point and serves as $k_1$ of the next step (**first same as last**, FSAL): three new evaluations per step.

**Control.** With absolute and relative tolerances, scale each component by $\mathrm{sc}_i = \mathrm{atol} + \mathrm{rtol}\max(|y_{n,i}|, |y_{n+1,i}|)$ and form the RMS norm $\epsilon = \big(\tfrac1N\sum_i(\mathrm{err}_i/\mathrm{sc}_i)^2\big)^{1/2}$. Accept the step if $\epsilon\le1$. In either case the next step is

$$
h_{\rm new} = h\cdot\min\!\Big(f_{\max}, \max\!\big(f_{\min}, 0.9\,\epsilon^{-1/(q+1)}\big)\Big),\qquad q = \min(p, \hat p),
\label{control}
$$

because the local error scales as $h^{q+1}$; 0.9 is a safety factor and $f_{\min}$, $f_{\max}$ (0.2 and 5 here) limit sudden changes. The user sets a tolerance, not a step; the integrator concentrates steps where the solution changes quickly.

## Worked examples

!!! example "Order conditions, orders, stability and adaptivity (computed for this note)"
    **Order conditions** checked in exact rational arithmetic: midpoint, Heun and Ralston satisfy the first two (Ralston fails $\sum b_ia_{ij}c_j = \tfrac16$, midpoint and Heun already fail $\sum b_ic_i^2 = \tfrac13$); Kutta's method satisfies the first four and fails $\sum b_ic_ia_{ij}c_j = \tfrac18$; RK4 and the 3/8 rule satisfy all eight. All tableaux satisfy the row-sum condition.

    **Observed orders.** $y' = y\cos t$, $y(0) = 1$, exact $e^{\sin t}$; error at $t = 2$ with 20, 40, 80, 160 steps:

    | method | errors | observed orders |
    |---|---|---|
    | Euler | $7.5\times10^{-2}$, $3.8\times10^{-2}$, $1.9\times10^{-2}$, $9.4\times10^{-3}$ | 1.00, 1.00, 1.00 |
    | Heun | $4.8\times10^{-3}$, $1.2\times10^{-3}$, $2.9\times10^{-4}$, $7.2\times10^{-5}$ | 2.03, 2.01, 2.01 |
    | Ralston | $1.2\times10^{-3}$, $2.7\times10^{-4}$, $6.6\times10^{-5}$, $1.6\times10^{-5}$ | 2.09, 2.05, 2.03 |
    | Kutta 3 | $5.8\times10^{-5}$, $7.5\times10^{-6}$, $9.5\times10^{-7}$, $1.2\times10^{-7}$ | 2.96, 2.98, 2.99 |
    | RK4 | $1.1\times10^{-6}$, $6.5\times10^{-8}$, $4.0\times10^{-9}$, $2.5\times10^{-10}$ | 4.02, 4.01, 4.01 |
    | 3/8 rule | $4.2\times10^{-7}$, $3.0\times10^{-8}$, $2.0\times10^{-9}$, $1.3\times10^{-10}$ | 3.79, 3.90, 3.95 |

    Ralston's error is four times smaller than Heun's for the same work. The 3/8 rule is more accurate than RK4 here and approaches order 4 from below.

    **Stability.** Scanning $|R(x)|\le1$ on the negative real axis gives the intervals $(-2, 0]$, $(-2, 0]$, $(-2.5127, 0]$, $(-2.7853, 0]$ for orders 1–4. For RK4, $|R(2i)| = 0.745$, $|R(2.8i)| = 0.931$ and $|R(2.83i)| = 1.004$: the imaginary-axis limit is $2\sqrt2 = 2.828$.

    **Adaptivity on a Kepler orbit.** One period of an orbit with eccentricity 0.9 ($GM = 1$, semi-major axis 1, start at perihelion). The speed varies by a factor of 19 between perihelion and aphelion. Error = distance from the starting point after one period.

    | integrator | steps | evaluations of $f$ | error |
    |---|---:|---:|---:|
    | Bogacki–Shampine 3(2), tol $10^{-6}$ (written here) | 334 (+1 rejected) | 1006 | $4.4\times10^{-4}$ |
    | SciPy `RK23`, tol $10^{-6}$ | 334 | 1004 | $4.4\times10^{-4}$ |
    | Bogacki–Shampine 3(2), tol $10^{-8}$ | 1551 (+2 rejected) | 4660 | $4.7\times10^{-6}$ |
    | RK4, fixed step | 500 | 2000 | 0.30 |
    | RK4, fixed step | 2000 | 8000 | $8.7\times10^{-4}$ |
    | RK4, fixed step | 8000 | 32000 | $2.7\times10^{-6}$ |

    The adaptive steps range from $2.4\times10^{-4}$ (perihelion) to $9.8\times10^{-2}$ (aphelion) at tolerance $10^{-6}$. A third-order adaptive method beats a fourth-order fixed-step one by a factor of about 9 in work at equal error, because a fixed step must be small enough for the perihelion passage everywhere. The hand-written controller, Eq. [[#control]], reproduces SciPy's step count.

## Limitations

- **Stiff problems** confine every explicit RK method to steps inside its stability region; implicit methods are needed ([[numerical-integration-of-odes]]).
- **Long Hamiltonian runs** show systematic energy drift with any non-symplectic RK method.
- **Expensive $f$.** Each step costs $s$ evaluations; multistep methods reuse past values and need one or two ([[linear-multistep-methods]]).

## Source

Standard numerical analysis of Runge–Kutta methods (order conditions and rooted trees, stability functions, embedded pairs, step-size control), not from a book in the library; derived and checked here. The Bogacki–Shampine coefficients are those implemented in SciPy's `RK23`, which the hand-written integrator reproduces step for step. Calculations in `Claude outputs/part0_numerics_course_batch1.py`, section G.
