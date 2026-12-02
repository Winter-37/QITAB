---
id: finite-difference-derivatives
title: Finite-difference derivatives - forward, backward and central differences, the five-point stencil, second and mixed derivatives, undetermined coefficients, the optimal step under round-off, and the complex step
summary: A derivative is replaced by a weighted sum of function values on a stencil. Taylor expansion, or equivalently the method of undetermined coefficients, gives the weights and the leading error: forward difference O(h), central O(h²), the five-point (four-value) stencil (f₋₂ − 8f₋₁ + 8f₁ − f₂)/12h O(h⁴); for f'' the three-point O(h²) and five-point O(h⁴) formulas; and a four-point formula for mixed partials. Round-off adds an error growing like S ε|f|/hᵐ, where S is the sum of the absolute weights, so each formula has an optimal step and a best attainable error ε^{p/(p+m)}. The complex step Im f(x + ih)/h has no subtraction and reaches machine precision. Worked examples: error-versus-step V curves, an RHF gradient and force constant of HF compared with PySCF analytic derivatives, and the finite-field polarizability of water compared with CPHF.
status: in-progress
kind: theory
level: intermediate
tags: [finite-difference, numerical-differentiation, central-difference, five-point-stencil, undetermined-coefficients, truncation-error, round-off-error, optimal-step, complex-step, numerical-gradient, numerical-hessian, finite-field, polarizability]
prerequisites: [taylor-and-maclaurin-expansions, floating-point-and-numerical-error, polynomial-interpolation]
related: [richardson-extrapolation, multivariable-taylor-expansion, rhf-analytic-gradient, rhf-analytic-hessian, cphf-closed-shell, polarizabilities-and-dispersion-coefficients, analytic-gradients-and-force-constants]
key: five
order: 12
date: 2026-12-02
---

## Introduction

Derivatives are everywhere in computational chemistry: forces are first derivatives of the energy, force constants and vibrational frequencies are second derivatives, dipole moments and polarizabilities are first and second derivatives with respect to an electric field. When an analytic derivative is not available, or must be checked, the derivative is approximated by differences of function values at nearby points.

**The familiar picture.** The slope of a curve is "rise over run" between two nearby points, the definition of the derivative before the limit is taken. With a finite run $h$ the slope belongs to the chord, not to the tangent; the chord through two points placed symmetrically around $x$ is a much better approximation to the tangent than the chord starting at $x$.

**The result.** Every **finite-difference formula** is a weighted sum of function values on a **stencil** of points spaced $h$ apart. Its **truncation error** comes from the Taylor terms it fails to cancel and shrinks as a power of $h$: the forward difference as $h$, the **central difference** as $h^2$, the **five-point stencil** as $h^4$. The weights follow from a small linear system, the **method of undetermined coefficients**. Round-off pulls the other way: dividing nearly equal function values by $h^m$ amplifies their errors, so each formula has an **optimal step** and a floor on its accuracy. The **complex step** sidesteps the subtraction for analytic functions.

**How this note gets there.** It derives the basic differences from Taylor series, generalizes to arbitrary stencils, treats second and mixed derivatives, builds the round-off model and the optimal step, introduces the complex step, and applies all of it to RHF energies with PySCF.

## Notation

Step $h > 0$, $f_j = f(x + jh)$. A formula for the $m$-th derivative has the form

$$
f^{(m)}(x)\approx D_h = \frac1{h^m}\sum_jw_jf_j .
$$

It has **order** $p$ if $D_h - f^{(m)}(x) = C\,h^pf^{(q)}(\xi)$ with $q = p + m$ and $C$ a pure number (the **error constant**). $S = \sum_j|w_j|$. Machine epsilon $\varepsilon = 2.2\times10^{-16}$ ([[floating-point-and-numerical-error]]).

## First derivatives from Taylor series

Expand $f_{\pm1} = f \pm hf' + \tfrac{h^2}2f'' \pm \tfrac{h^3}6f''' + \tfrac{h^4}{24}f^{(4)} \pm \cdots$ ([[taylor-and-maclaurin-expansions]]).

- **Forward difference.** $(f_1 - f_0)/h = f' + \tfrac h2f'' + O(h^2)$: first order.
- **Backward difference.** $(f_0 - f_{-1})/h = f' - \tfrac h2f'' + O(h^2)$: first order, error of opposite sign.
- **Central difference.** Subtracting the two expansions cancels every even power:

$$
\frac{f_1 - f_{-1}}{2h} = f' + \frac{h^2}6f''' + \frac{h^4}{120}f^{(5)} + \cdots
\label{central}
$$

Second order, and the error series contains only even powers of $h$. That last fact is what makes [[richardson-extrapolation]] so effective on central differences.

**The five-point stencil.** Combining central differences with steps $h$ and $2h$ so that the $h^2$ terms cancel:

$$
f'(x) = \frac{f_{-2} - 8f_{-1} + 8f_1 - f_2}{12h} - \frac{h^4}{30}f^{(5)}(\xi).
\label{five}
$$

It is usually called the five-point stencil although the centre weight is zero, so it uses four function values.

## Arbitrary stencils: the method of undetermined coefficients

For offsets $j\in J$ (say $n$ of them), require the formula to be exact for $1, x, \dots, x^{n-1}$. Inserting the Taylor series $f_j = \sum_kj^kh^kf^{(k)}/k!$ into $\sum_jw_jf_j/h^m$ and matching coefficients gives

$$
\sum_{j\in J}w_j\,j^k = m!\,\delta_{km},\qquad k = 0, 1, \dots, n-1 .
\label{undet}
$$

This is a Vandermonde system in the offsets, so it has a unique solution. The first unmatched moment fixes the error: if $k = q$ is the first power with $\sum_jw_jj^q\ne0$, then $C = \sum_jw_jj^q/q!$ and the order is $p = q - m$. For symmetric stencils the odd (for $m$ even) or even (for $m$ odd) moments vanish by symmetry, which gains one order for free.

The same weights are obtained by differentiating the interpolating polynomial through the stencil ([[polynomial-interpolation]]), because both constructions are exact on $\mathcal P_{n-1}$ and the interpolant is unique.

Solving Eq. [[#undet]] in exact rational arithmetic gives:

| formula | offsets | weights $w_j$ | leading error |
|---|---|---|---|
| forward $f'$ | 0, 1 | $-1, 1$ | $+\tfrac12h\,f''$ |
| central $f'$ | $-1, 0, 1$ | $-\tfrac12, 0, \tfrac12$ | $+\tfrac16h^2f'''$ |
| one-sided $f'$ | 0, 1, 2 | $-\tfrac32, 2, -\tfrac12$ | $-\tfrac13h^2f'''$ |
| five-point $f'$ | $-2,\dots,2$ | $\tfrac1{12}, -\tfrac23, 0, \tfrac23, -\tfrac1{12}$ | $-\tfrac1{30}h^4f^{(5)}$ |
| seven-point $f'$ | $-3,\dots,3$ | $-\tfrac1{60}, \tfrac3{20}, -\tfrac34, 0, \tfrac34, -\tfrac3{20}, \tfrac1{60}$ | $+\tfrac1{140}h^6f^{(7)}$ |
| three-point $f''$ | $-1, 0, 1$ | $1, -2, 1$ | $+\tfrac1{12}h^2f^{(4)}$ |
| five-point $f''$ | $-2,\dots,2$ | $-\tfrac1{12}, \tfrac43, -\tfrac52, \tfrac43, -\tfrac1{12}$ | $-\tfrac1{90}h^4f^{(6)}$ |

The one-sided three-point formula is used at the edge of a grid, where no point exists on one side; it is second order but with twice the error constant of the central difference.

## Second and mixed derivatives

**Second derivative.** Adding the expansions of $f_{\pm1}$ cancels the odd powers:

$$
f''(x) = \frac{f_1 - 2f_0 + f_{-1}}{h^2} - \frac{h^2}{12}f^{(4)}(\xi).
\label{second}
$$

This is the formula behind the grid Hamiltonians of the Schrödinger equation and behind numerical force constants from energies.

**Mixed partials.** For $f(x, y)$ with steps $h$ in $x$ and $k$ in $y$, a central difference in $y$ of central differences in $x$:

$$
\frac{\partial^2f}{\partial x\partial y}\approx\frac{f(x{+}h, y{+}k) - f(x{+}h, y{-}k) - f(x{-}h, y{+}k) + f(x{-}h, y{-}k)}{4hk},
\label{mixed}
$$

with leading error $\tfrac{h^2}6f_{xxxy} + \tfrac{k^2}6f_{xyyy}$ ([[multivariable-taylor-expansion]]). An $N$-dimensional Hessian by this route needs $O(N^2)$ energies. In quantum chemistry the Hessian is therefore built from central differences of analytic gradients: $2N$ gradient calculations, and the round-off is that of a first derivative.

## Round-off and the optimal step

**Error model.** Suppose each computed $f_j$ carries an error of at most $\delta$: $\delta\approx\varepsilon|f|$ for a function evaluated to full precision, or the convergence threshold for an SCF energy. The round-off error of $D_h$ is then at most $S\delta/h^m$, while the truncation error is about $|C|h^p|f^{(q)}|$. The total

$$
E(h) = |C|\,|f^{(q)}|\,h^p + \frac{S\,\delta}{h^m}
$$

is minimized at

$$
h_{\rm opt} = \Big(\frac{m\,S\,\delta}{p\,|C|\,|f^{(q)}|}\Big)^{1/(p+m)},\qquad E(h_{\rm opt})\propto\delta^{p/(p+m)} .
\label{hopt}
$$

**Consequences.**

- **Higher order pays twice.** A larger $p$ both lowers the truncation error and raises the best attainable accuracy: with $\delta = \varepsilon$ the floors are about $\varepsilon^{1/2}\approx10^{-8}$ (forward), $\varepsilon^{2/3}\approx10^{-11}$ (central) and $\varepsilon^{4/5}\approx10^{-13}$ (five-point).
- **Higher derivatives lose more.** For $f''$ the exponent is $p/(p+2)$: the three-point formula cannot beat about $\varepsilon^{1/2}$.
- **Scale.** $h$ is measured relative to the scale on which $f$ varies. For bond lengths in bohr, $10^{-3}$–$10^{-2}$ is typical for central differences of SCF energies.
- **Convergence of the inner problem.** $\delta$ is set by how well each energy is converged, not by $\varepsilon$, when the function is itself the result of an iteration. Variational energies (SCF, CI) are forgiving, because their error is quadratic in the error of the wave function; properties computed from the wave function (dipoles, gradients) carry first-order errors.

## The complex step

For $f$ analytic and real on the real axis,

$$
f(x + ih) = f(x) + ihf'(x) - \frac{h^2}2f''(x) - \frac{ih^3}6f'''(x) + \cdots
\quad\Rightarrow\quad
f'(x) = \frac{\operatorname{Im}f(x + ih)}h + O(h^2).
\label{cstep}
$$

There is no subtraction of nearly equal numbers, so round-off does not grow as $h\to0$. With $h = 10^{-20}$ the truncation error is far below $\varepsilon$ and the derivative is correct to machine precision. The requirement is that the code computing $f$ accepts complex arguments and is analytic: no `abs`, no comparisons on the value, no complex conjugation. It does not extend simply to second derivatives, because $\operatorname{Re}f(x + ih) = f - h^2f''/2$ reintroduces the cancellation. Automatic differentiation generalizes the idea.

## Worked examples

!!! example "Error versus step: the V curves (computed for this note)"
    Relative errors for $f = e^x$ at $x = 1$:

    | $h$ | forward | central | five-point $f'$ | 3-pt $f''$ | 5-pt $f''$ | complex step |
    |---|---|---|---|---|---|---|
    | $10^{-1}$ | $5.2\times10^{-2}$ | $1.7\times10^{-3}$ | $3.3\times10^{-6}$ | $8.3\times10^{-4}$ | $1.1\times10^{-6}$ | $1.7\times10^{-3}$ |
    | $10^{-2}$ | $5.0\times10^{-3}$ | $1.7\times10^{-5}$ | $3.3\times10^{-10}$ | $8.3\times10^{-6}$ | $1.1\times10^{-10}$ | $1.7\times10^{-5}$ |
    | $10^{-3}$ | $5.0\times10^{-4}$ | $1.7\times10^{-7}$ | $1.5\times10^{-13}$ | $8.3\times10^{-8}$ | $1.6\times10^{-10}$ | $1.7\times10^{-7}$ |
    | $10^{-4}$ | $5.0\times10^{-5}$ | $1.7\times10^{-9}$ | $4.5\times10^{-13}$ | $1.4\times10^{-8}$ | $3.2\times10^{-8}$ | $1.7\times10^{-9}$ |
    | $10^{-5}$ | $5.0\times10^{-6}$ | $2.2\times10^{-11}$ | $1.1\times10^{-11}$ | $2.2\times10^{-6}$ | $5.5\times10^{-6}$ | $1.7\times10^{-11}$ |
    | $10^{-6}$ | $5.0\times10^{-7}$ | $6.0\times10^{-11}$ | $4.7\times10^{-11}$ | $4.3\times10^{-6}$ | $2.5\times10^{-4}$ | $1.7\times10^{-13}$ |
    | $10^{-8}$ | $2.4\times10^{-9}$ | $2.4\times10^{-9}$ | $3.8\times10^{-9}$ | 1.0 | 0.59 | 0 |
    | $10^{-10}$ | $5.7\times10^{-7}$ | $2.5\times10^{-7}$ | $9.3\times10^{-7}$ | $1.6\times10^4$ | $3.4\times10^4$ | $1.6\times10^{-16}$ |

    Each column falls as $h^p$ down to a floor and then rises as $h^{-m}$. The second-derivative columns rise fastest ($h^{-2}$) and are useless below $h = 10^{-6}$. The complex step follows the central difference while truncation dominates (both errors are $h^2f'''/6$) and then keeps falling.

    **Optimal steps.** Eq. [[#hopt]] with $\delta = \varepsilon|f|$ against the best step on a half-decade grid:

    | formula | predicted $h_{\rm opt}$ | predicted error bound | observed best error (at $h$) |
    |---|---:|---:|---|
    | forward | $3.0\times10^{-8}$ | $3.0\times10^{-8}$ | $2.4\times10^{-9}$ ($10^{-8}$) |
    | central | $8.7\times10^{-6}$ | $3.8\times10^{-11}$ | $1.2\times10^{-11}$ ($3.2\times10^{-6}$) |
    | five-point $f'$ | $1.2\times10^{-3}$ | $3.5\times10^{-13}$ | $7.5\times10^{-14}$ ($3.2\times10^{-4}$) |
    | three-point $f''$ | $3.2\times10^{-4}$ | $1.7\times10^{-8}$ | $1.1\times10^{-8}$ ($3.2\times10^{-4}$) |
    | five-point $f''$ | $6.1\times10^{-3}$ | $4.7\times10^{-11}$ | $3.0\times10^{-11}$ ($3.2\times10^{-3}$) |

    The model adds the worst-case round-off of every value, so it overestimates the error by a factor of a few; the location of the minimum is right to within a factor of 3.

    **Mixed partial.** $f = e^{x + 2y}$ at $(0.5, 0.25)$, $h = k$, Eq. [[#mixed]]: relative errors $8.36\times10^{-3}$, $8.33\times10^{-5}$, $8.33\times10^{-7}$, $7.8\times10^{-9}$ for $h = 10^{-1}, \dots, 10^{-4}$, against the predicted $\tfrac{10}{12}h^2$ ($f_{xxxy} = 2f$, $f_{xyyy} = 8f$, $f_{xy} = 2f$). Below $10^{-4}$ round-off takes over ($1.6\times10^{-7}$ at $10^{-5}$).

    **Complex step on a cancelling function.** $f = e^x/(\sin^3x + \cos^3x)$ at $x = 1.5$, $f' = 3.622033700716$: complex step relative error $1.2\times10^{-16}$ at $h = 10^{-8}$ and $10^{-12}$; central difference $1.5\times10^{-9}$ at $10^{-8}$ and $1.1\times10^{-4}$ at $10^{-12}$.

!!! example "RHF force and force constant of HF (computed for this note)"
    HF molecule, RHF/6-31G\*, $R = 1.733$ bohr (0.917 Å, near the experimental bond length and not the RHF minimum), energies converged to $10^{-12}$ $E_h$. PySCF analytic values: $E = -100.0007462159$ $E_h$, $dE/dR = 0.0064973990$ $E_h$/bohr, $d^2E/dR^2 = 0.65543969$ $E_h$/bohr².

    | $h$ (bohr) | central $dE/dR$ error | five-point $dE/dR$ error | 3-pt $d^2E/dR^2$ error | 5-pt $d^2E/dR^2$ error |
    |---|---:|---:|---:|---:|
    | $10^{-1}$ | $-4.1\times10^{-3}$ | $1.1\times10^{-4}$ | $7.2\times10^{-3}$ | $-1.4\times10^{-4}$ |
    | $3\times10^{-2}$ | $-3.7\times10^{-4}$ | $8.8\times10^{-7}$ | $6.5\times10^{-4}$ | $-1.1\times10^{-6}$ |
    | $10^{-2}$ | $-4.1\times10^{-5}$ | $1.1\times10^{-8}$ | $7.2\times10^{-5}$ | $-1.4\times10^{-8}$ |
    | $3\times10^{-3}$ | $-3.7\times10^{-6}$ | $-2.1\times10^{-10}$ | $6.5\times10^{-6}$ | $-1.9\times10^{-8}$ |
    | $10^{-3}$ | $-4.1\times10^{-7}$ | $-3.5\times10^{-10}$ | $6.2\times10^{-7}$ | $-1.1\times10^{-7}$ |
    | $10^{-4}$ | $-4.8\times10^{-9}$ | $-9.2\times10^{-10}$ | $-1.2\times10^{-5}$ | $-1.5\times10^{-5}$ |
    | $10^{-5}$ | $5.5\times10^{-9}$ | $8.1\times10^{-9}$ | $-3.5\times10^{-5}$ | $1.3\times10^{-4}$ |

    The analytic and numerical derivatives agree to $10^{-10}$ $E_h$/bohr for the force and $10^{-8}$ $E_h$/bohr² for the force constant at the best steps, which is the standard check of an analytic-derivative code ([[rhf-analytic-gradient]], [[rhf-analytic-hessian]]). The force-constant columns turn up at $h = 10^{-4}$: an energy noise of a few $10^{-14}$ $E_h$, divided by $h^2 = 10^{-8}$. Loosening the SCF threshold to $10^{-5}$ changed the $h = 10^{-3}$ results by less than $2\times10^{-7}$: the converged energy is stationary in the orbitals, so its error is far smaller than the threshold.

!!! example "Finite-field polarizability of water (computed for this note)"
    Water (O–H 0.958 Å, angle 104.5°), RHF/aug-cc-pVDZ, field $F$ along the $C_2$ axis ($z$) added to the one-electron Hamiltonian, energies converged to $10^{-13}$ $E_h$. With $E(F) = E_0 - \mu_zF - \tfrac12\alpha_{zz}F^2 - \cdots$, the polarizability is $-d^2E/dF^2$ or $d\mu_z/dF$. Coupled-perturbed Hartree–Fock gives $\alpha_{xx}, \alpha_{yy}, \alpha_{zz} = 7.3251, 9.0430, 8.0560$ a.u. ([[cphf-closed-shell]]).

    | $F$ (a.u.) | $\alpha_{zz}$, three-point in $E$ | five-point in $E$ | central in $\mu_z$ |
    |---|---:|---:|---:|
    | $10^{-2}$ | 8.060763 | 8.055968 | 8.065529 |
    | $3\times10^{-3}$ | 8.056434 | 8.056007 | 8.056862 |
    | $10^{-3}$ | 8.056054 | 8.056006 | 8.056102 |
    | $3\times10^{-4}$ | 8.056005 | 8.055999 | 8.056015 |
    | $10^{-4}$ | 8.055929 | 8.055906 | 8.056008 |
    | $10^{-5}$ | 8.049739 | 8.047962 | 8.056014 |
    | CPHF | 8.056007 | | |

    Fields of $10^{-3}$–$3\times10^{-3}$ a.u. are the sweet spot for second derivatives of the energy. Differentiating the dipole, a first derivative, tolerates fields ten times smaller. At $F = 10^{-2}$ the hyperpolarizability terms ($F^2\gamma$) are visible in the three-point values, and the five-point formula removes them.

## Limitations

- **Noise** in the function values (incompletely converged iterations, grids in DFT, sampling noise on quantum hardware) sets $\delta$ and therefore the best possible step and accuracy.
- **Non-smooth functions** (a change of SCF solution, a grid point crossing an atom) break the Taylor model; the error then does not fall as $h^p$.
- **Cost.** A full Hessian from energies needs $O(N^2)$ evaluations, from gradients $2N$; analytic derivatives are preferred for production.

## Source

Standard numerical analysis (Taylor-series derivations, undetermined coefficients, round-off model, complex-step differentiation), not from a book in the library; derived and checked here. The error model of Eq. [[#hopt]] generalizes the central-difference analysis of [[floating-point-and-numerical-error]]. Numerical and PySCF calculations (PySCF 2.15: RHF analytic gradient and Hessian, and a CPHF solve written with `pyscf.scf.cphf`) in `Claude outputs/part0_numerics_course_batch1.py`, sections B and C.
