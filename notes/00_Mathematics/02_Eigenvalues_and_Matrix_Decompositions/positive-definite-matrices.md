---
id: positive-definite-matrices
title: Positive definite matrices
summary: A real symmetric matrix is positive definite when xᵀAx > 0 for every x ≠ 0. Five equivalent tests: all eigenvalues positive, all pivots positive, all leading minors positive, A = RᵀR with independent columns (Cholesky when R is triangular), and positive energy xᵀAx. For 2×2 the test is a > 0 and ac − b² > 0. Geometrically xᵀAx is a bowl and xᵀAx = 1 an ellipse whose axes lie along the eigenvectors, with half-lengths 1/√λ. Indefinite matrices give saddles, semidefinite ones valleys. In calculus the Hessian decides minima, maxima and saddle points. In chemistry the overlap matrix is positive definite, and a stationary geometry is a minimum when the Hessian is positive definite and a transition state when it has exactly one negative eigenvalue.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, positive-definite, positive-semidefinite, quadratic-form, cholesky, pivots, leading-minors, hessian, saddle-point, ellipse, transition-state, strang]
prerequisites: [matrix-eigenvalue-problem, lu-factorization-and-row-exchanges, determinant-formulas-cofactors-and-cramers-rule]
related: [congruence-law-of-inertia-and-generalized-eigenproblem, minimum-principles-and-the-rayleigh-quotient, cholesky-and-generalized-eigenproblem, projections-and-projection-matrices, graphs-and-networks, spectral-decomposition-and-normal-operators, analytic-gradients-and-force-constants, basis-orthogonalization]
key: tests
order: 80
date: 2026-12-11
---

## Introduction

Some matrices behave like positive numbers. Their quadratic expression $\mathbf x^{\mathsf T}\mathbf A\mathbf x$ is positive in every direction, much as $ax^2$ is positive for $a>0$. These **positive definite** matrices are the best-behaved matrices in applied mathematics. They have positive eigenvalues, positive pivots and a square root, they can be factored stably without row exchanges, and they describe energies, overlaps, metrics and stable minima.

**Why it matters in chemistry.** The overlap matrix $\mathbf S$ of any linearly independent basis is positive definite, so $\mathbf S^{-1/2}$ and the Cholesky factor of $\mathbf S$ exist. At a stationary point of a potential-energy surface, the **Hessian** (matrix of second derivatives) is positive definite at a minimum and has exactly one negative eigenvalue at a transition state. Second-order SCF and orbital-optimization methods check the orbital Hessian in the same way for stability.

**The familiar picture.** At the bottom of a bowl, the height rises in every direction you walk. At a mountain pass it rises along the ridge and falls toward the valleys: a saddle. Along the floor of a flat trough it stays the same in one direction. These three shapes are the positive definite, indefinite and semidefinite cases.

**How this note gets there.** It starts with the $2\times2$ case and the minimum of a function of two variables, proves that five tests are equivalent, gives the ellipse picture, treats semidefinite and indefinite matrices, and ends with the Hessian in chemistry.

## The $2\times2$ case: when is $ax^2+2bxy+cy^2$ positive?

For $\mathbf A=\begin{bmatrix}a&b\\b&c\end{bmatrix}$, the **energy** or quadratic form is $\mathbf x^{\mathsf T}\mathbf A\mathbf x=ax^2+2bxy+cy^2$. Completing the square (this is elimination):

$$
ax^2+2bxy+cy^2=a\Bigl(x+\frac bay\Bigr)^2+\frac{ac-b^2}a\,y^2 .
$$

The coefficients outside the squares are the **pivots** $a$ and $(ac-b^2)/a$. Both are positive exactly when

$$
a>0\qquad\text{and}\qquad ac-b^2>0 .
$$

!!! example "Three $2\times2$ matrices"

    | matrix | $a$ | $ac-b^2$ | pivots | eigenvalues | type |
    |---|---|---|---|---|---|
    | $\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$ | 2 | 3 | $2,\ \tfrac32$ | 3, 1 | positive definite |
    | $\begin{bmatrix}1&2\\2&1\end{bmatrix}$ | 1 | $-3$ | $1,\ -3$ | 3, $-1$ | indefinite |
    | $\begin{bmatrix}1&1\\1&1\end{bmatrix}$ | 1 | 0 | $1,\ 0$ | 2, 0 | semidefinite |

    For the first, $2x^2-2xy+2y^2=2(x-\tfrac12y)^2+\tfrac32y^2$, which is also $x^2+(x-y)^2+y^2$: a sum of squares, positive unless $x=y=0$.

![Contour lines of xᵀAx for three 2 by 2 matrices. Left: [2 −1; −1 2] gives closed ellipses around a minimum (a bowl). Middle: [1 2; 2 1] gives hyperbolas, with positive values in one pair of opposite sectors and negative in the other, separated by two zero lines (a saddle). Right: [1 1; 1 1] gives parallel lines, zero along x + y = 0 (a valley).](quadratic-forms-three-cases.png)

**Minima of functions.** Near a stationary point (where the first derivatives vanish), a smooth $F(x,y)$ is approximately $F_0+\tfrac12\mathbf x^{\mathsf T}\mathbf H\mathbf x$, with $\mathbf H$ the **Hessian**, the matrix of second derivatives $\begin{bmatrix}F_{xx}&F_{xy}\\F_{xy}&F_{yy}\end{bmatrix}$. So the point is a minimum when $\mathbf H$ is positive definite, a maximum when $-\mathbf H$ is, and a saddle when $\mathbf H$ is indefinite. For $F=x^2+xy+y^2-3x$, the stationary point is $(2,-1)$ and $\mathbf H=\begin{bmatrix}2&1\\1&2\end{bmatrix}$ (pivots $2$, $\tfrac32$): a minimum, $F=-3$. For $F=2x^2+4xy+y^2$, $\mathbf H=\begin{bmatrix}4&4\\4&2\end{bmatrix}$ has $\det=-8<0$: the origin is a saddle.

## The five tests

**Theorem.** For a real symmetric $n\times n$ matrix $\mathbf A$, the following are equivalent; each defines **positive definite**:

1. $\mathbf x^{\mathsf T}\mathbf A\mathbf x>0$ for every nonzero $\mathbf x$ (positive energy);
2. all eigenvalues are positive;
3. all leading principal minors $\det\mathbf A_1,\det\mathbf A_2,\dots,\det\mathbf A_n$ (upper-left $k\times k$ corners) are positive;
4. all pivots, without row exchanges, are positive;
5. $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ for some matrix $\mathbf R$ with independent columns.

$$
\mathbf x^{\mathsf T}\mathbf A\mathbf x>0\iff\lambda_i>0\iff\det\mathbf A_k>0\iff d_k>0\iff\mathbf A=\mathbf R^{\mathsf T}\mathbf R .
\label{tests}
$$

**Proofs of the links.**

- **1 ⇒ 2.** If $\mathbf A\mathbf x=\lambda\mathbf x$, then $0<\mathbf x^{\mathsf T}\mathbf A\mathbf x=\lambda\|\mathbf x\|^2$, so $\lambda>0$.
- **2 ⇒ 1.** Write $\mathbf A=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ ([[matrix-eigenvalue-problem]]) and $\mathbf y=\mathbf Q^{\mathsf T}\mathbf x\ne\mathbf 0$. Then $\mathbf x^{\mathsf T}\mathbf A\mathbf x=\sum\lambda_iy_i^2>0$.
- **1 ⇒ 3.** Each corner $\mathbf A_k$ is itself positive definite (use vectors whose last $n-k$ components are zero), so its eigenvalues are positive, and its determinant, their product, is positive.
- **3 ⇔ 4.** The pivots are ratios of leading minors, $d_k=\det\mathbf A_k/\det\mathbf A_{k-1}$ ([[determinant-formulas-cofactors-and-cramers-rule]]).
- **4 ⇒ 1.** Positive pivots give $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ with $\mathbf D>0$, and $\mathbf x^{\mathsf T}\mathbf A\mathbf x=\sum d_k(\mathbf L^{\mathsf T}\mathbf x)_k^2>0$: a sum of squares, as in completing the square.
- **5 ⇔ 1.** $\mathbf x^{\mathsf T}\mathbf R^{\mathsf T}\mathbf R\mathbf x=\|\mathbf R\mathbf x\|^2$, positive when $\mathbf R\mathbf x\ne\mathbf 0$, which independent columns guarantee. Conversely $\mathbf R=\sqrt{\mathbf D}\mathbf L^{\mathsf T}$ (Cholesky) or $\mathbf R=\mathbf Q\sqrt{\boldsymbol\Lambda}\mathbf Q^{\mathsf T}$ (the symmetric square root) work.

!!! example "All five tests on $\mathbf K_3$"

    $\mathbf K_3=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$: eigenvalues $2-\sqrt2,\,2,\,2+\sqrt2$ (all positive); leading minors $2,3,4$; pivots $2,\tfrac32,\tfrac43$; Cholesky factor
    $$
    \mathbf K_3=\mathbf L\mathbf L^{\mathsf T},\qquad\mathbf L=\begin{bmatrix}\sqrt2&0&0\\-\tfrac{1}{\sqrt2}&\sqrt{\tfrac32}&0\\0&-\sqrt{\tfrac23}&\tfrac2{\sqrt3}\end{bmatrix};
    $$
    and energy $\mathbf x^{\mathsf T}\mathbf K_3\mathbf x=x_1^2+(x_1-x_2)^2+(x_2-x_3)^2+x_3^2$. Writing $\mathbf K=\mathbf A^{\mathsf T}\mathbf A$ with $\mathbf A$ a difference matrix explains all of this at once ([[graphs-and-networks]]).

**$\mathbf A^{\mathsf T}\mathbf A$ is always positive semidefinite**, and positive definite exactly when $\mathbf A$ has independent columns ([[projections-and-projection-matrices]]). Gram and overlap matrices are of this form, which is why $\mathbf S$ is positive definite for an independent basis.

In practice the cheapest test is test 4: attempt a Cholesky factorization ([[cholesky-and-generalized-eigenproblem]]). It succeeds, with positive square roots throughout, exactly when the matrix is positive definite.

## The ellipse picture

For positive definite $\mathbf A=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$, the set $\mathbf x^{\mathsf T}\mathbf A\mathbf x=1$ is $\sum\lambda_iy_i^2=1$ in the rotated coordinates $\mathbf y=\mathbf Q^{\mathsf T}\mathbf x$: an **ellipse** (ellipsoid in $n$ dimensions) whose **axes point along the eigenvectors** with **half-lengths $1/\sqrt{\lambda_i}$**. For $\begin{bmatrix}5&4\\4&5\end{bmatrix}$ (eigenvalues 9 on $(1,1)$ and 1 on $(1,-1)$), the ellipse $5x^2+8xy+5y^2=1$ has half-axis $\tfrac13$ along $(1,1)$ and $1$ along $(1,-1)$. Large eigenvalues mean steep directions and short axes.

## Semidefinite and indefinite

- **Positive semidefinite**: $\mathbf x^{\mathsf T}\mathbf A\mathbf x\ge0$; equivalently all $\lambda_i\ge0$, or $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ with $\mathbf R$ possibly dependent. The zero eigenvalues give flat directions. Example: $\begin{bmatrix}2&-1&-1\\-1&2&-1\\-1&-1&2\end{bmatrix}$, eigenvalues $3,3,0$ (the graph Laplacian of a triangle, flat along $(1,1,1)$). Density matrices and covariance matrices are semidefinite. (For semidefiniteness, checking only the leading minors is not enough; all principal minors must be $\ge0$.)
- **Negative definite**: $-\mathbf A$ is positive definite.
- **Indefinite**: both signs occur; some eigenvalues positive, some negative; a saddle.

## Stationary points in chemistry

On a potential-energy surface, at a geometry where the gradient vanishes, the eigenvalues of the (mass-weighted) Hessian classify the point:

- all positive (after removing translations and rotations, which give zeros): a **minimum**, and the eigenvalues give the harmonic vibrational frequencies;
- exactly one negative: a **first-order saddle point**, a transition state, whose negative-eigenvalue eigenvector is the reaction coordinate;
- more negative eigenvalues: higher-order saddles.

For example, a $2\times2$ model Hessian $\begin{bmatrix}0.5&0.1\\0.1&-0.2\end{bmatrix}$ (arbitrary units) has eigenvalues $0.514$ and $-0.214$: one positive, one negative, the signature of a transition state. Counting the negative eigenvalues without diagonalizing, by counting negative pivots, is the law of inertia ([[congruence-law-of-inertia-and-generalized-eigenproblem]]). Analytic Hessians are in [[analytic-gradients-and-force-constants]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Checking only positive entries or a positive diagonal.** $\begin{bmatrix}1&2\\2&1\end{bmatrix}$ has positive entries but is indefinite.
    - **Applying the tests to non-symmetric matrices.** Positive definiteness is defined for symmetric (or Hermitian) matrices; symmetrise first, since $\mathbf x^{\mathsf T}\mathbf A\mathbf x=\mathbf x^{\mathsf T}\tfrac12(\mathbf A+\mathbf A^{\mathsf T})\mathbf x$.
    - **Using leading minors to test semidefiniteness.** $\begin{bmatrix}0&0\\0&-1\end{bmatrix}$ has leading minors $0,0$ but is not semidefinite.
    - **Confusing positive pivots with pivots after row exchanges.** The tests use elimination without row exchanges.

## Where it leads

Congruence $\mathbf C^{\mathsf T}\mathbf A\mathbf C$ keeps the signs of the eigenvalues (law of inertia) and handles $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ with positive definite $\mathbf M$ ([[congruence-law-of-inertia-and-generalized-eigenproblem]]). Minimising $\tfrac12\mathbf x^{\mathsf T}\mathbf A\mathbf x-\mathbf x^{\mathsf T}\mathbf b$ and the Rayleigh quotient are [[minimum-principles-and-the-rayleigh-quotient]].

## Check yourself

1. For which $b$ is $\begin{bmatrix}1&b\\b&9\end{bmatrix}$ positive definite? For which $c$ is $\begin{bmatrix}2&4\\4&c\end{bmatrix}$?
2. Find the pivots and eigenvalues of $\begin{bmatrix}3&3\\3&5\end{bmatrix}$ and write $\mathbf x^{\mathsf T}\mathbf A\mathbf x$ as a sum of squares.
3. Is $F(x,y)=2x^2+4xy+y^2$ minimal at the origin?
4. Show that the $3\times3$ matrix with 2 on the diagonal and $-1$ off it is only semidefinite, and find its flat direction.
5. Find the axes of the ellipse $5x^2+8xy+5y^2=1$.
6. If $\mathbf A$ and $\mathbf B$ are positive definite, show that $\mathbf A+\mathbf B$ is too.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $9-b^2>0$: $-3<b<3$. $2c-16>0$: $c>8$.
2. Pivots $3$ and $5-3=2$; eigenvalues $4\pm\sqrt{10}\approx7.16,\,0.84$. $3x^2+6xy+5y^2=3(x+y)^2+2y^2$.
3. No: the Hessian $\begin{bmatrix}4&4\\4&2\end{bmatrix}$ has determinant $-8$, so the origin is a saddle.
4. Eigenvalues $3,3,0$; determinant 0; $(1,1,1)$ gives $\mathbf x^{\mathsf T}\mathbf A\mathbf x=0$.
5. Half-axis $\tfrac13$ along $(1,1)$ and $1$ along $(1,-1)$ (eigenvalues 9 and 1).
6. $\mathbf x^{\mathsf T}(\mathbf A+\mathbf B)\mathbf x=\mathbf x^{\mathsf T}\mathbf A\mathbf x+\mathbf x^{\mathsf T}\mathbf B\mathbf x>0$.

</details>

## Summary

- Positive definite: $\mathbf x^{\mathsf T}\mathbf A\mathbf x>0$ for $\mathbf x\ne\mathbf 0$; equivalently positive eigenvalues, pivots, leading minors, or $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ with independent columns.
- $2\times2$: $a>0$ and $ac-b^2>0$.
- $\mathbf x^{\mathsf T}\mathbf A\mathbf x=1$ is an ellipsoid with axes along eigenvectors, half-lengths $1/\sqrt\lambda$.
- Semidefinite: $\lambda\ge0$ (flat directions); indefinite: mixed signs (saddle).
- Hessian at a stationary point: positive definite = minimum, one negative eigenvalue = transition state.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 6.1, pp. 345-351 (minima, maxima and saddle points, the $2\times2$ test, the Hessian, completing the square), and Sec. 6.2, pp. 352-366 (the tests for positive definiteness and their proofs, $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$, semidefinite matrices, ellipsoids); Problems 6.1.1, 6.1.5, 6.2.5 and 6.2.26 are the models for exercises 3, 1, 6 and 5.

The examples, the figure and the chemistry section are this note's own; the model Hessian is illustrative, not a computed molecule. All numbers come from `Claude outputs/part0_strang_ch2.py` (section H), which also draws the figure.
