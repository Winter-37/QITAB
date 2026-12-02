---
id: polynomial-interpolation
title: Polynomial interpolation - Lagrange and Newton forms, divided differences, the interpolation error, the Runge phenomenon and Chebyshev nodes
summary: Through n + 1 points with distinct abscissae passes exactly one polynomial of degree at most n. The Lagrange form writes it as a weighted sum of cardinal polynomials; the Newton form builds it term by term from divided differences, so adding a point adds one term. The error at x is f⁽ⁿ⁺¹⁾(ξ)/(n+1)! times the node polynomial ω(x) = ∏(x − xⱼ). On equally spaced nodes ω, and with it the Lebesgue constant, grows exponentially toward the ends of the interval, so raising the degree can make things worse (the Runge phenomenon). Chebyshev nodes minimize max|ω| and keep the Lebesgue constant logarithmic. Finite differences, Newton–Cotes and Adams rules are all derivatives or integrals of interpolating polynomials.
status: in-progress
kind: theory
level: introductory
tags: [interpolation, lagrange-interpolation, newton-interpolation, divided-differences, interpolation-error, runge-phenomenon, chebyshev-nodes, lebesgue-constant, numerical-analysis]
prerequisites: [taylor-and-maclaurin-expansions, floating-point-and-numerical-error]
related: [finite-difference-derivatives, gaussian-quadrature, linear-multistep-methods, classical-orthogonal-polynomials]
key: interr
order: 11
date: 2026-12-02
---

## Introduction

A calculation usually yields a function only at a few points: a potential-energy curve at a dozen bond lengths, a dipole moment at a few field strengths, a trajectory at discrete time steps. To estimate values in between, or to differentiate and integrate the data, the points are replaced by a smooth curve that passes through them. The simplest such curve is a polynomial, and almost every numerical method in this chapter is built on it.

**The familiar picture.** Two points fix a straight line, and linear interpolation in a printed table of logarithms is the oldest numerical method in use. Three points fix a parabola; the error of the straight line is roughly the curvature times the product of the distances to the two points.

**The result.** For any $n + 1$ distinct points there is exactly one **interpolating polynomial** of degree at most $n$. It can be written in **Lagrange form**, a sum of polynomials each equal to 1 at one node and 0 at the others, or in **Newton form**, built from **divided differences**. Its error is an $(n+1)$-th derivative times the **node polynomial** $\omega(x) = \prod_j(x - x_j)$. Where the nodes are placed matters: on equally spaced nodes a high degree can oscillate wildly near the ends (the **Runge phenomenon**), while **Chebyshev nodes**, crowded toward the ends, avoid it.

**How this note gets there.** It proves existence and uniqueness, derives the Lagrange and Newton forms, proves the error formula, explains the Runge phenomenon through the Lebesgue constant, and checks every statement numerically.

## Notation

Nodes $x_0, \dots, x_n$, distinct, with values $f_j = f(x_j)$. $\mathcal P_n$ is the set of polynomials of degree at most $n$. The node polynomial is $\omega_{n+1}(x) = \prod_{j=0}^n(x - x_j)$; the partial products are $\omega_k(x) = \prod_{j=0}^{k-1}(x - x_j)$, with $\omega_0 = 1$.

## Existence and uniqueness

Write $p(x) = \sum_{k=0}^n a_kx^k$. The conditions $p(x_j) = f_j$ are $n + 1$ linear equations for the $a_k$, with the Vandermonde matrix $V_{jk} = x_j^k$. Its determinant is $\prod_{0\le i < j\le n}(x_j - x_i)$, nonzero for distinct nodes, so the solution exists and is unique.

Uniqueness also follows without the determinant. If $p, q\in\mathcal P_n$ both interpolate, $p - q\in\mathcal P_n$ has $n + 1$ zeros, so it is the zero polynomial.

The Vandermonde system is a poor way to compute $p$: its condition number grows exponentially with $n$ ([[floating-point-and-numerical-error]]). The two forms below avoid it.

## Lagrange form

Define the **cardinal polynomials**

$$
\ell_j(x) = \prod_{m\ne j}\frac{x - x_m}{x_j - x_m},\qquad \ell_j(x_i) = \delta_{ij}.
$$

Each has degree $n$, so

$$
p(x) = \sum_{j=0}^nf_j\,\ell_j(x)
\label{lagrange}
$$

interpolates and is the interpolating polynomial. The form makes the dependence on the data explicit: $p$ is linear in the $f_j$, with weights that depend only on the nodes. Every rule obtained by differentiating or integrating $p$ (a finite-difference stencil, a quadrature rule) is therefore a fixed linear combination of the $f_j$.

## Newton form and divided differences

**Divided differences** are defined recursively:

$$
f[x_j] = f_j,\qquad
f[x_j, \dots, x_{j+k}] = \frac{f[x_{j+1}, \dots, x_{j+k}] - f[x_j, \dots, x_{j+k-1}]}{x_{j+k} - x_j}.
$$

**Claim.** The interpolating polynomial is

$$
p(x) = \sum_{k=0}^nf[x_0, \dots, x_k]\,\omega_k(x)
= f_0 + f[x_0, x_1](x - x_0) + f[x_0, x_1, x_2](x - x_0)(x - x_1) + \cdots
\label{newton}
$$

**Proof.** By induction on $n$. Let $p_{n-1}$ interpolate at $x_0, \dots, x_{n-1}$ and $q_{n-1}$ at $x_1, \dots, x_n$. Then

$$
p_n(x) = \frac{(x - x_0)q_{n-1}(x) - (x - x_n)p_{n-1}(x)}{x_n - x_0}
$$

has degree $n$ and matches at every node (check $x_0$, $x_n$ and the shared interior nodes separately). Its leading coefficient is the difference of the leading coefficients of $q_{n-1}$ and $p_{n-1}$ divided by $x_n - x_0$, which by the induction hypothesis is $f[x_0, \dots, x_n]$. Since $p_n - p_{n-1}$ vanishes at $x_0, \dots, x_{n-1}$ and has that leading coefficient, $p_n = p_{n-1} + f[x_0, \dots, x_n]\,\omega_n$. $\square$

**Practical points.**

- **Adding a node** adds one term and leaves the earlier coefficients unchanged; the Lagrange weights would all change.
- **Evaluation** uses nested multiplication, $p = c_0 + (x - x_0)\big(c_1 + (x - x_1)(c_2 + \cdots)\big)$, at $O(n)$ cost.
- **Symmetry.** $f[x_0, \dots, x_k]$ does not depend on the order of its arguments: it is the leading coefficient of the unique interpolant.
- **Equal spacing.** For $x_j = x_0 + jh$, $f[x_0, \dots, x_k] = \Delta^kf_0/(k!\,h^k)$ with forward differences $\Delta f_j = f_{j+1} - f_j$. This is the bridge to [[finite-difference-derivatives]].

## The interpolation error

**Theorem.** If $f$ has $n + 1$ continuous derivatives on an interval $I$ containing the nodes and $x$, then for some $\xi\in I$

$$
f(x) - p(x) = \frac{f^{(n+1)}(\xi)}{(n+1)!}\,\omega_{n+1}(x).
\label{interr}
$$

**Proof.** For $x$ at a node both sides vanish. Otherwise fix $x$ and define

$$
g(t) = f(t) - p(t) - K\,\omega_{n+1}(t),\qquad K = \frac{f(x) - p(x)}{\omega_{n+1}(x)}.
$$

$g$ vanishes at the $n + 1$ nodes and at $t = x$: $n + 2$ zeros. By Rolle's theorem $g'$ has $n + 1$ zeros, and after $n + 1$ differentiations $g^{(n+1)}$ has a zero $\xi$. Since $p^{(n+1)} = 0$ and $\omega_{n+1}^{(n+1)} = (n+1)!$, $0 = f^{(n+1)}(\xi) - K(n+1)!$. $\square$

Comparing the Newton form with $n$ and $n + 1$ nodes gives the companion result $f[x_0, \dots, x_n] = f^{(n)}(\xi)/n!$: a divided difference is a derivative in disguise.

**Reading the formula.** The error has two factors. $f^{(n+1)}/(n+1)!$ belongs to the function; $\omega_{n+1}$ belongs to the nodes, and it is the only part under our control.

## The Runge phenomenon and the Lebesgue constant

**Equally spaced nodes.** On $[-1, 1]$, $|\omega_{n+1}|$ for equispaced nodes is small in the middle and much larger near the ends: its maximum over $[-1, 1]$ is 87 times its maximum over $[-0.1, 0.1]$ for $n = 10$, and $5.4\times10^4$ times for $n = 20$. For a function whose derivatives grow quickly, such as $f(x) = 1/(1 + 25x^2)$ (poles at $\pm i/5$), the error near the ends grows without bound as $n$ increases. This is the **Runge phenomenon**. It is not round-off: the exact interpolant diverges.

**Lebesgue constant.** From Eq. [[#lagrange]], interpolation is a linear map from data to polynomials. Its norm in the maximum norm is

$$
\Lambda_n = \max_{x\in[-1,1]}\sum_{j=0}^n|\ell_j(x)| ,
$$

and for any $q\in\mathcal P_n$, $\|f - p\|_\infty\le(1 + \Lambda_n)\|f - q\|_\infty$. So $\Lambda_n$ bounds how far interpolation can be from the best polynomial approximation, and it is also the factor by which errors in the data $f_j$ (noise, round-off) can be amplified. For equispaced nodes $\Lambda_n$ grows exponentially; for Chebyshev nodes it grows like $(2/\pi)\ln n$.

**Chebyshev nodes.** $x_k = \cos\big(\tfrac{(2k+1)\pi}{2(n+1)}\big)$, $k = 0, \dots, n$, are the zeros of the Chebyshev polynomial $T_{n+1}$ ([[classical-orthogonal-polynomials]]). Then $\omega_{n+1} = 2^{-n}T_{n+1}$, so $\max|\omega_{n+1}| = 2^{-n}$, the smallest possible for a monic polynomial of degree $n + 1$ on $[-1, 1]$. On another interval $[a, b]$, map linearly.

**When the nodes are not free.** Data on a fixed grid (time steps, equally spaced bond lengths) is interpolated piecewise with low degree: piecewise cubics or splines. Finite-difference stencils and the Adams methods use only a few neighbouring points for this reason.

## Where interpolation is used in this notebook

- **Finite differences** are derivatives of the interpolant at a node ([[finite-difference-derivatives]]).
- **Newton–Cotes and Gaussian quadrature** integrate the interpolant; Gaussian rules choose the nodes as zeros of orthogonal polynomials ([[gaussian-quadrature]]).
- **Adams and BDF multistep methods** integrate or differentiate the interpolant of past values ([[linear-multistep-methods]]).
- **Richardson extrapolation** is interpolation in the step size $h$, evaluated at $h = 0$ ([[richardson-extrapolation]]).

## Worked examples

!!! example "Interpolation, measured (computed for this note)"
    **Two forms, one polynomial.** For $f = e^x$ on 7 equispaced nodes in $[0, 1]$, the Lagrange and Newton forms differ by at most $1.1\times10^{-15}$ on 101 test points. The divided differences are $1, 1.088162, 0.592049, 0.214748, 0.058420, 0.012714, 0.002306$. $6!\,f[x_0, \dots, x_6] = 1.6602$, which equals $e^\xi$ for $\xi = 0.507$, inside $[0, 1]$ as the theorem requires.

    **Error formula.** For $e^x$ on $[0, 1]$, Eq. [[#interr]] bounds the maximum error between $\max|\omega|/(n+1)!$ (using $e^\xi\ge1$) and $e\max|\omega|/(n+1)!$:

    | $n$ | max error | lower bound | upper bound |
    |---:|---:|---:|---:|
    | 2 | $1.44\times10^{-2}$ | $8.0\times10^{-3}$ | $2.2\times10^{-2}$ |
    | 4 | $5.27\times10^{-5}$ | $3.0\times10^{-5}$ | $8.0\times10^{-5}$ |
    | 6 | $1.19\times10^{-7}$ | $6.8\times10^{-8}$ | $1.8\times10^{-7}$ |
    | 8 | $1.76\times10^{-10}$ | $1.0\times10^{-10}$ | $2.8\times10^{-10}$ |

    **Runge phenomenon.** $f = 1/(1 + 25x^2)$ on $[-1, 1]$, maximum error on 20 001 points, and the Lebesgue constants:

    | $n$ | equispaced error | Chebyshev error | $\Lambda_n$ equispaced | $\Lambda_n$ Chebyshev |
    |---:|---:|---:|---:|---:|
    | 5 | 0.43 | 0.56 | 3.1 | 2.10 |
    | 10 | 1.92 | 0.109 | 29.9 | 2.49 |
    | 15 | 2.11 | 0.083 | 512 | 2.73 |
    | 20 | 59.8 | 0.0153 | $1.10\times10^4$ | 2.90 |

    On equispaced nodes the error grows with the degree; on Chebyshev nodes it falls steadily.

## Limitations

- **High degree on fixed nodes** is unreliable; use piecewise interpolation or Chebyshev nodes.
- **Extrapolation** outside the nodes multiplies the error by $|\omega_{n+1}(x)|$, which grows like $|x|^{n+1}$. Richardson extrapolation works only because the model in $h$ is known to be a low-degree polynomial in a power of $h$.
- **Noisy data** is amplified by up to $\Lambda_n$; fitting (least squares) is then better than interpolation.

## Source

Standard numerical analysis (Lagrange and Newton forms, divided differences, the error theorem, Lebesgue constants, Chebyshev nodes), not from a book in the library; derived and checked here. The growth rates quoted for $\Lambda_n$ are the standard asymptotic results and were checked only against the computed values in the table. Calculations in `Claude outputs/part0_numerics_course_batch1.py`, section A.
