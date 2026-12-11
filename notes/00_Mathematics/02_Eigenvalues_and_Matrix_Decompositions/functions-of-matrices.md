---
id: functions-of-matrices
title: Functions of Hermitian matrices
summary: Define f(A) by its power series; for Hermitian A, diagonalize, apply f to the eigenvalues, and transform back, f(A) = U f(a) U†; for any diagonalizable A the same recipe reads f(A) = S f(Λ) S⁻¹. Square roots, inverses, determinant and trace from eigenvalues, det e^A = e^(tr A), the resolvent (Green's function), the overlap matrix S^(−1/2), and why e^(A+B) ≠ e^A e^B unless A and B commute.
status: in-progress
kind: derivation
level: introductory
tags: [basics, linear-algebra, matrix-functions, matrix-exponential, matrix-square-root, resolvent, symmetric-orthogonalization, strang]
prerequisites: [matrix-eigenvalue-problem, diagonalization-and-powers-of-a-matrix]
related: [unitary-matrices-exponential-logarithm, change-of-basis, baker-campbell-hausdorff, spectral-decomposition-and-normal-operators, similarity-and-the-jordan-form, linear-systems-of-odes-and-the-matrix-exponential, basis-orthogonalization]
key: function-recipe
order: 50
date: 2026-12-11
---

## Introduction

Quantum mechanics constantly needs functions of operators: the time-evolution operator $e^{-iHt/\hbar}$, the inverse square root of an overlap matrix to orthogonalize orbitals, the inverse $(E-H)^{-1}$ that defines a Green's function. What does it mean to take the exponential or the square root of a matrix?

**The idea.** For a function with a power series, such as $e^x=1+x+x^2/2+\cdots$, replace $x$ by the matrix: powers of a matrix are well defined. In practice there is a much easier route. In the basis of its eigenvectors a Hermitian matrix is diagonal, and a function of a diagonal matrix simply acts on each diagonal entry. So diagonalize, apply the function to the eigenvalues, and transform back: $f(\mathbf A)=\mathbf Uf(\mathbf a)\mathbf U^\dagger$.

**How this note gets there.** It defines $f(\mathbf A)$ by its series, evaluates it by diagonalization, and draws the consequences: square roots, inverses, the determinant and trace from the eigenvalues, and the resolvent. It then extends the recipe to any diagonalizable matrix, computes some exponentials, and shows where the familiar rules for numbers fail.

## Definition

For a Hermitian matrix $\mathbf A$, a function $f(\mathbf A)$ is defined through the Taylor series of $f$:

$$
f(\mathbf A) = \sum_{n=0}^{\infty} c_n\mathbf A^n,
\qquad\text{e.g.}\quad
e^{\mathbf A} = \mathbf 1 + \mathbf A + \tfrac{1}{2!}\mathbf A^2 + \cdots
$$

The square root is the matrix $\mathbf A^{1/2}$ with $\mathbf A^{1/2}\mathbf A^{1/2} = \mathbf A$.

## Evaluation by diagonalization

For a diagonal matrix $\mathbf a = \operatorname{diag}(a_1,\dots,a_N)$, powers act element by element, so $f(\mathbf a) = \operatorname{diag}(f(a_1),\dots,f(a_N))$.

For a general Hermitian $\mathbf A$, diagonalize: $\mathbf U^\dagger\mathbf{AU} = \mathbf a$, i.e. $\mathbf A = \mathbf{UaU}^\dagger$ (see [[matrix-eigenvalue-problem]]). Because $\mathbf U^\dagger\mathbf U = \mathbf 1$, the inner factors cancel in powers:

$$
\mathbf A^n = \mathbf{UaU}^\dagger\,\mathbf{UaU}^\dagger\cdots = \mathbf U\mathbf a^n\mathbf U^\dagger ,
$$

so

$$
f(\mathbf A) = \mathbf U\Big(\sum_n c_n\mathbf a^n\Big)\mathbf U^\dagger = \mathbf U\,f(\mathbf a)\,\mathbf U^\dagger .
\label{function-recipe}
$$

The recipe: diagonalize, apply $f$ to each eigenvalue, transform back. Check for the square root: $\mathbf U\mathbf a^{1/2}\mathbf U^\dagger\,\mathbf U\mathbf a^{1/2}\mathbf U^\dagger = \mathbf{UaU}^\dagger = \mathbf A$.

If some $f(a_i)$ is infinite, $f(\mathbf A)$ does not exist. Example: $\mathbf A^{-1}$ fails when an eigenvalue is zero.

## Consequences

With $\mathbf A\mathbf c^\alpha = a_\alpha\mathbf c^\alpha$:

$$
\det(\mathbf A^n) = \prod_{\alpha} a_\alpha^n,
\qquad
\operatorname{tr}(\mathbf A^n) = \sum_\alpha a_\alpha^n .
$$

Both follow from the invariance of the determinant and trace under unitary transformations ([[change-of-basis]]) applied to $\mathbf A^n = \mathbf U\mathbf a^n\mathbf U^\dagger$. In particular $\det\mathbf A = 0$ exactly when an eigenvalue vanishes, which is when $\mathbf A^{-1}$ does not exist.

**Resolvent.** For $\mathbf G(\omega) = (\omega\mathbf 1 - \mathbf A)^{-1}$,

$$
G_{ij}(\omega) = \sum_\alpha\frac{U_{i\alpha}U_{j\alpha}^*}{\omega - a_\alpha}
= \sum_\alpha\frac{c_i^\alpha\,c_j^{\alpha*}}{\omega - a_\alpha}
= \sum_\alpha\frac{\langle i|\alpha\rangle\langle\alpha|j\rangle}{\omega - a_\alpha}.
$$

This gives the solution of $(\omega\mathbf 1 - \mathbf A)\mathbf x = \mathbf c$ for all $\omega$ after one diagonalization, $x_i = \sum_{j\alpha}U_{i\alpha}U_{j\alpha}^*c_j/(\omega - a_\alpha)$, instead of one matrix inversion per $\omega$. The poles of $\mathbf G$ sit at the eigenvalues; the same structure reappears in the one-particle Green's function.

!!! example "A symmetric 2x2 matrix with equal diagonal"
    $\mathbf A = \begin{pmatrix}a&b\\b&a\end{pmatrix}$ has eigenvalues $a\pm b$ with eigenvectors $2^{-1/2}(1,\pm1)^{\mathsf T}$. With $\mathbf U = 2^{-1/2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$ (columns for $a+b$ and $a-b$),
    $$
    f(\mathbf A) = \tfrac12\begin{pmatrix}
    f(a+b)+f(a-b) & f(a+b)-f(a-b)\\
    f(a+b)-f(a-b) & f(a+b)+f(a-b)
    \end{pmatrix}.
    $$
    Numerical check with $a=3$, $b=1$ (eigenvalues 4 and 2):

    | $f$ | diagonal $\tfrac12[f(4)+f(2)]$ | off-diagonal $\tfrac12[f(4)-f(2)]$ |
    |---|---:|---:|
    | $\sqrt{x}$ | 1.707107 | 0.292893 |
    | $e^{x}$ | 30.993603 | 23.604547 |

    Both rows agree with `scipy.linalg.sqrtm` and `scipy.linalg.expm`.

!!! note "Where this is used"
    The most common use in electronic structure is $\mathbf S^{-1/2}$, the inverse square root of the basis-function overlap matrix, which gives symmetric (Löwdin) orthogonalization of the basis before solving the Roothaan equations. Matrix exponentials $e^{-\boldsymbol\kappa}$ of antisymmetric $\boldsymbol\kappa$ parametrize orbital rotations.

## Beyond Hermitian matrices

Nothing in the recipe needed $\mathbf U$ to be unitary except to write $\mathbf U^{-1}=\mathbf U^\dagger$. For any **diagonalizable** matrix, $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$ ([[diagonalization-and-powers-of-a-matrix]]), the same cancellation gives

$$
f(\mathbf A)=\mathbf S\,f(\boldsymbol\Lambda)\,\mathbf S^{-1}.
$$

!!! example "The exponential of a non-symmetric matrix"

    $\mathbf A=\begin{bmatrix}4&1\\2&3\end{bmatrix}=\mathbf S\begin{bmatrix}5&\\&2\end{bmatrix}\mathbf S^{-1}$ with $\mathbf S=\begin{bmatrix}1&1\\1&-2\end{bmatrix}$, so
    $$
    e^{\mathbf A}=\mathbf S\begin{bmatrix}e^5&\\&e^2\end{bmatrix}\mathbf S^{-1}=\frac13\begin{bmatrix}2e^5+e^2&e^5-e^2\\2e^5-2e^2&e^5+2e^2\end{bmatrix}\approx\begin{bmatrix}101.405&47.008\\94.016&54.397\end{bmatrix},
    $$
    which agrees with `scipy.linalg.expm`. Its determinant is $e^5e^2=e^7=e^{\operatorname{tr}\mathbf A}$.

**Rotations from the exponential.** For $\mathbf J=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$ (eigenvalues $\pm i$),
$$
e^{t\mathbf J}=\begin{bmatrix}\cos t&-\sin t\\\sin t&\cos t\end{bmatrix},
$$
the rotation by angle $t$. An antisymmetric generator gives an orthogonal matrix, which is the idea behind orbital rotations ([[unitary-matrices-exponential-logarithm]]).

**When the series stops.** For the nilpotent $\mathbf N=\begin{bmatrix}0&1\\0&0\end{bmatrix}$, $\mathbf N^2=\mathbf 0$, so $e^{t\mathbf N}=\mathbf I+t\mathbf N=\begin{bmatrix}1&t\\0&1\end{bmatrix}$. $\mathbf N$ is not diagonalizable, but the series still works; for such matrices the Jordan form gives the general answer, with terms like $te^{\lambda t}$ ([[similarity-and-the-jordan-form]]).

**Rules that fail.** $e^{\mathbf A+\mathbf B}=e^{\mathbf A}e^{\mathbf B}$ holds when $\mathbf A\mathbf B=\mathbf B\mathbf A$, and generally not otherwise. With $\mathbf N$ and $\mathbf N^{\mathsf T}$: $e^{\mathbf N+\mathbf N^{\mathsf T}}=\begin{bmatrix}\cosh1&\sinh1\\\sinh1&\cosh1\end{bmatrix}\approx\begin{bmatrix}1.543&1.175\\1.175&1.543\end{bmatrix}$, but $e^{\mathbf N}e^{\mathbf N^{\mathsf T}}=\begin{bmatrix}2&1\\1&1\end{bmatrix}$. The correction terms are commutators ([[baker-campbell-hausdorff]]). The rule that always holds is $\det e^{\mathbf A}=e^{\operatorname{tr}\mathbf A}$ (for diagonalizable $\mathbf A$: $\prod e^{\lambda_i}=e^{\sum\lambda_i}$).

!!! example "$\mathbf S^{-1/2}$ for a two-function overlap"

    $\mathbf S=\begin{bmatrix}1&\tfrac12\\\tfrac12&1\end{bmatrix}$ has eigenvalues $\tfrac32$ on $(1,1)$ and $\tfrac12$ on $(1,-1)$. Applying $x\mapsto x^{-1/2}$:
    $$
    \mathbf S^{-1/2}=\frac12\begin{bmatrix}\sqrt{2/3}+\sqrt2&\sqrt{2/3}-\sqrt2\\\sqrt{2/3}-\sqrt2&\sqrt{2/3}+\sqrt2\end{bmatrix}\approx\begin{bmatrix}1.1154&-0.2989\\-0.2989&1.1154\end{bmatrix},
    $$
    and $\mathbf S^{-1/2}\mathbf S\mathbf S^{-1/2}=\mathbf I$: the columns of $\mathbf S^{-1/2}$ define orthonormal combinations of the two basis functions ([[basis-orthogonalization]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Applying $f$ entry by entry.** $e^{\mathbf A}$ is not the matrix of $e^{a_{ij}}$ (except for diagonal $\mathbf A$).
    - **Using $e^{\mathbf A+\mathbf B}=e^{\mathbf A}e^{\mathbf B}$ for non-commuting matrices.**
    - **Taking $\mathbf A^{1/2}$ of a matrix with negative eigenvalues** and expecting a real result; and forgetting that square roots are not unique (each eigenvalue has two signs). The positive-definite square root is the one meant in $\mathbf S^{\pm1/2}$.
    - **Forming $f(\mathbf A)$ when some $f(a_i)$ is infinite**, such as $\mathbf A^{-1}$ or $\mathbf S^{-1/2}$ with a zero eigenvalue.

## Where it leads

The exponential $e^{\mathbf At}$ solves $d\mathbf u/dt=\mathbf A\mathbf u$ ([[linear-systems-of-odes-and-the-matrix-exponential]]). Functions of any normal operator through its projectors are [[spectral-decomposition-and-normal-operators]]; exponentials of anti-Hermitian matrices parametrize all unitaries ([[unitary-matrices-exponential-logarithm]]).

## Check yourself

1. Find $\sqrt{\mathbf A}$ for $\mathbf A=\begin{bmatrix}5&4\\4&5\end{bmatrix}$.
2. Compute $\cos\mathbf A$ for $\mathbf A=\begin{bmatrix}0&\pi\\\pi&0\end{bmatrix}$.
3. Compute $e^{t\mathbf N}$ for $\mathbf N=\begin{bmatrix}0&1\\0&0\end{bmatrix}$ from the series.
4. Use $f(x)=1/x$ to find the inverse of $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ through its eigenvalues.
5. Show $\det e^{\mathbf A}=e^{\operatorname{tr}\mathbf A}$ for diagonalizable $\mathbf A$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Eigenvalues 9, 1 on $(1,1)$, $(1,-1)$: $\sqrt{\mathbf A}=\begin{bmatrix}2&1\\1&2\end{bmatrix}$.
2. Eigenvalues $\pm\pi$, and $\cos(\pm\pi)=-1$, so $\cos\mathbf A=-\mathbf I$.
3. $\mathbf N^2=\mathbf 0$: $e^{t\mathbf N}=\mathbf I+t\mathbf N=\begin{bmatrix}1&t\\0&1\end{bmatrix}$.
4. Eigenvalues 3, 1 with projectors $\tfrac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$, $\tfrac12\begin{bmatrix}1&-1\\-1&1\end{bmatrix}$: $\tfrac13\cdot\tfrac12\begin{bmatrix}1&1\\1&1\end{bmatrix}+\tfrac12\begin{bmatrix}1&-1\\-1&1\end{bmatrix}=\tfrac13\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$.
5. $\det e^{\mathbf A}=\det\mathbf S\,\det e^{\boldsymbol\Lambda}\det\mathbf S^{-1}=\prod_ie^{\lambda_i}=e^{\sum\lambda_i}=e^{\operatorname{tr}\mathbf A}$.

</details>

## Summary

- $f(\mathbf A)=\sum c_n\mathbf A^n$; for Hermitian $\mathbf A=\mathbf U\mathbf a\mathbf U^\dagger$: $f(\mathbf A)=\mathbf Uf(\mathbf a)\mathbf U^\dagger$; for diagonalizable $\mathbf A$: $\mathbf Sf(\boldsymbol\Lambda)\mathbf S^{-1}$.
- $\det f$ and $\operatorname{tr}f$ follow from $f(\lambda_i)$; $\det e^{\mathbf A}=e^{\operatorname{tr}\mathbf A}$.
- Resolvent $(\omega-\mathbf A)^{-1}=\sum_\alpha\frac{\mathbf c^\alpha\mathbf c^{\alpha\dagger}}{\omega-a_\alpha}$, poles at the eigenvalues.
- $e^{\mathbf A+\mathbf B}=e^{\mathbf A}e^{\mathbf B}$ only for commuting $\mathbf A,\mathbf B$; $e^{t\cdot\text{antisymmetric}}$ is a rotation.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.1.7, pp. 21-24, Eqs. (1.108)-(1.115), Ex. 1.12-1.13.

Book items referred to in the text (Szabo): Ex. 1.12 (Consequences); Ex. 1.13 (A symmetric 2x2 matrix with equal diagonal).

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.4, pp. 296-311 (the exponential $e^{\mathbf At}=\mathbf Se^{\boldsymbol\Lambda t}\mathbf S^{-1}$, its series, rotations from antisymmetric matrices, $e^{\mathbf A}e^{\mathbf B}\ne e^{\mathbf A+\mathbf B}$). The section "Beyond Hermitian matrices" and the exercises were added in the December 2026 rewrite; their numbers come from `Claude outputs/part0_strang_ch2.py` (section E).
