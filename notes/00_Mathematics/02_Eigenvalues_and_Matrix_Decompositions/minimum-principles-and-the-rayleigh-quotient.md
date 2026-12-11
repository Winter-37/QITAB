---
id: minimum-principles-and-the-rayleigh-quotient
title: Minimum principles and the Rayleigh quotient
summary: For a symmetric positive definite A, solving Ax = b is the same as minimising the energy P(x) = ½xᵀAx − xᵀb. The minimum is at x = A⁻¹b and equals −½bᵀA⁻¹b. Least squares is a special case. Eigenvalues are minimum principles too. The Rayleigh quotient R(x) = xᵀAx/xᵀx lies between λ_min and λ_max and is stationary exactly at eigenvectors, with λ₁ = min R. Restricting x to a subspace gives the Ritz (Rayleigh–Ritz) method: a small eigenproblem whose eigenvalues are upper bounds that interlace with the true ones. This is the linear variation method of quantum chemistry. Worked on the second-difference matrix K₃.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, minimum-principle, energy-functional, rayleigh-quotient, rayleigh-ritz, variational-principle, interlacing, upper-bound, minimax, strang]
prerequisites: [positive-definite-matrices, matrix-eigenvalue-problem]
related: [linear-variation-method, variational-principle, upper-bounds-and-interlacing, congruence-law-of-inertia-and-generalized-eigenproblem, least-squares-and-the-normal-equations, davidson-and-jacobi-davidson-methods, calculus-of-variations-and-the-euler-lagrange-equation]
key: rayleigh
order: 120
date: 2026-12-11
---

## Introduction

Nature often solves equations by minimising something. A stretched spring settles where its energy is lowest, a soap film where its area is smallest, light along the path of least time. In linear algebra this becomes a powerful idea: for a symmetric positive definite matrix, **solving $\mathbf A\mathbf x=\mathbf b$ and minimising a quadratic energy are the same problem**, and **finding the lowest eigenvalue is minimising a ratio**, the Rayleigh quotient.

**Why it matters in chemistry.** The variational principle of quantum mechanics, that the expectation value of the Hamiltonian in any trial state is at least the ground-state energy, is the Rayleigh quotient statement for the Hamiltonian. Every finite-basis calculation (Hartree–Fock, configuration interaction, the linear variation method) is a Rayleigh–Ritz approximation, and the fact that its energies are upper bounds that decrease as the basis grows is the interlacing theorem of this note.

**The familiar picture.** A ball in a bowl rolls to the bottom. For the bowl $\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b$, the bottom is where the slope $\mathbf A\mathbf x-\mathbf b$ vanishes. Tilt the bowl ($\mathbf b$) and the bottom moves. Restrict the ball to a groove (a subspace) and it settles at the lowest point of the groove, never below the true bottom.

**How this note gets there.** It proves the energy minimum principle and its minimum value, recovers least squares, introduces the Rayleigh quotient and its bounds, shows stationarity at eigenvectors, and builds the Rayleigh–Ritz method with upper bounds and interlacing, all on the matrix $\mathbf K_3$.

## Solving $\mathbf A\mathbf x=\mathbf b$ by minimising energy

Let $\mathbf A$ be symmetric positive definite ([[positive-definite-matrices]]) and

$$
P(\mathbf x)=\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b .
$$

**Theorem.** $P$ is minimised exactly at the solution of $\mathbf A\mathbf x=\mathbf b$, and the minimum value is $P_{\min}=-\tfrac12\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b$.

*Proof.* Let $\mathbf x^*=\mathbf A^{-1}\mathbf b$. For any $\mathbf x$, a direct expansion gives

$$
P(\mathbf x)-P(\mathbf x^*)=\tfrac12(\mathbf x-\mathbf x^*)^{\mathsf T}\mathbf A(\mathbf x-\mathbf x^*)\ \ge0,
$$

with equality only at $\mathbf x=\mathbf x^*$ (positive definiteness). And $P(\mathbf x^*)=\tfrac12\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b-\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b$. In calculus language: the gradient of $P$ is $\mathbf A\mathbf x-\mathbf b$, zero at $\mathbf x^*$, and the Hessian $\mathbf A$ is positive definite. $\square$

!!! example "A $2\times2$ energy"

    $\mathbf A=\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$, $\mathbf b=(1,0)$: the minimiser is $\mathbf x^*=(\tfrac23,\tfrac13)$ with $P_{\min}=-\tfrac13=-\tfrac12\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b$. Any other point is higher: $P(\tfrac12,0)=-\tfrac14$ and $P(0,0)=0$.

**Least squares as a minimum principle.** Minimising $\|\mathbf A\mathbf x-\mathbf b\|^2=\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf A\mathbf x-2\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf b+\mathbf b^{\mathsf T}\mathbf b$ is $2P$ with $\mathbf A^{\mathsf T}\mathbf A$ in place of $\mathbf A$ and $\mathbf A^{\mathsf T}\mathbf b$ in place of $\mathbf b$, so the minimum solves the normal equations $\mathbf A^{\mathsf T}\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b$ ([[least-squares-and-the-normal-equations]]). In mechanics, $P$ is potential energy minus the work done by the load; the minimum principle is the starting point of the finite element method.

## The Rayleigh quotient

For symmetric $\mathbf A$ and $\mathbf x\ne\mathbf 0$, the **Rayleigh quotient** is

$$
R(\mathbf x)=\frac{\mathbf x^{\mathsf T}\mathbf A\mathbf x}{\mathbf x^{\mathsf T}\mathbf x}.
\label{rayleigh}
$$

**Bounds.** With eigenvalues $\lambda_1\le\lambda_2\le\dots\le\lambda_n$,

$$
\lambda_1\le R(\mathbf x)\le\lambda_n ,
$$

with $R=\lambda_1$ exactly for an eigenvector of $\lambda_1$ and $R=\lambda_n$ for one of $\lambda_n$. *Proof.* Expand $\mathbf x=\sum c_i\mathbf q_i$ in orthonormal eigenvectors: $R=\sum\lambda_ic_i^2/\sum c_i^2$, a weighted average of the eigenvalues, so it lies between the smallest and the largest. So

$$
\lambda_1=\min_{\mathbf x\ne\mathbf 0}R(\mathbf x),\qquad\lambda_n=\max_{\mathbf x\ne\mathbf 0}R(\mathbf x).
$$

**Stationary at every eigenvector.** The gradient of $R$ is $\tfrac{2}{\mathbf x^{\mathsf T}\mathbf x}(\mathbf A\mathbf x-R(\mathbf x)\mathbf x)$, zero exactly when $\mathbf A\mathbf x=R\mathbf x$. The intermediate eigenvalues are saddle points of $R$; they are characterised by the minimax principle (the $k$th eigenvalue is the smallest possible maximum of $R$ over $k$-dimensional subspaces).

**Accuracy.** If $\mathbf x$ is an eigenvector with an error of size $\varepsilon$, then $R(\mathbf x)$ is wrong only by about $\varepsilon^2$, because $R$ is stationary there. This is why variational energies are much more accurate than the wave functions behind them.

!!! example "Trial vectors for $\mathbf K_3$"

    $\mathbf K_3=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$ has $\lambda_1=2-\sqrt2\approx0.586$, with eigenvector $(1,\sqrt2,1)$.

    | trial $\mathbf x$ | $R(\mathbf x)$ |
    |---|---|
    | $(1,0,0)$ | 2 |
    | $(1,1,0)$ | 1 |
    | $(1,1,1)$ | $\tfrac23\approx0.667$ |
    | $(1,2,1)$ | $\tfrac23\approx0.667$ |
    | $(1,\sqrt2,1)$ | $2-\sqrt2\approx0.586$ |

    Every value is above $\lambda_1$, and the better the trial vector resembles the true one (a half sine wave), the closer the value.

![The Rayleigh quotient of A = [3 1; 1 2] for unit vectors x = (cos θ, sin θ), plotted against θ from 0 to 180 degrees. It oscillates between λ_min = 1.382 and λ_max = 3.618, touching them at the eigenvector directions (about 122 and 32 degrees).](rayleigh-quotient-2x2.png)

## The Rayleigh–Ritz method

Restrict $\mathbf x$ to a subspace spanned by the columns of an $n\times k$ matrix $\mathbf V$: $\mathbf x=\mathbf V\mathbf y$. Then

$$
R(\mathbf V\mathbf y)=\frac{\mathbf y^{\mathsf T}(\mathbf V^{\mathsf T}\mathbf A\mathbf V)\mathbf y}{\mathbf y^{\mathsf T}(\mathbf V^{\mathsf T}\mathbf V)\mathbf y},
$$

and its stationary points solve the small generalized eigenproblem $(\mathbf V^{\mathsf T}\mathbf A\mathbf V)\mathbf y=\theta(\mathbf V^{\mathsf T}\mathbf V)\mathbf y$ ([[congruence-law-of-inertia-and-generalized-eigenproblem]]). Its eigenvalues $\theta_1\le\dots\le\theta_k$ are the **Ritz values**.

- **Upper bounds:** $\theta_j\ge\lambda_j$ for each $j$ (the minimum over a subspace is at least the minimum over everything; the minimax principle extends this to every $j$).
- **Interlacing:** adding one basis vector moves each Ritz value down or leaves it, and the new values interlace with the old. In particular, the eigenvalues of an $(n-1)\times(n-1)$ principal submatrix interlace with those of the full matrix (Cauchy interlacing): for $\mathbf K_2$ inside $\mathbf K_3$, $0.586\le1\le2\le3\le3.414$.

!!! example "Two Ritz calculations for $\mathbf K_3$"

    With $\mathbf V=[(1,1,1)\ \ (1,0,-1)]$: $\mathbf V^{\mathsf T}\mathbf K_3\mathbf V=\operatorname{diag}(2,4)$ and $\mathbf V^{\mathsf T}\mathbf V=\operatorname{diag}(3,2)$, so the Ritz values are $\tfrac23$ and $2$. The first is an upper bound to $0.586$; the second happens to be exact (the vector $(1,0,-1)$ is an eigenvector).

    With $\mathbf V=[(1,1,1)\ \ (0,1,0)]$ the subspace contains $(1,\sqrt2,1)$ and $(1,-\sqrt2,1)$, and the Ritz values are exactly $2-\sqrt2$ and $2+\sqrt2$: when the subspace contains an eigenvector, Rayleigh–Ritz finds it.

**In quantum chemistry** this is the **linear variation method**: expand the trial wave function in $k$ basis functions, build $\mathbf H$ and $\mathbf S$ in that basis, and solve $\mathbf H\mathbf c=E\mathbf S\mathbf c$. The lowest root is an upper bound to the ground-state energy, the higher roots are upper bounds to the excited states, and they all decrease as the basis grows (MacDonald's theorem, [[linear-variation-method]], [[upper-bounds-and-interlacing]]). Davidson's method builds the subspace $\mathbf V$ adaptively for very large matrices ([[davidson-and-jacobi-davidson-methods]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Applying the energy minimum principle to an indefinite $\mathbf A$.** Then $P$ has a saddle, not a minimum; $\mathbf A\mathbf x=\mathbf b$ is still solvable but not by minimisation.
    - **Forgetting the denominator.** $\mathbf x^{\mathsf T}\mathbf A\mathbf x$ alone has no minimum over unnormalised vectors; divide by $\mathbf x^{\mathsf T}\mathbf x$ (or $\mathbf x^{\mathsf T}\mathbf M\mathbf x$ in a non-orthogonal basis).
    - **Expecting lower bounds.** Rayleigh–Ritz values are upper bounds; lower bounds need other methods.
    - **Reading a good energy as a good wave function.** The energy error is quadratic in the vector error.

## Where it leads

The continuous version, minimising $\int(\tfrac12u'^2-fu)\,dx$, leads to the finite element method and the calculus of variations ([[calculus-of-variations-and-the-euler-lagrange-equation]]). The variational principle of quantum mechanics is [[variational-principle]].

## Check yourself

1. Compute $R(1,0)$ and $R(1,1)$ for $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ and compare with its eigenvalues.
2. Show that $P(\mathbf x)-P(\mathbf x^*)=\tfrac12(\mathbf x-\mathbf x^*)^{\mathsf T}\mathbf A(\mathbf x-\mathbf x^*)$ by expanding the right side.
3. Show that every diagonal entry $a_{ii}$ of a symmetric matrix lies between $\lambda_{\min}$ and $\lambda_{\max}$.
4. For $\mathbf K_3$, why must the Ritz value from any single trial vector be at least $0.586$?
5. If $\mathbf x$ differs from the lowest eigenvector $\mathbf q_1$ by $\varepsilon\mathbf q_2$, show that $R(\mathbf x)-\lambda_1=\varepsilon^2(\lambda_2-\lambda_1)/(1+\varepsilon^2)$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $R(1,0)=2$, $R(1,1)=\tfrac{6}{2}=3$. The eigenvalues are 1 and 3: both values lie in $[1,3]$, and $(1,1)$ is the top eigenvector.
2. $\tfrac12(\mathbf x-\mathbf x^*)^{\mathsf T}\mathbf A(\mathbf x-\mathbf x^*)=\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf A\mathbf x^*+\tfrac12\mathbf x^{*\mathsf T}\mathbf A\mathbf x^*=\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b+\tfrac12\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b=P(\mathbf x)-P(\mathbf x^*)$.
3. $a_{ii}=R(\mathbf e_i)$.
4. A single trial vector gives $R(\mathbf x)\ge\lambda_1=2-\sqrt2$.
5. $R=\dfrac{\lambda_1+\varepsilon^2\lambda_2}{1+\varepsilon^2}$, so $R-\lambda_1=\dfrac{\varepsilon^2(\lambda_2-\lambda_1)}{1+\varepsilon^2}$.

</details>

## Summary

- $\mathbf A$ positive definite: $\mathbf A\mathbf x=\mathbf b\iff$ minimise $P=\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b$; $P_{\min}=-\tfrac12\mathbf b^{\mathsf T}\mathbf A^{-1}\mathbf b$.
- $R(\mathbf x)=\mathbf x^{\mathsf T}\mathbf A\mathbf x/\mathbf x^{\mathsf T}\mathbf x\in[\lambda_1,\lambda_n]$; stationary exactly at eigenvectors; error quadratic.
- Rayleigh–Ritz: $(\mathbf V^{\mathsf T}\mathbf A\mathbf V)\mathbf y=\theta(\mathbf V^{\mathsf T}\mathbf V)\mathbf y$; Ritz values are upper bounds and interlace.
- Quantum chemistry: linear variation method, MacDonald's theorem, Davidson.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 6.4, pp. 376-383 (minimising $P(\mathbf x)=\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b$, least squares as a minimum, the Rayleigh quotient and its bounds, minimax and the Rayleigh–Ritz principle with interlacing).

The examples, the figure, the Ritz calculations and the quantum-chemistry connections are this note's own. All numbers come from `Claude outputs/part0_strang_ch2.py` (section L), which also draws the figure.
