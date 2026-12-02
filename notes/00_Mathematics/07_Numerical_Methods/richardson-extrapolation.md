---
id: richardson-extrapolation
title: Richardson extrapolation - the extrapolation table, observed order of convergence, Romberg integration, the five-point stencil and Simpson's rule as one Richardson step, failure modes, basis-set extrapolation and zero-noise extrapolation
summary: If a computed quantity depends on a step h as A(h) = A + c h^p + O(h^{p'}) with known p, then (r^p A(h/r) − A(h))/(r^p − 1) cancels the leading error, and the difference of the two values estimates the error of the better one. Repeating the step with the next exponent builds a triangular table. For the central difference (only even powers of h) one step gives the five-point stencil; for the trapezoid rule it gives Simpson's rule, and the full table is Romberg integration. The observed order from three step sizes tests the assumed exponent. Extrapolation fails when the exponent is wrong, when the steps are outside the asymptotic regime, or when noise dominates, which it amplifies. The same algebra extrapolates correlation energies in the cardinal number X of correlation-consistent basis sets (as X⁻³) and expectation values in the noise strength (zero-noise extrapolation).
status: in-progress
kind: theory
level: intermediate
tags: [richardson-extrapolation, extrapolation, romberg-integration, simpson-rule, trapezoid-rule, observed-order, asymptotic-error-expansion, basis-set-extrapolation, complete-basis-set-limit, zero-noise-extrapolation]
prerequisites: [finite-difference-derivatives, gaussian-quadrature]
related: [polynomial-interpolation, asymptotic-expansions, floating-point-and-numerical-error, hjo-calibration-energies-atomization-reactions-barriers, electron-correlation, error-mitigation-for-vqe, mp2]
key: rich
order: 25
date: 2026-12-02
---

## Introduction

Many numerical results are computed with a step, a grid spacing or a basis-set size, and approach the exact answer only in a limit that cannot be reached. Rather than shrinking the step until the result stops changing, one can compute at two or three steps and use the known way the error depends on the step to estimate the limit.

**The familiar picture.** If a central-difference derivative with step $h$ is off by about $ch^2$, halving the step cuts the error by a factor of 4. Knowing that factor, two results are enough to solve for both the error and the exact value.

**The result.** **Richardson extrapolation** combines results at steps $h$ and $h/r$ with weights that cancel the leading term of the error. The combination doubles as an **error estimate** for the finer result. Repeating it removes further terms, building an **extrapolation table**. One step turns the central difference into the five-point stencil and the trapezoid rule into Simpson's rule; the full table for the trapezoid rule is **Romberg integration**. Comparing three steps gives the **observed order**, the check that the assumed error model holds. The same idea extrapolates correlation energies to the **complete-basis-set limit** and quantum-hardware measurements to **zero noise**.

**How this note gets there.** It derives one extrapolation step and the table, shows the error estimate and the observed order, works out the two classical special cases, catalogues how extrapolation fails, and then applies it to basis-set convergence with PySCF.

## The error model

Assume that the computed quantity has an asymptotic expansion in the step,

$$
A(h) = A + c_1h^{p_1} + c_2h^{p_2} + \cdots,\qquad 0 < p_1 < p_2 < \cdots,
\label{model}
$$

with known exponents $p_k$ and unknown coefficients $c_k$ independent of $h$ ([[asymptotic-expansions]]). The series need not converge; it must only describe $A(h)$ better and better as $h\to0$.

Typical exponents:

- central difference: $p_k = 2, 4, 6, \dots$ (Eq. [[finite-difference-derivatives#central]]);
- forward difference: $p_k = 1, 2, 3, \dots$;
- trapezoid rule for a smooth integrand: $2, 4, 6, \dots$ (Euler–Maclaurin);
- a one-step ODE method of order $p$: $p, p+1, \dots$ (global error at fixed time).

## One step and the error estimate

Evaluate at $h$ and $h/r$ ($r > 1$, usually 2). Eliminating $c_1$ between the two expansions:

$$
R(h) = \frac{r^{p_1}A(h/r) - A(h)}{r^{p_1} - 1} = A + O(h^{p_2}).
\label{rich}
$$

The same two numbers estimate the error of the finer one:

$$
A - A(h/r)\approx\frac{A(h/r) - A(h)}{r^{p_1} - 1} .
\label{errest}
$$

Eq. [[#errest]] is valuable on its own, even when the extrapolated value is not used: it is how adaptive integrators and quadratures estimate their errors.

**Interpretation.** $R$ is the value at $h^{p_1} = 0$ of the straight line through $(h^{p_1}, A(h))$ and $((h/r)^{p_1}, A(h/r))$: extrapolation is [[polynomial-interpolation]] in the variable $h^{p_1}$, evaluated outside the data at zero.

## The extrapolation table

With steps $h_i = h_0/r^i$, set $T_{i,0} = A(h_i)$ and

$$
T_{i,j} = T_{i,j-1} + \frac{T_{i,j-1} - T_{i-1,j-1}}{r^{p_j} - 1},\qquad j = 1, \dots, i.
\label{table}
$$

Column $j$ has error $O(h_i^{p_{j+1}})$. For $p_j = 2j$ (even powers) and $r = 2$, the denominators are $3, 15, 63, \dots$. Two numbers in a row of the table that agree also give a practical stopping test.

**Observed order.** If the exponent is not known, or must be checked, three results at $h, h/r, h/r^2$ give

$$
p_{\rm obs} = \log_r\frac{A(h) - A(h/r)}{A(h/r) - A(h/r^2)} .
\label{pobs}
$$

$p_{\rm obs}\to p_1$ in the asymptotic regime. It is the standard verification that a code converges at its design order, and the first thing to check before extrapolating.

## Two classical cases

**The five-point stencil is one Richardson step.** With $D(h) = (f_1 - f_{-1})/2h$ and $p_1 = 2$, $r = 2$ (using $D(2h)$ and $D(h)$):

$$
\frac{4D(h) - D(2h)}3 = \frac{8(f_1 - f_{-1}) - (f_2 - f_{-2})}{12h},
$$

which is the five-point stencil, Eq. [[finite-difference-derivatives#five]].

**Simpson's rule is one Richardson step.** For the trapezoid rule $T_N$ with $N$ panels (error $\propto h^2$), $(4T_{2N} - T_N)/3$ is the composite Simpson rule on $2N$ panels ([[gaussian-quadrature]]): the weights $\tfrac13(4\cdot\tfrac12 - 1) = \tfrac13$ at the ends, $\tfrac43$ at the new midpoints and $\tfrac13(4 - 2) = \tfrac23$ at the old interior points, times the fine panel width. Continuing the table with $p_j = 2j$ is **Romberg integration**: from trapezoid sums at $N = 1, 2, 4, \dots$, which share function values, it reaches high order cheaply for smooth integrands.

## How extrapolation fails

- **Wrong exponent.** If the true leading exponent is not the assumed one, Eq. [[#rich]] cancels the wrong term and the improvement is small. Singular integrands (a $\sqrt x$ endpoint), cusps and non-smooth functions change the exponents. The observed order, Eq. [[#pobs]], detects this.
- **Outside the asymptotic regime.** At large $h$ the higher terms are not small, and extrapolation can make the result worse. Columns of the table should improve down the table; if they do not, the steps are too large.
- **Noise.** Extrapolation weights have opposite signs and sum to one, so independent errors in the inputs add. For one step with $r^{p} = 4$, an error $\sigma$ in $A(h/2)$ and $\sigma'$ in $A(h)$ become $\sqrt{16\sigma^2 + \sigma'^2}/3$. For finite differences, where $\sigma' = \sigma/2$, the noise grows by $\sqrt{16.25}/3 = 1.34$. Deeper columns amplify more. Extrapolate only where truncation error dominates noise.
- **Odd terms where even ones were assumed.** A one-sided difference has all powers of $h$; treating it as even-only wastes the second column.

## Basis-set extrapolation

Correlation-consistent basis sets cc-pV$X$Z ($X = 2, 3, 4, \dots$ for D, T, Q) are built so that the correlation energy converges smoothly in the cardinal number. The partial-wave expansion of the electron-pair cusp ([[electron-correlation]]) suggests $E^{\rm corr}_X\approx E^{\rm corr}_\infty + AX^{-3}$, an error model like Eq. [[#model]] with $X^{-1}$ in place of $h$ and $p = 3$. Two cardinal numbers $X < Y$ then give

$$
E^{\rm corr}_\infty\approx\frac{Y^3E^{\rm corr}_Y - X^3E^{\rm corr}_X}{Y^3 - X^3},
\label{cbs}
$$

which is Eq. [[#rich]] with $r = Y/X$ and $p = 3$; the form used for calibration is in [[hjo-calibration-energies-atomization-reactions-barriers]]. The Hartree–Fock energy converges much faster (roughly exponentially) and is taken from the largest basis rather than extrapolated with $X^{-3}$. Because $X$ takes only small integers, the model is never deep in its asymptotic regime: the observed exponent from three basis sets is a useful check, and the difference between successive two-point estimates is a realistic error bar.

## Zero-noise extrapolation

On a noisy quantum computer an expectation value $\langle O\rangle(\lambda)$ depends on a noise strength $\lambda$ that can be amplified (gate folding, pulse stretching) but not removed. Measuring at $\lambda, 2\lambda, 3\lambda$ and fitting a polynomial in $\lambda$ is Richardson extrapolation to $\lambda = 0$, with the exponents $1, 2, \dots$ of a smooth dependence. The noise-amplification warning above applies with full force, because each measured value carries shot noise. The VQE application is in [[error-mitigation-for-vqe]].

## Worked examples

!!! example "Tables, orders and failures (computed for this note)"
    **Central difference of $e^x$ at $x = 1$.** Errors of the table, Eq. [[#table]] with $p_j = 2j$, $r = 2$:

    | $h$ | $T_{i,0}$ | $T_{i,1}$ | $T_{i,2}$ | $T_{i,3}$ | $T_{i,4}$ |
    |---|---|---|---|---|---|
    | 0.4 | $7.3\times10^{-2}$ | | | | |
    | 0.2 | $1.8\times10^{-2}$ | $-1.5\times10^{-4}$ | | | |
    | 0.1 | $4.5\times10^{-3}$ | $-9.1\times10^{-6}$ | $3.5\times10^{-8}$ | | |
    | 0.05 | $1.1\times10^{-3}$ | $-5.7\times10^{-7}$ | $5.4\times10^{-10}$ | $-1.2\times10^{-12}$ | |
    | 0.025 | $2.8\times10^{-4}$ | $-3.5\times10^{-8}$ | $8.4\times10^{-12}$ | $-4.9\times10^{-15}$ | $-4.4\times10^{-16}$ |

    Five function-value pairs with a coarsest step of 0.4 reach machine precision. $(4D(0.1) - D(0.2))/3 = 2.718272756726491$ and the five-point stencil at $h = 0.1$ gives $2.718272756726490$: the same formula. Observed orders, Eq. [[#pobs]]: 2.011, 2.003, 2.001.

    **Romberg integration** of $\int_0^1e^{-x^2}dx = 0.746824132812427$, errors:

    | $N$ | trapezoid | col 1 (Simpson) | col 2 | col 3 | col 4 | col 5 |
    |---:|---|---|---|---|---|---|
    | 1 | $-6.3\times10^{-2}$ | | | | | |
    | 2 | $-1.5\times10^{-2}$ | $3.6\times10^{-4}$ | | | | |
    | 4 | $-3.8\times10^{-3}$ | $3.1\times10^{-5}$ | $9.6\times10^{-6}$ | | | |
    | 8 | $-9.6\times10^{-4}$ | $2.0\times10^{-6}$ | $3.7\times10^{-8}$ | $-1.1\times10^{-7}$ | | |
    | 16 | $-2.4\times10^{-4}$ | $1.2\times10^{-7}$ | $4.2\times10^{-10}$ | $-1.7\times10^{-10}$ | $2.8\times10^{-10}$ | |
    | 32 | $-6.0\times10^{-5}$ | $7.8\times10^{-9}$ | $6.0\times10^{-12}$ | $-5.5\times10^{-13}$ | $9.3\times10^{-14}$ | $-1.8\times10^{-13}$ |

    Simpson's rule with $N = 8$ and $(4T_8 - T_4)/3$ both give $0.746826120527467$. In the $N = 8$ row the third column is worse than the second: the coarsest values ($N = 1, 2$) are outside the asymptotic regime, and the error propagates along the diagonal. Down each column the errors fall steadily.

    **Wrong exponent.** Trapezoid rule for $\int_0^1\sqrt x\,dx = 2/3$, $N = 4, 8, \dots, 256$: errors $-2.3\times10^{-2}$ to $-5.0\times10^{-5}$; observed orders 1.45, 1.46, 1.47, 1.48, approaching 1.5, not 2. Extrapolating with $p = 2$ improves each value only by a factor of about 2.5 (to $-2.0\times10^{-5}$ at the end); with $p = 1.5$ by factors of 20–120 (to $-4.1\times10^{-7}$).

    **Noise.** Central difference of $e^x$ at $x = 1$ with independent relative noise $\sigma$ on every function value; RMS relative error over 2000 trials:

    | $\sigma$ | $h$ | $D(h/2)$ | one Richardson step |
    |---|---|---:|---:|
    | $10^{-12}$ | $10^{-2}$ | $4.2\times10^{-6}$ | $1.9\times10^{-10}$ |
    | $10^{-12}$ | $10^{-4}$ | $1.4\times10^{-8}$ | $1.9\times10^{-8}$ |
    | $10^{-8}$ | $10^{-1}$ | $4.2\times10^{-4}$ | $2.8\times10^{-7}$ |
    | $10^{-8}$ | $10^{-2}$ | $4.5\times10^{-6}$ | $1.9\times10^{-6}$ |
    | $10^{-8}$ | $10^{-3}$ | $1.4\times10^{-5}$ | $1.9\times10^{-5}$ |

    Where noise dominates, the extrapolated value is worse by the predicted factor 1.34. With noisy data the best strategy is a larger step plus extrapolation.

!!! example "MP2 correlation energy of water to the basis-set limit (computed for this note)"
    Water (O–H 0.958 Å, angle 104.5°), RHF and frozen-core MP2 with PySCF ([[mp2]]):

    | basis | functions | $E_{\rm HF}$ ($E_h$) | $E^{\rm corr}_{\rm MP2}$ ($E_h$) |
    |---|---:|---:|---:|
    | cc-pVDZ | 24 | −76.02677205 | −0.20166598 |
    | cc-pVTZ | 58 | −76.05712742 | −0.26150698 |
    | cc-pVQZ | 115 | −76.06479169 | −0.28284257 |
    | cc-pV5Z | 201 | −76.06704697 | −0.29155211 |

    Two-point estimates, Eq. [[#cbs]]: DT −0.28670, TQ −0.29841, Q5 −0.30069 $E_h$. The TQ estimate lies 6.9 m$E_h$ below the raw cc-pV5Z value at a fraction of its cost, and the TQ and Q5 estimates differ by 2.3 m$E_h$, a realistic uncertainty. The observed exponent from $X = 3, 4, 5$ (solving the analogue of Eq. [[#pobs]] for unequal ratios) is 2.48, short of the asymptotic 3, which is why the estimates still drift downward as $X$ grows. The HF increments (30.4, 7.7, 2.3 m$E_h$ from DZ→TZ to QZ→5Z) shrink faster than the correlation increments, as expected.

## Source

Richardson extrapolation, Romberg integration and the error analysis are standard numerical analysis, not from a book in the library; derived and checked here. The $X^{-3}$ model and the two-point formula are those of [[hjo-calibration-energies-atomization-reactions-barriers]], where their source is given. Zero-noise extrapolation is introduced in [[error-mitigation-for-vqe]], which cites its sources. Calculations in `Claude outputs/part0_numerics_course_batch1.py`, sections D and E (PySCF 2.15).
