---
id: diagonalization-and-powers-of-a-matrix
title: Diagonalization and powers of a matrix
summary: If an n×n matrix has n independent eigenvectors, put them in the columns of S. Then AS = SΛ, so A = SΛS⁻¹ with Λ the diagonal matrix of eigenvalues, and powers follow as Aᵏ = SΛᵏS⁻¹. Eigenvectors for distinct eigenvalues are always independent; repeated eigenvalues may or may not leave enough. Diagonalizability and invertibility are separate questions. Commuting diagonalizable matrices share eigenvectors. Every matrix satisfies its own characteristic equation (Cayley–Hamilton). Worked: [4 1; 2 3] = SΛS⁻¹ with Aᵏ in closed form, a square root of [5 4; 4 5], and A¹⁰⁰ of [4 3; 1 2].
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, diagonalization, eigenvector-matrix, matrix-powers, cayley-hamilton, commuting-matrices, similarity, strang]
prerequisites: [eigenvalues-and-eigenvectors, change-of-basis, linear-independence-basis-and-dimension]
related: [difference-equations-and-markov-matrices, functions-of-matrices, similarity-and-the-jordan-form, matrix-eigenvalue-problem, spectral-decomposition-and-normal-operators, linear-systems-of-odes-and-the-matrix-exponential]
key: diagonalization
order: 20
date: 2026-12-11
---

## Introduction

[[eigenvalues-and-eigenvectors]] found the special directions in which a matrix only stretches. This note puts all of them to work at once. If there are enough eigenvectors to form a basis, then in that basis the matrix is **diagonal**: it just multiplies each coordinate by its own eigenvalue. Every question about the matrix, including its powers, its exponential and its long-term behaviour, becomes a question about $n$ separate numbers.

**Why it matters in chemistry.** Solving the Schrödinger equation in a basis means finding the basis in which the Hamiltonian matrix is diagonal. Time evolution, $e^{-i\mathbf Ht/\hbar}$, is then trivial: each eigenstate just picks up its own phase. The same idea decouples coupled kinetic equations and coupled vibrations into independent modes.

**The familiar picture.** Two coupled pendulums swing in a complicated way, but there are two special motions (both together, or opposite) that repeat cleanly. Every motion is a mixture of those two normal modes, each evolving on its own. Diagonalization finds the normal modes of a matrix.

**How this note gets there.** It writes $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$ and checks it on a $2\times2$ example, computes powers, proves that distinct eigenvalues give independent eigenvectors, separates diagonalizability from invertibility, treats commuting matrices, and ends with the Cayley–Hamilton theorem.

## $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$

Suppose the $n\times n$ matrix $\mathbf A$ has $n$ independent eigenvectors $\mathbf x_1,\dots,\mathbf x_n$ with eigenvalues $\lambda_1,\dots,\lambda_n$. Put them in the columns of the **eigenvector matrix** $\mathbf S$ and the eigenvalues on the diagonal of $\boldsymbol\Lambda$. Column by column, $\mathbf A\mathbf x_j=\lambda_j\mathbf x_j$ reads

$$
\mathbf A\mathbf S=\mathbf A\begin{bmatrix}\mathbf x_1&\cdots&\mathbf x_n\end{bmatrix}=\begin{bmatrix}\lambda_1\mathbf x_1&\cdots&\lambda_n\mathbf x_n\end{bmatrix}=\mathbf S\boldsymbol\Lambda .
$$

$\mathbf S$ is invertible because its columns are independent, so

$$
\mathbf S^{-1}\mathbf A\mathbf S=\boldsymbol\Lambda,\qquad\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}.
\label{diagonalization}
$$

In the language of [[change-of-basis]]: $\boldsymbol\Lambda$ is the matrix of the same transformation in the eigenvector basis.

!!! example "Diagonalizing $\begin{bmatrix}4&1\\2&3\end{bmatrix}$"

    The eigenpairs are $\lambda=5$, $(1,1)$ and $\lambda=2$, $(1,-2)$. So
    $$
    \mathbf S=\begin{bmatrix}1&1\\1&-2\end{bmatrix},\quad
    \boldsymbol\Lambda=\begin{bmatrix}5&0\\0&2\end{bmatrix},\quad
    \mathbf S^{-1}=\frac13\begin{bmatrix}2&1\\1&-1\end{bmatrix},\quad
    \mathbf S\boldsymbol\Lambda\mathbf S^{-1}=\begin{bmatrix}4&1\\2&3\end{bmatrix}.
    $$

The order of the columns of $\mathbf S$ must match the order of the eigenvalues in $\boldsymbol\Lambda$, and any eigenvector may be rescaled (columns of $\mathbf S$ are not unique), but $\boldsymbol\Lambda$ is.

## Powers of a matrix

The inner factors cancel in a product:

$$
\mathbf A^2=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}\mathbf S\boldsymbol\Lambda\mathbf S^{-1}=\mathbf S\boldsymbol\Lambda^2\mathbf S^{-1},\qquad
\mathbf A^k=\mathbf S\boldsymbol\Lambda^k\mathbf S^{-1}.
$$

$\boldsymbol\Lambda^k$ just raises each eigenvalue to the $k$th power. For the example,

$$
\mathbf A^k=\frac13\begin{bmatrix}2\cdot5^k+2^k&5^k-2^k\\2\cdot5^k-2\cdot2^k&5^k+2\cdot2^k\end{bmatrix}.
$$

Check: $k=2$ gives $\begin{bmatrix}18&7\\14&11\end{bmatrix}=\mathbf A^2$. For $k=10$ the formula gives $\begin{bmatrix}6510758&3254867\\6509734&3255891\end{bmatrix}$ with no matrix multiplications.

**The same thing, one vector at a time.** To compute $\mathbf A^k\mathbf u$, write $\mathbf u$ as a combination of eigenvectors, $\mathbf u=c_1\mathbf x_1+\dots+c_n\mathbf x_n$ (that is, $\mathbf c=\mathbf S^{-1}\mathbf u$). Each piece evolves independently:

$$
\mathbf A^k\mathbf u=c_1\lambda_1^k\mathbf x_1+\dots+c_n\lambda_n^k\mathbf x_n .
$$

For $\mathbf u=(1,0)=\tfrac23(1,1)+\tfrac13(1,-2)$, $\mathbf A^k\mathbf u=\tfrac23 5^k(1,1)+\tfrac13 2^k(1,-2)$. For large $k$ the largest eigenvalue dominates and $\mathbf A^k\mathbf u$ turns toward the direction $(1,1)$: this is the idea of the power method for the dominant eigenvector.

## When is a matrix diagonalizable?

**Distinct eigenvalues give independent eigenvectors.** Suppose $c_1\mathbf x_1+c_2\mathbf x_2=\mathbf 0$ with $\lambda_1\ne\lambda_2$. Multiply by $\mathbf A$: $c_1\lambda_1\mathbf x_1+c_2\lambda_2\mathbf x_2=\mathbf 0$. Subtract $\lambda_2$ times the original: $c_1(\lambda_1-\lambda_2)\mathbf x_1=\mathbf 0$, so $c_1=0$, and then $c_2=0$. The same argument, by induction, works for $n$ eigenvectors. **So a matrix with $n$ distinct eigenvalues is diagonalizable.**

**Repeated eigenvalues** may or may not leave enough eigenvectors. $2\mathbf I$ has the double eigenvalue 2 and every vector is an eigenvector: diagonal already. $\begin{bmatrix}3&1\\0&3\end{bmatrix}$ has the double eigenvalue 3 but $\operatorname{rank}(\mathbf A-3\mathbf I)=1$, so only one eigenvector: not diagonalizable ([[similarity-and-the-jordan-form]]). The test is that for each eigenvalue, the number of independent eigenvectors ($n-\operatorname{rank}(\mathbf A-\lambda\mathbf I)$) equals the number of times $\lambda$ is repeated.

**Diagonalizable and invertible are unrelated.** Invertibility is about the eigen*values* (no $\lambda=0$); diagonalizability is about the eigen*vectors* (enough of them). $\begin{bmatrix}1&1\\1&1\end{bmatrix}$ is diagonalizable but singular; $\begin{bmatrix}3&1\\0&3\end{bmatrix}$ is invertible but not diagonalizable.

## Commuting matrices

If $\mathbf A=\mathbf S\boldsymbol\Lambda_1\mathbf S^{-1}$ and $\mathbf B=\mathbf S\boldsymbol\Lambda_2\mathbf S^{-1}$ share the same eigenvector matrix, they commute: $\mathbf A\mathbf B=\mathbf S\boldsymbol\Lambda_1\boldsymbol\Lambda_2\mathbf S^{-1}=\mathbf B\mathbf A$, since diagonal matrices commute. Conversely, diagonalizable matrices that commute can be diagonalized by one common $\mathbf S$ (proof for the Hermitian case in [[spectral-decomposition-and-normal-operators]]). For example $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ and $\begin{bmatrix}3&1\\1&3\end{bmatrix}$ commute and share the eigenvectors $(1,1)$, $(1,-1)$, with eigenvalues $3,1$ and $4,2$. Then the eigenvalues of $\mathbf A+\mathbf B$ and $\mathbf A\mathbf B$ *are* sums and products: $7,3$ and $12,2$.

In quantum mechanics, commuting observables have common eigenstates, which is why states can be labelled by several quantum numbers at once.

## Functions of a diagonalizable matrix

Anything built from powers acts eigenvalue by eigenvalue. A square root of $\begin{bmatrix}5&4\\4&5\end{bmatrix}$ (eigenvalues 9 and 1 on $(1,1)$ and $(1,-1)$) is $\mathbf S\begin{bmatrix}3&0\\0&1\end{bmatrix}\mathbf S^{-1}=\begin{bmatrix}2&1\\1&2\end{bmatrix}$; indeed $\begin{bmatrix}2&1\\1&2\end{bmatrix}^2=\begin{bmatrix}5&4\\4&5\end{bmatrix}$. The general rule $f(\mathbf A)=\mathbf Sf(\boldsymbol\Lambda)\mathbf S^{-1}$, including $e^{\mathbf A}$, is [[functions-of-matrices]].

!!! example "A hundredth power"

    $\mathbf A=\begin{bmatrix}4&3\\1&2\end{bmatrix}$ has eigenvalues 5 and 1 with eigenvectors $(3,1)$ and $(1,-1)$. With $f=5^{100}$,
    $$
    \mathbf A^{100}=\mathbf S\begin{bmatrix}f&0\\0&1\end{bmatrix}\mathbf S^{-1}=\frac14\begin{bmatrix}3f+1&3f-3\\f-1&f+3\end{bmatrix}.
    $$

## The Cayley–Hamilton theorem

Let $p(\lambda)=\det(\mathbf A-\lambda\mathbf I)$. Then

$$
p(\mathbf A)=\mathbf 0 .
$$

For diagonalizable $\mathbf A$: $p(\mathbf A)=\mathbf S\,p(\boldsymbol\Lambda)\,\mathbf S^{-1}$, and $p(\boldsymbol\Lambda)$ has $p(\lambda_i)=0$ on its diagonal. (The theorem holds for every square matrix.) For the example, $\mathbf A^2-7\mathbf A+10\mathbf I=\mathbf 0$. Consequences: $\mathbf A^n$ is a combination of $\mathbf I,\mathbf A,\dots,\mathbf A^{n-1}$, so every power series in $\mathbf A$ collapses to a polynomial of degree $n-1$; and $\mathbf A^{-1}=\tfrac1{10}(7\mathbf I-\mathbf A)$ for the example.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Writing $\mathbf A=\mathbf S^{-1}\boldsymbol\Lambda\mathbf S$.** With eigenvectors in the *columns* of $\mathbf S$, it is $\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$.
    - **Mismatching the order** of eigenvectors in $\mathbf S$ and eigenvalues in $\boldsymbol\Lambda$.
    - **Assuming a repeated eigenvalue prevents diagonalization** (or that it never does). Count the eigenvectors.
    - **Confusing diagonalizable with invertible.**
    - **Using $\mathbf S^{\mathsf T}$ for $\mathbf S^{-1}$.** Only when the eigenvectors are orthonormal (symmetric matrices, [[matrix-eigenvalue-problem]]).

## Where it leads

Powers $\mathbf A^k$ solve difference equations and Markov chains ([[difference-equations-and-markov-matrices]]); $e^{\mathbf At}=\mathbf Se^{\boldsymbol\Lambda t}\mathbf S^{-1}$ solves differential equations ([[linear-systems-of-odes-and-the-matrix-exponential]]). Symmetric and Hermitian matrices are always diagonalizable, with orthonormal $\mathbf S$ ([[matrix-eigenvalue-problem]]); the rest are handled by the Jordan form ([[similarity-and-the-jordan-form]]).

## Check yourself

1. Diagonalize $\begin{bmatrix}5&4\\4&5\end{bmatrix}$ and find a square root.
2. Which of these cannot be diagonalized: $\begin{bmatrix}2&-2\\2&-2\end{bmatrix}$, $\begin{bmatrix}2&0\\2&-2\end{bmatrix}$, $\begin{bmatrix}2&0\\2&2\end{bmatrix}$?
3. If $\mathbf A=\mathbf u\mathbf v^{\mathsf T}$ with $\mathbf u=(1,2)$, $\mathbf v=(3,1)$, find its eigenvalues. Is it diagonalizable?
4. If $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$, what are the eigenvalue and eigenvector matrices of $\mathbf A+2\mathbf I$ and of $\mathbf A^{-1}$?
5. Use Cayley–Hamilton to write $\mathbf A^{-1}$ for $\mathbf A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$ and check it.
6. When does $\mathbf A^k\to\mathbf 0$ as $k\to\infty$ for a diagonalizable $\mathbf A$?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\boldsymbol\Lambda=\operatorname{diag}(9,1)$ with $\mathbf S=\begin{bmatrix}1&1\\1&-1\end{bmatrix}$; a square root is $\begin{bmatrix}2&1\\1&2\end{bmatrix}$ (others come from choosing $\pm3$, $\pm1$).
2. The first is nilpotent (eigenvalues $0,0$, rank 1): one eigenvector, not diagonalizable. The second has distinct eigenvalues $2,-2$: diagonalizable. The third has $2,2$ with $\operatorname{rank}(\mathbf A-2\mathbf I)=1$: not diagonalizable.
3. Rank 1, so $\lambda=0$ once and $\lambda=\operatorname{tr}=\mathbf v^{\mathsf T}\mathbf u=5$ (eigenvector $\mathbf u$). Distinct eigenvalues, so diagonalizable.
4. Same $\mathbf S$; eigenvalues $\boldsymbol\Lambda+2\mathbf I$ and $\boldsymbol\Lambda^{-1}$.
5. $\mathbf A^2-7\mathbf A+10\mathbf I=\mathbf 0$ gives $\mathbf A(7\mathbf I-\mathbf A)=10\mathbf I$, so $\mathbf A^{-1}=\tfrac1{10}\begin{bmatrix}3&-1\\-2&4\end{bmatrix}$, which matches $\tfrac1{\det}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$.
6. Exactly when every $|\lambda_i|<1$, since $\boldsymbol\Lambda^k\to\mathbf 0$ then and only then.

</details>

## Summary

- $n$ independent eigenvectors in $\mathbf S$: $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$, $\mathbf A^k=\mathbf S\boldsymbol\Lambda^k\mathbf S^{-1}$.
- $\mathbf A^k\mathbf u=\sum c_i\lambda_i^k\mathbf x_i$ with $\mathbf c=\mathbf S^{-1}\mathbf u$; the largest $|\lambda|$ dominates.
- Distinct eigenvalues ⇒ diagonalizable; repeated ones need counting. Diagonalizable ≠ invertible.
- Shared eigenvectors ⇔ commuting (diagonalizable case).
- Cayley–Hamilton: $p(\mathbf A)=\mathbf 0$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.2, pp. 273-282 (the diagonalization $\mathbf S^{-1}\mathbf A\mathbf S=\boldsymbol\Lambda$, independence of eigenvectors for distinct eigenvalues, diagonalizability versus invertibility, powers and products, commuting matrices, Cayley–Hamilton); Problems 5.2.5, 5.2.7, 5.2.8, 5.2.13, 5.2.18 and 5.2.41 are the models for exercises 1-5 and the $\mathbf A^{100}$ example.

The examples are this note's own. All numbers come from `Claude outputs/part0_strang_ch2.py` (section B).
