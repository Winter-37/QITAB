---
id: congruence-law-of-inertia-and-generalized-eigenproblem
title: Congruence, the law of inertia and the generalized eigenproblem
summary: A congruence CᵀAC (C invertible) keeps a matrix symmetric but changes its eigenvalues. Sylvester's law of inertia says it keeps their signs: the numbers of positive, negative and zero eigenvalues are unchanged. Since A = LDLᵀ is a congruence, the signs of the pivots equal the signs of the eigenvalues. This counts eigenvalues below any shift σ from the pivots of A − σI (spectrum slicing). The generalized eigenproblem Ax = λMx with M positive definite reduces through a Cholesky factor M = LLᵀ to an ordinary symmetric problem. It has real eigenvalues and M-orthogonal eigenvectors, which diagonalize A and M simultaneously (XᵀMX = I, XᵀAX = Λ). Examples: two masses on springs, Hückel theory with overlap, and the Roothaan equations FC = SCε.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, congruence, sylvester-law-of-inertia, inertia, spectrum-slicing, generalized-eigenproblem, cholesky, simultaneous-diagonalization, roothaan-equations, overlap-matrix, normal-modes, strang]
prerequisites: [positive-definite-matrices, matrix-eigenvalue-problem]
related: [cholesky-and-generalized-eigenproblem, bisection-and-inverse-iteration, rhf, huckel-molecular-orbital-theory, basis-orthogonalization, change-of-basis, minimum-principles-and-the-rayleigh-quotient]
key: generalized
order: 90
date: 2026-12-11
---

## Introduction

Two kinds of basis change act on matrices. For a **transformation**, the new matrix is $\mathbf M^{-1}\mathbf A\mathbf M$ (similarity, [[change-of-basis]]), which keeps the eigenvalues. For a **quadratic form** or energy $\mathbf x^{\mathsf T}\mathbf A\mathbf x$, substituting $\mathbf x=\mathbf C\mathbf y$ gives $\mathbf y^{\mathsf T}(\mathbf C^{\mathsf T}\mathbf A\mathbf C)\mathbf y$: a **congruence**, which keeps symmetry but changes the eigenvalues. Something survives anyway: their signs. That fact, Sylvester's law of inertia, explains why pivots and eigenvalues have the same signs. The same tool also turns the generalized eigenproblem $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ into an ordinary one.

**Why it matters in chemistry.** Molecular-orbital theory in an atomic-orbital basis is a generalized eigenproblem: the Roothaan equations $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ have the overlap matrix $\mathbf S$ where an ordinary problem has $\mathbf I$. Vibrational analysis is another: masses appear as $\mathbf M$ in $\mathbf K\mathbf x=\omega^2\mathbf M\mathbf x$. And counting how many eigenvalues lie below an energy, without computing them, is the inertia count.

**The familiar picture.** Stretch a rubber sheet with a saddle drawn on it. The saddle changes shape, but it stays a saddle: up in two opposite directions, down in the other two. A bowl stays a bowl. Stretching (congruence) changes the steepness, not the kind of surface.

**How this note gets there.** It defines congruence, states and illustrates the law of inertia, derives "signs of pivots = signs of eigenvalues" and spectrum slicing, then solves $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ by Cholesky reduction with two worked examples, and ends with simultaneous diagonalization and the Roothaan equations.

## Congruence and the law of inertia

$\mathbf B=\mathbf C^{\mathsf T}\mathbf A\mathbf C$ with $\mathbf C$ invertible is **congruent** to $\mathbf A$. If $\mathbf A$ is symmetric, so is $\mathbf B$. When $\mathbf C$ is orthogonal, $\mathbf C^{\mathsf T}=\mathbf C^{-1}$ and congruence is also similarity; otherwise the eigenvalues change.

**Sylvester's law of inertia.** Congruent symmetric matrices have the same numbers of positive, negative and zero eigenvalues (the same **inertia**).

*Why.* Zero eigenvalues: $\mathbf C$ is invertible, so $\mathbf B$ and $\mathbf A$ have the same rank. For the signs, move $\mathbf C$ continuously to an orthogonal matrix without passing through a singular matrix (for instance $\mathbf C=\mathbf Q\mathbf R$ and shrink $\mathbf R$ toward $\mathbf I$ along $t\mathbf Q+(1-t)\mathbf Q\mathbf R$). Along the way the eigenvalues move continuously, and none can cross zero because the matrix stays invertible (if $\mathbf A$ is). At the end, congruence by an orthogonal matrix keeps the eigenvalues exactly.

!!! example "A saddle stays a saddle"

    $\mathbf A=\begin{bmatrix}1&2\\2&1\end{bmatrix}$ has eigenvalues $3,-1$. With $\mathbf C=\begin{bmatrix}1&1\\0&2\end{bmatrix}$,
    $$
    \mathbf C^{\mathsf T}\mathbf A\mathbf C=\begin{bmatrix}1&5\\5&13\end{bmatrix},\qquad\lambda\approx14.81,\ -0.81:
    $$
    different eigenvalues, the same signs: one positive, one negative.

## Signs of pivots = signs of eigenvalues

Elimination on a symmetric matrix without row exchanges gives $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ ([[inverses-and-transposes]]). That is a congruence between $\mathbf A$ and $\mathbf D$, and the eigenvalues of $\mathbf D$ are the pivots. So:

$$
\text{for symmetric }\mathbf A,\ \text{the number of negative pivots equals the number of negative eigenvalues.}
$$

For $\begin{bmatrix}1&2\\2&1\end{bmatrix}=\begin{bmatrix}1&0\\2&1\end{bmatrix}\begin{bmatrix}1&0\\0&-3\end{bmatrix}\begin{bmatrix}1&2\\0&1\end{bmatrix}$: pivots $1,-3$; eigenvalues $3,-1$. The pivots and the eigenvalues are different numbers, but their signs match. (The positive definite case, all pivots positive, is test 4 of [[positive-definite-matrices]].)

**Spectrum slicing.** Apply this to $\mathbf A-\sigma\mathbf I$, whose eigenvalues are $\lambda_i-\sigma$: **the number of negative pivots of $\mathbf A-\sigma\mathbf I$ is the number of eigenvalues of $\mathbf A$ below $\sigma$.** For $\mathbf K_3$ (eigenvalues $0.586,\ 2,\ 3.414$):

| shift $\sigma$ | pivots of $\mathbf K_3-\sigma\mathbf I$ | negative pivots | eigenvalues below $\sigma$ |
|---|---|---|---|
| $\tfrac12$ | $\tfrac32,\ \tfrac56,\ \tfrac3{10}$ | 0 | 0 |
| $\tfrac32$ | $\tfrac12,\ -\tfrac32,\ \tfrac76$ | 1 | 1 |
| $\tfrac52$ | $-\tfrac12,\ \tfrac32,\ -\tfrac76$ | 2 | 2 |
| $\tfrac72$ | $-\tfrac32,\ -\tfrac56,\ -\tfrac3{10}$ | 3 | 3 |

Bisection on $\sigma$ then locates any eigenvalue to any accuracy, using only elimination. This is how bisection eigensolvers find all eigenvalues in an energy window ([[bisection-and-inverse-iteration]]), and it tells a quantum chemist how many states lie below a given energy without diagonalizing.

## The generalized eigenproblem $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$

Let $\mathbf A$ be symmetric and $\mathbf M$ symmetric **positive definite**. Seek $\lambda$ and $\mathbf x\ne\mathbf 0$ with

$$
\mathbf A\mathbf x=\lambda\mathbf M\mathbf x,\qquad\det(\mathbf A-\lambda\mathbf M)=0 .
\label{generalized}
$$

$\mathbf M^{-1}\mathbf A$ has the right eigenvalues but is not symmetric, which wastes the structure. Instead factor $\mathbf M=\mathbf L\mathbf L^{\mathsf T}$ (Cholesky) and put $\mathbf y=\mathbf L^{\mathsf T}\mathbf x$:

$$
\mathbf A\mathbf x=\lambda\mathbf L\mathbf L^{\mathsf T}\mathbf x\quad\Longleftrightarrow\quad\underbrace{\mathbf L^{-1}\mathbf A\mathbf L^{-\mathsf T}}_{\tilde{\mathbf A}}\,\mathbf y=\lambda\,\mathbf y .
$$

$\tilde{\mathbf A}$ is symmetric (congruent to $\mathbf A$), so:

- the eigenvalues $\lambda$ are **real**, with the same signs as those of $\mathbf A$ (law of inertia);
- the eigenvectors $\mathbf y_i$ are orthonormal, so the $\mathbf x_i=\mathbf L^{-\mathsf T}\mathbf y_i$ are **$\mathbf M$-orthonormal**: $\mathbf x_i^{\mathsf T}\mathbf M\mathbf x_j=\delta_{ij}$, not orthogonal in the ordinary sense.

**Simultaneous diagonalization.** With the $\mathbf x_i$ as columns of $\mathbf X$:

$$
\mathbf X^{\mathsf T}\mathbf M\mathbf X=\mathbf I,\qquad\mathbf X^{\mathsf T}\mathbf A\mathbf X=\boldsymbol\Lambda .
$$

One congruence turns $\mathbf M$ into the identity and $\mathbf A$ into a diagonal matrix at the same time. (Two symmetric matrices cannot in general be diagonalized together by a *similarity* unless they commute; by *congruence* they can, as long as one is positive definite.)

!!! example "Two masses on three springs"

    Unit springs and masses $m_1=1$, $m_2=2$: stiffness $\mathbf K=\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$, mass matrix $\mathbf M=\begin{bmatrix}1&0\\0&2\end{bmatrix}$. The normal-mode frequencies solve $\mathbf K\mathbf x=\omega^2\mathbf M\mathbf x$:
    $$
    \det(\mathbf K-\lambda\mathbf M)=2\lambda^2-6\lambda+3=0,\qquad\lambda=\omega^2=\tfrac{3\mp\sqrt3}{2}=0.634,\ 2.366 .
    $$
    The eigenvectors satisfy $\mathbf X^{\mathsf T}\mathbf M\mathbf X=\mathbf I$ and $\mathbf X^{\mathsf T}\mathbf K\mathbf X=\operatorname{diag}(0.634,2.366)$ (checked with `scipy.linalg.eigh(K, M)`). Note that $\mathbf M^{-1}\mathbf K=\begin{bmatrix}2&-1\\-\tfrac12&1\end{bmatrix}$ is not symmetric. Mass-weighted coordinates in vibrational analysis are exactly the substitution $\mathbf y=\mathbf M^{1/2}\mathbf x$.

!!! example "Hückel theory with overlap"

    For two identical orbitals with Coulomb integral $\alpha$, resonance integral $\beta$ and overlap $s$, the secular equation $\det\begin{bmatrix}\alpha-E&\beta-Es\\\beta-Es&\alpha-E\end{bmatrix}=0$ gives
    $$
    E_\pm=\frac{\alpha\pm\beta}{1\pm s}.
    $$
    With the model numbers $\mathbf F=\begin{bmatrix}-1&-\tfrac34\\-\tfrac34&-1\end{bmatrix}$ and $\mathbf S=\begin{bmatrix}1&\tfrac12\\\tfrac12&1\end{bmatrix}$ ([[change-of-basis]]), $\det(\mathbf F-E\mathbf S)=\tfrac1{16}(6E+7)(2E+1)$, so $E=-\tfrac76$ and $-\tfrac12$. The Cholesky route gives $\mathbf L=\begin{bmatrix}1&0\\\tfrac12&\tfrac{\sqrt3}2\end{bmatrix}$ and $\mathbf L^{-1}\mathbf F\mathbf L^{-\mathsf T}=\begin{bmatrix}-1&-\tfrac{\sqrt3}6\\-\tfrac{\sqrt3}6&-\tfrac23\end{bmatrix}$, an ordinary symmetric matrix with the same eigenvalues. The overlap pushes the antibonding level up more than it pulls the bonding level down.

## The Roothaan equations

In an atomic-orbital basis with overlap $\mathbf S$, Hartree–Fock reads $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ ([[rhf]]): a generalized eigenproblem, solved by exactly this reduction. Codes use either the Cholesky factor of $\mathbf S$ or $\mathbf X=\mathbf S^{-1/2}$ (or a canonical $\mathbf X$ that drops near-dependent combinations, [[basis-orthogonalization]]) to form $\mathbf X^{\mathsf T}\mathbf F\mathbf X$, diagonalize it, and transform back, $\mathbf C=\mathbf X\mathbf C'$. The condition $\mathbf C^{\mathsf T}\mathbf S\mathbf C=\mathbf I$ is the $\mathbf M$-orthonormality above. The numerical details are in [[cholesky-and-generalized-eigenproblem]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Expecting congruence to preserve eigenvalues.** Only their signs survive (unless $\mathbf C$ is orthogonal).
    - **Solving $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ through $\mathbf M^{-1}\mathbf A$.** It loses symmetry; use Cholesky or $\mathbf M^{-1/2}$.
    - **Normalising generalized eigenvectors with $\mathbf x^{\mathsf T}\mathbf x=1$.** The natural normalisation is $\mathbf x^{\mathsf T}\mathbf M\mathbf x=1$.
    - **Applying the law of inertia to row-exchanged pivots** or to non-symmetric matrices.
    - **Forgetting that $\mathbf M$ must be positive definite.** With an indefinite $\mathbf M$, eigenvalues can be complex.

## Where it leads

The Rayleigh quotient for the generalized problem, $\mathbf x^{\mathsf T}\mathbf A\mathbf x/\mathbf x^{\mathsf T}\mathbf M\mathbf x$, gives the variational method in a non-orthogonal basis ([[minimum-principles-and-the-rayleigh-quotient]]). Numerical Cholesky reduction and its pitfalls are [[cholesky-and-generalized-eigenproblem]].

## Check yourself

1. What is the inertia of $\begin{bmatrix}0&1\\1&0\end{bmatrix}$? Find a congruence that turns it into $\operatorname{diag}(1,-1)$.
2. Find the pivots of $\begin{bmatrix}1&3&0\\3&8&7\\0&7&6\end{bmatrix}$ and deduce how many eigenvalues are negative.
3. Using pivots of $\mathbf K_3-\sigma\mathbf I$, show that exactly one eigenvalue of $\mathbf K_3$ lies between 1.5 and 2.5.
4. Derive $E_\pm=(\alpha\pm\beta)/(1\pm s)$ from the $2\times2$ secular determinant.
5. Show that $\mathbf M$-orthogonality, $\mathbf x_i^{\mathsf T}\mathbf M\mathbf x_j=0$, follows from $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ for distinct eigenvalues (mimic the Hermitian proof).

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Eigenvalues $\pm1$: inertia (1 positive, 1 negative). With $\mathbf C=\tfrac1{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}$ (orthogonal), $\mathbf C^{\mathsf T}\mathbf A\mathbf C=\operatorname{diag}(1,-1)$.
2. Pivots $1,\,-1,\,55$: one negative pivot, so one negative eigenvalue (the eigenvalues are about $-1.70,\,2.24,\,14.46$).
3. One negative pivot at $\sigma=\tfrac32$ and two at $\sigma=\tfrac52$: exactly one eigenvalue (2) lies in between.
4. $(\alpha-E)^2=(\beta-Es)^2$, so $\alpha-E=\pm(\beta-Es)$, giving $E=(\alpha\mp\beta)/(1\mp s)$.
5. $\mathbf x_j^{\mathsf T}\mathbf A\mathbf x_i=\lambda_i\mathbf x_j^{\mathsf T}\mathbf M\mathbf x_i$ and, by symmetry, also $=\lambda_j\mathbf x_j^{\mathsf T}\mathbf M\mathbf x_i$. Subtract: $(\lambda_i-\lambda_j)\mathbf x_j^{\mathsf T}\mathbf M\mathbf x_i=0$.

</details>

## Summary

- Congruence $\mathbf C^{\mathsf T}\mathbf A\mathbf C$ keeps symmetry and the inertia (numbers of $+$, $-$, $0$ eigenvalues).
- $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$: signs of pivots = signs of eigenvalues; pivots of $\mathbf A-\sigma\mathbf I$ count eigenvalues below $\sigma$.
- $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ with $\mathbf M>0$: reduce by $\mathbf M=\mathbf L\mathbf L^{\mathsf T}$ to $\mathbf L^{-1}\mathbf A\mathbf L^{-\mathsf T}$; real $\lambda$, $\mathbf M$-orthonormal $\mathbf x$.
- $\mathbf X^{\mathsf T}\mathbf M\mathbf X=\mathbf I$, $\mathbf X^{\mathsf T}\mathbf A\mathbf X=\boldsymbol\Lambda$: Roothaan $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$, normal modes $\mathbf K\mathbf x=\omega^2\mathbf M\mathbf x$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 6.2, pp. 352-366 (congruence and the law of inertia, signs of pivots and eigenvalues, the generalized eigenvalue problem $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$, simultaneous diagonalization, the two-mass example).

The spectrum-slicing table, the Hückel-with-overlap example and the Roothaan connection are this note's own; the $\mathbf F$ and $\mathbf S$ numbers are illustrative. All numbers come from `Claude outputs/part0_strang_ch2.py` (section I).
