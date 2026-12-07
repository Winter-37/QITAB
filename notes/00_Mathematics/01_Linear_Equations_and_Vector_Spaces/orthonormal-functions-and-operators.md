---
id: orthonormal-functions-and-operators
title: Complete orthonormal functions, the delta function, and operators
summary: Functions behave like vectors with infinitely many components. The inner product ⟨f, g⟩ = ∫ f* g gives them lengths, angles and orthogonality, and sines and cosines are orthogonal. A Fourier coefficient is a projection onto one basis function, and a truncated expansion is the best approximation in mean square. For f(x) = x on [−π, π] the coefficients are 2(−1)^(k+1)/k, and Parseval's identity checks them. Expanding in a complete orthonormal set turns integrals into scalar products of coefficient vectors. Completeness gives the Dirac delta function, and operators become matrices with elements ⟨j|Ô|i⟩, local or nonlocal and Hermitian when ⟨a|Ô|b⟩ = ⟨b|Ô|a⟩*. An operator eigenvalue equation becomes a matrix eigenvalue problem, which a finite basis truncates. Position kets |x⟩ tie it all together.
status: in-progress
kind: theory
level: introductory
tags: [basics, function-space, hilbert-space, inner-product, fourier-series, parseval, dirac-delta, hermitian, completeness, basis-expansion, matrix-representation, strang]
prerequisites: [dirac-notation, gram-schmidt-and-qr-factorization, projections-and-projection-matrices]
related: [matrix-eigenvalue-problem, linear-variation-method, variational-principle, fourier-series, fourier-transforms-and-the-dirac-delta, classical-orthogonal-polynomials, sturm-liouville-theory]
key: matrix-representation
order: 210
date: 2026-12-07
---

## Introduction

Wave functions are functions, not lists of numbers, yet quantum chemistry handles them with matrices. The bridge is the idea of this note: **a function is a vector with infinitely many components**, and a function expanded in a complete orthonormal set behaves exactly like a vector, with the expansion coefficients as its components.

**The familiar picture.** A musical sound can be described by its waveform, or by how much of each pure frequency it contains; the second description is a list of numbers. Fourier series do this for periodic functions, and any complete orthonormal set of functions does the same. The orthonormal bases, projections and least-squares ideas of the previous notes carry over almost word for word.

**The result.** Integrals of products of functions become scalar products of coefficient vectors; truncating an expansion gives the best approximation in the least-squares sense; operators acting on functions become matrices; and an operator eigenvalue equation, such as the Schrödinger equation, becomes a matrix eigenvalue problem. Completeness also produces the **Dirac delta function**, the infinitely sharp spike that represents a single point.

**How this note gets there.** It defines lengths and inner products of functions, treats Fourier coefficients as projections with a worked example, then states completeness and derives the delta function, carries bra–ket notation over to functions, defines local, nonlocal and Hermitian operators, reduces the operator eigenvalue equation to a matrix problem, and introduces position kets.

## Functions as vectors: length and inner product

A vector $\mathbf v=(v_1,\dots,v_n)$ has $\|\mathbf v\|^2=\sum_iv_i^2$. A function $f(x)$ on an interval has one "component" for every $x$, and the sum becomes an integral:

$$
\|f\|^2=\int_a^b|f(x)|^2\,dx,\qquad
\langle f,g\rangle=\int_a^bf^*(x)\,g(x)\,dx .
\label{inner-product-functions}
$$

(Complex conjugation on the first factor, as for complex vectors in [[dirac-notation]].) Everything built on inner products follows: $f$ and $g$ are **orthogonal** when $\langle f,g\rangle=0$, the angle between real functions has $\cos\theta=\langle f,g\rangle/(\|f\|\|g\|)$, and the Schwarz inequality $|\langle f,g\rangle|\le\|f\|\|g\|$ holds ([[projections-and-projection-matrices]]).

!!! example "Lengths and angles of functions"

    On $[0,1]$: $\|x\|^2=\int_0^1x^2dx=\tfrac13$, so the "length" of $f(x)=x$ is $1/\sqrt3$. The angle between $1$ and $x$ has $\cos\theta=\frac{\int_0^1x\,dx}{1\cdot(1/\sqrt3)}=\frac{\sqrt3}2$: $30^\circ$. On $[0,2\pi]$: $\langle\sin x,\cos x\rangle=0$, $\langle\sin x,\sin2x\rangle=0$, $\|\sin x\|^2=\pi$, $\|1\|^2=2\pi$.

The space of all functions with finite length is infinite-dimensional (a **Hilbert space**). Infinite sequences $(v_1,v_2,\dots)$ with $\sum v_i^2<\infty$ form its discrete version: $(\tfrac12,\tfrac14,\tfrac18,\dots)$ has length $\sqrt{1/4+1/16+\dots}=1/\sqrt3$.

## Fourier coefficients are projections

On $[-\pi,\pi]$, the functions $1,\cos x,\sin x,\cos2x,\sin2x,\dots$ are mutually orthogonal, and the **Fourier series** expands

$$
f(x)=a_0+\sum_{k\ge1}\bigl(a_k\cos kx+b_k\sin kx\bigr).
$$

Because the basis is orthogonal, each coefficient is a one-dimensional projection, exactly as $c_j=\mathbf q_j^{\mathsf T}\mathbf b$ for an orthonormal basis ([[gram-schmidt-and-qr-factorization]]): take the inner product of both sides with $\sin kx$, and all terms but one vanish,

$$
b_k=\frac{\langle\sin kx,f\rangle}{\langle\sin kx,\sin kx\rangle}=\frac1\pi\int_{-\pi}^{\pi}f(x)\sin kx\,dx,\qquad a_k=\frac1\pi\int_{-\pi}^{\pi}f(x)\cos kx\,dx,\qquad a_0=\frac1{2\pi}\int_{-\pi}^{\pi}f\,dx .
$$

**The truncated series is the best approximation.** The first $N$ terms are the projection of $f$ onto the span of the first $N$ basis functions, so, as in least squares ([[least-squares-and-the-normal-equations]]), no other combination of those functions has a smaller mean-square error $\|f-S_N\|^2$. Adding terms can only decrease it.

!!! example "The Fourier series of $f(x)=x$ on $[-\pi,\pi]$"

    $f$ is odd, so every $a_k=0$. Integrating by parts,
    $$
    b_k=\frac1\pi\int_{-\pi}^{\pi}x\sin kx\,dx=\frac{2(-1)^{k+1}}{k}:\qquad x=2\left(\sin x-\frac{\sin2x}2+\frac{\sin3x}3-\cdots\right).
    $$
    **Parseval's identity** is Pythagoras for this orthogonal basis: $\|f\|^2=\sum_k b_k^2\|\sin kx\|^2$, i.e.
    $$
    \int_{-\pi}^{\pi}x^2dx=\frac{2\pi^3}3=\pi\sum_{k\ge1}\frac4{k^2}=4\pi\cdot\frac{\pi^2}6 .
    $$
    The mean-square error of the partial sums, $\|f\|^2-\pi\sum_{k\le N}b_k^2$, falls as terms are added:

    | terms $N$ | $\|f-S_N\|^2$ | relative to $\|f\|^2$ |
    |---|---|---|
    | 1 | 8.10 | 39 % |
    | 3 | 3.57 | 17 % |
    | 10 | 1.20 | 6 % |

![Partial Fourier sums of f(x) = x on [−π, π] with 1, 3 and 10 sine terms. They approach the straight line in the interior; near ±π every partial sum returns to zero, because each sine vanishes there, and the overshoot next to the endpoints does not disappear (the Gibbs phenomenon), although its width shrinks.](fourier-partial-sums.png)

Convergence in mean square does not mean convergence at every point: every partial sum is 0 at $x=\pm\pi$, where $f=\pm\pi$. More on Fourier series is in [[fourier-series]].

## Complete orthonormal sets

Let $\{\psi_i(x)\}_{i=1}^{\infty}$ be orthonormal on an interval (limits dropped below),

$$
\int\mathrm dx\ \psi_i^*(x)\,\psi_j(x)=\delta_{ij},
$$

and **complete**: any well-behaved $a(x)$ can be written

$$
a(x)=\sum_i\psi_i(x)\,a_i .
$$

(Completeness means no function is left out: none is orthogonal to all the $\psi_i$ except zero. The normalised sines and cosines are complete on $[-\pi,\pi]$, and so are the eigenfunctions of the usual quantum-mechanical Hamiltonians, [[sturm-liouville-theory]].) Multiplying by $\psi_j^*(x)$ and integrating, orthonormality picks out the coefficient,

$$
a_j=\int\mathrm dx\ \psi_j^*(x)\,a(x).
$$

So a function is fixed by its components $\{a_i\}$, exactly as a vector is fixed by its components in a basis, and $\langle a|b\rangle=\sum_ia_i^*b_i$ (Parseval). Orthonormal polynomials made by Gram–Schmidt, such as the Legendre polynomials, are another complete set ([[classical-orthogonal-polynomials]]).

## The Dirac delta function

Insert the coefficient formula back into the expansion:

$$
a(x)=\int\mathrm dx'\ \Big[\sum_i\psi_i(x)\,\psi_i^*(x')\Big]\,a(x').
$$

The bracket reproduces any function under the integral, which defines the **Dirac delta function**:

$$
\sum_i\psi_i(x)\,\psi_i^*(x')=\delta(x-x'),\qquad a(x)=\int\mathrm dx'\ \delta(x-x')\,a(x').
\label{delta-completeness}
$$

This is the continuous analogue of $a_i=\sum_j\delta_{ij}a_j$, and $\delta(x-x')=\delta(x'-x)$ like $\delta_{ij}=\delta_{ji}$. Setting $x=0$ and then $a\equiv1$:

$$
a(0)=\int\mathrm dx\ a(x)\,\delta(x),\qquad\int\mathrm dx\ \delta(x)=1,
$$

for any interval containing $x=0$. A concrete representation is a box of unit area that shrinks to zero width:

$$
\delta(x)=\lim_{\varepsilon\to0}\delta_\varepsilon(x),\qquad
\delta_\varepsilon(x)=\begin{cases}1/(2\varepsilon)&-\varepsilon<x<\varepsilon\\0&\text{otherwise.}\end{cases}
$$

Check: $\int a(x)\delta_\varepsilon(x)\,\mathrm dx=\frac1{2\varepsilon}\int_{-\varepsilon}^{\varepsilon}a(x)\,\mathrm dx$, the average of $a$ over $[-\varepsilon,\varepsilon]$. For continuous $a$ this tends to $a(0)$ as $\varepsilon\to0$ (mean value theorem). For $a=\cos x$ the average is $0.9589$ at $\varepsilon=\tfrac12$ and $0.9983$ at $\varepsilon=\tfrac1{10}$, approaching $\cos0=1$. More representations are in [[fourier-transforms-and-the-dirac-delta]].

## Bra-ket notation for functions

Define

$$
\psi_i(x)\leftrightarrow|i\rangle,\quad a(x)\leftrightarrow|a\rangle,\quad a^*(x)\leftrightarrow\langle a|,\qquad
\langle a|b\rangle\equiv\int\mathrm dx\ a^*(x)\,b(x).
$$

Then orthonormality, components and expansion read $\langle i|j\rangle=\delta_{ij}$, $a_i=\langle i|a\rangle$, $|a\rangle=\sum_i|i\rangle\langle i|a\rangle$, identical to the finite-dimensional formulas in [[dirac-notation]]. Every finite-dimensional result whose proof only used these rules carries over.

## Operators on functions

An operator maps a function to a function, $\hat Oa(x)=b(x)$, or $\hat O|a\rangle=|b\rangle$.

- **Nonlocal (integral) operator:** $b(x)=\int\mathrm dx'\ O(x,x')\,a(x')$. Finding $b$ at one point needs $a$ everywhere. The kernel $O(x,x')$ is a "continuous matrix", the analogue of $b_i=\sum_jO_{ij}a_j$. The Hartree–Fock exchange operator is of this type.
- **Local operator:** $b(x_0)$ depends only on $a$ in an infinitesimal neighbourhood of $x_0$. Multiplication by a potential $V(x)$ and $\mathrm d/\mathrm dx$ are local.

**Matrix elements and eigenfunctions.** Write

$$
\langle a|\hat O|b\rangle\equiv\int\mathrm dx\ a^*(x)\,\hat O\,b(x).
$$

If $\hat O\phi_\alpha=\omega_\alpha\phi_\alpha$ with $\langle\alpha|\alpha\rangle=1$, then $\omega_\alpha=\langle\alpha|\hat O|\alpha\rangle$. "Multiplying by $\langle a|$" now means multiplying by $a^*(x)$ and integrating.

**Hermitian operators** satisfy

$$
\int\mathrm dx\ a^*(x)\,\hat O\,b(x)=\Big[\int\mathrm dx\ b^*(x)\,\hat O\,a(x)\Big]^*,\qquad
\langle a|\hat O|b\rangle=\langle b|\hat O|a\rangle^* .
$$

This is the same condition as for matrices, so the proofs in [[matrix-eigenvalue-problem]] apply unchanged: eigenvalues are real and eigenfunctions can be chosen orthonormal.

!!! warning "Hermiticity depends on the function space"

    For differential operators the condition holds only after integration by parts with boundary terms that vanish. For example $-\mathrm i\,\mathrm d/\mathrm dx$ is Hermitian on functions that vanish at the ends of the interval (or are periodic), not on arbitrary functions. This is why trial functions in the [[variational-principle]] must obey the same boundary conditions as the exact solutions.

## Operator eigenvalue problem becomes a matrix problem

**Matrix representation.** Since $\hat O\psi_i$ is again a function, expand it:

$$
\hat O\psi_i(x)=\sum_j\psi_j(x)\,O_{ji},\qquad O_{ji}=\int\mathrm dx\ \psi_j^*(x)\,\hat O\,\psi_i(x)=\langle j|\hat O|i\rangle .
\label{matrix-representation}
$$

In bra-ket form this is $\hat O|i\rangle=\sum_j|j\rangle\langle j|\hat O|i\rangle$, the identity inserted; it is the column rule of [[linear-transformations]] with infinitely many columns.

**Eigenvalue problem.** Expand the unknown eigenfunction, $\phi(x)=\sum_ic_i\psi_i(x)$, insert into $\hat O\phi=\omega\phi$, multiply by $\psi_j^*$ and integrate:

$$
\sum_iO_{ji}\,c_i=\omega\,c_j\quad\Longleftrightarrow\quad\mathbf O\mathbf c=\omega\,\mathbf c .
$$

$\mathbf O$ is infinite. Truncating to the first $N$ basis functions gives an $N\times N$ problem whose eigenvalues approximate the true ones; the lowest is an upper bound to the exact lowest eigenvalue ([[linear-variation-method]]). This truncation is what every finite-basis electronic-structure calculation does.

!!! example "The position operator in a three-function basis"

    Take the particle-in-a-box functions $\psi_n(x)=\sqrt2\sin n\pi x$ on $[0,1]$, $n=1,2,3$, and the local operator $\hat x$ (multiplication by $x$). The matrix elements $X_{mn}=\int_0^1\psi_m\,x\,\psi_n\,dx$ are
    $$
    \mathbf X=\begin{bmatrix}\tfrac12&-\tfrac{16}{9\pi^2}&0\\-\tfrac{16}{9\pi^2}&\tfrac12&-\tfrac{48}{25\pi^2}\\0&-\tfrac{48}{25\pi^2}&\tfrac12\end{bmatrix}\approx\begin{bmatrix}0.5&-0.180&0\\-0.180&0.5&-0.195\\0&-0.195&0.5\end{bmatrix}.
    $$
    It is real symmetric (Hermitian), as it must be. Its eigenvalues $0.235$, $0.5$, $0.765$ are the positions at which the three-function basis can best "localise" a particle; with more basis functions they spread over the whole interval. This is the idea behind discrete-variable representations.

## The full picture: position kets

Introduce a continuous orthonormal basis $|x\rangle$ with

$$
\int\mathrm dx\ |x\rangle\langle x|=\mathbf 1,\qquad\langle x|x'\rangle=\delta(x-x').
$$

Then a function is the component of an abstract ket along $|x\rangle$: $b(x)=\langle x|b\rangle$, $a^*(x)=\langle a|x\rangle$, and $\psi_i(x)=\langle x|i\rangle$. Each earlier formula is an identity insertion:

- $\langle a|b\rangle=\int\mathrm dx\,\langle a|x\rangle\langle x|b\rangle$ gives the integral scalar product.
- $\langle i|j\rangle=\int\mathrm dx\,\langle i|x\rangle\langle x|j\rangle=\int\psi_i^*\psi_j$ gives orthonormality.
- $\langle x|x'\rangle=\sum_i\langle x|i\rangle\langle i|x'\rangle=\sum_i\psi_i(x)\psi_i^*(x')$ gives completeness as a delta function.
- $\langle x'|\hat O|a\rangle=\int\mathrm dx\,\langle x'|\hat O|x\rangle\langle x|a\rangle$ with $O(x',x)=\langle x'|\hat O|x\rangle$ gives the integral-operator form.
- Inserting $\sum_i|i\rangle\langle i|$ on both sides: $O(x,x')=\sum_{ij}\psi_i(x)\,O_{ij}\,\psi_j^*(x')$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Forgetting the weight $\langle\psi_k,\psi_k\rangle$.** $\sin kx$ on $[-\pi,\pi]$ has squared length $\pi$, not 1; divide by it or normalise first.
    - **Expecting pointwise convergence.** Fourier series converge in mean square; at jumps and endpoints the partial sums can stay far from $f$.
    - **Treating $\delta(x)$ as an ordinary function.** It only has meaning under an integral.
    - **Calling an operator Hermitian without boundary conditions.** Integration by parts must leave no boundary terms in the chosen function space.
    - **Forgetting that a truncated basis gives approximations.** The $N\times N$ eigenvalues are upper bounds (for the lowest) that improve as $N$ grows.

## Where it leads

Fourier series in detail are [[fourier-series]], and the Fourier transform and the delta function on the whole line are [[fourier-transforms-and-the-dirac-delta]]. Orthogonal polynomials and Sturm–Liouville problems supply further complete sets ([[classical-orthogonal-polynomials]], [[sturm-liouville-theory]]). The truncated matrix eigenvalue problem is the linear variation method ([[linear-variation-method]]).

## Check yourself

1. Compute $\langle x,x^2\rangle$ and $\langle1,x^2\rangle$ on $[-1,1]$. Which pairs among $1,x,x^2$ are orthogonal?
2. Find the constant term $a_0$ of the Fourier series of $|x|$ on $[-\pi,\pi]$, and say which of the $a_k$, $b_k$ vanish.
3. What is the closest function $a\cos x+b\sin x$ to $\sin2x$ on $[-\pi,\pi]$?
4. Find the length of the infinite vector $(\tfrac12,\tfrac14,\tfrac18,\dots)$.
5. Show that $\int\delta(x-x_0)f(x)\,dx=f(x_0)$ follows from $\int\delta(x)f(x)\,dx=f(0)$.
6. In the position-operator example, why is $X_{13}=0$? (Hint: symmetry about $x=\tfrac12$.)

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\langle x,x^2\rangle=\int_{-1}^1x^3dx=0$; $\langle1,x^2\rangle=\tfrac23$; $\langle1,x\rangle=0$. So $1\perp x$ and $x\perp x^2$, but $1$ and $x^2$ are not orthogonal (Gram–Schmidt replaces $x^2$ by $x^2-\tfrac13$).
2. $a_0=\frac1{2\pi}\int_{-\pi}^{\pi}|x|dx=\frac\pi2$. $|x|$ is even, so every $b_k=0$.
3. Zero: $\sin2x$ is orthogonal to both $\cos x$ and $\sin x$, so both projections vanish.
4. $\sqrt{\tfrac14+\tfrac1{16}+\dots}=\sqrt{\tfrac{1/4}{1-1/4}}=\tfrac1{\sqrt3}$.
5. Substitute $y=x-x_0$: $\int\delta(y)f(y+x_0)\,dy=f(x_0)$.
6. About $x=\tfrac12$, $\psi_1$ and $\psi_3$ are both symmetric, while $x-\tfrac12$ is antisymmetric. So $\int\psi_1(x-\tfrac12)\psi_3\,dx=0$, and $\int\psi_1\tfrac12\psi_3\,dx=0$ by orthogonality.

</details>

## Summary

- Functions are vectors: $\langle f,g\rangle=\int f^*g$, $\|f\|^2=\int|f|^2$; orthogonality, angles and Schwarz carry over.
- Fourier coefficients are projections; a truncated expansion is the best mean-square approximation; Parseval is Pythagoras.
- Complete orthonormal set: $a_j=\langle j|a\rangle$, $\sum_i\psi_i(x)\psi_i^*(x')=\delta(x-x')$.
- Operators become matrices $O_{ji}=\langle j|\hat O|i\rangle$; Hermitian operators give Hermitian matrices (given suitable boundary conditions).
- $\hat O\phi=\omega\phi$ becomes $\mathbf O\mathbf c=\omega\mathbf c$, truncated in any finite basis.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.2, pp. 24-30, Eqs. (1.116)-(1.140), Ex. 1.14-1.17 (complete orthonormal functions, the delta function, operators on functions, the operator eigenvalue problem as a matrix problem, position kets). Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 3.4, pp. 203-207 (Hilbert space, lengths and inner products of functions, Fourier series as projections, Gram–Schmidt for functions); Problems 3.4.20 and 3.4.21 are the models for exercises 4 and 3.

The Szabo-based sections keep the earlier note's text: the delta function (Ex. 1.14), the matrix problem (Ex. 1.15-1.16) and position kets (Ex. 1.17). The function-space introduction, the Fourier example with its error table and figure, the box-average numbers and the position-operator matrix are additions. All numbers come from `Claude outputs/part0_strang_batch5.py` (section E), which also draws the figure.
