---
id: similarity-and-the-jordan-form
title: Similar matrices and the Jordan form
summary: B = M⁻¹AM is similar to A. It is the same transformation in another basis, so it has the same eigenvalues, trace, determinant, rank and number of independent eigenvectors. Diagonalization is the best case. When eigenvectors are missing, the best possible similar matrix is the Jordan form J, block diagonal with Jordan blocks (λ on the diagonal, 1 just above). The columns of M are chains of generalized eigenvectors, (A − λI)x₂ = x₁. Worked: [2 −1; 1 0], with the double eigenvalue 1 and one eigenvector, and the 3×3 cases. Powers and exponentials of a block contain kλᵏ⁻¹ and te^{λt}. The Jordan form is unstable: a perturbation ε splits a double eigenvalue by about √ε, so computations use the Schur form instead.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, similarity, similar-matrices, jordan-form, jordan-block, generalized-eigenvector, defective-matrix, nilpotent, schur-form, strang]
prerequisites: [diagonalization-and-powers-of-a-matrix, change-of-basis]
related: [eigenvalues-and-eigenvectors, spectral-decomposition-and-normal-operators, functions-of-matrices, linear-systems-of-odes-and-the-matrix-exponential, matrix-factorizations-summary, coupled-cluster-second-quantization]
key: jordan
order: 70
date: 2026-12-11
---

## Introduction

[[diagonalization-and-powers-of-a-matrix]] made a matrix diagonal by changing to the basis of its eigenvectors. That works when there are $n$ independent eigenvectors. When there are fewer, the matrix is **defective** and no basis makes it diagonal. This note asks what the simplest form is that every matrix can reach by a change of basis, and answers with the **Jordan form**.

**Why it matters.** Defective matrices are exceptional but they appear exactly where they hurt: at the point where two eigenvalues of a non-symmetric matrix collide (an exceptional point), in critically damped oscillators, and in the solutions $te^{\lambda t}$ of differential equations with repeated roots. In quantum chemistry the similarity-transformed Hamiltonian of coupled cluster theory, $e^{-T}He^{T}$, is not Hermitian; its matrices can in principle be defective, which is one reason the theory is formulated with left and right eigenvectors. Knowing what can go wrong, and why codes avoid the Jordan form numerically, is part of reading those methods.

**The familiar picture.** A critically damped door closer returns the door to rest without overshooting. Its motion is $(1+t)e^{-t}$ rather than a sum of two exponentials, because the two decay rates have merged into one. The extra factor $t$ is the signature of a Jordan block.

**How this note gets there.** It defines similarity and lists what similar matrices share, explains why a defective matrix cannot be diagonalized, introduces Jordan blocks and generalized eigenvectors with a worked $2\times2$ example, describes the general Jordan form, computes powers and exponentials of a block, and shows why the Jordan form is unstable in practice.

## Similar matrices

**Definition.** $\mathbf B$ is **similar** to $\mathbf A$ if $\mathbf B=\mathbf M^{-1}\mathbf A\mathbf M$ for some invertible $\mathbf M$. By [[change-of-basis]], $\mathbf A$ and $\mathbf B$ represent the same linear transformation in two bases (the columns of $\mathbf M$ give the new basis).

**Similar matrices have the same eigenvalues.** If $\mathbf A\mathbf x=\lambda\mathbf x$, then $\mathbf B(\mathbf M^{-1}\mathbf x)=\mathbf M^{-1}\mathbf A\mathbf M\mathbf M^{-1}\mathbf x=\lambda\,\mathbf M^{-1}\mathbf x$. The eigenvector changes to $\mathbf M^{-1}\mathbf x$; the eigenvalue does not. Equivalently, $\det(\mathbf B-\lambda\mathbf I)=\det\bigl(\mathbf M^{-1}(\mathbf A-\lambda\mathbf I)\mathbf M\bigr)=\det(\mathbf A-\lambda\mathbf I)$.

So similar matrices share the characteristic polynomial, hence the eigenvalues with their multiplicities, the trace and the determinant. They also share the rank of $\mathbf A-\lambda\mathbf I$ for every $\lambda$, hence the number of independent eigenvectors. For example, $\begin{bmatrix}4&1\\2&3\end{bmatrix}$, $\begin{bmatrix}5&0\\0&2\end{bmatrix}$ and $\begin{bmatrix}2&0\\5&5\end{bmatrix}$ are all similar (the last is the matrix in the basis $(2,1),(1,1)$): trace 7, determinant 10, eigenvalues 5 and 2.

**Same eigenvalues are not enough.** $\begin{bmatrix}3&1\\0&3\end{bmatrix}$ and $3\mathbf I$ have the same eigenvalues but are not similar: $\mathbf M^{-1}(3\mathbf I)\mathbf M=3\mathbf I$ for every $\mathbf M$, so $3\mathbf I$ is similar only to itself. The difference is in the eigenvectors: one versus two.

## Jordan blocks and generalized eigenvectors

A **Jordan block** of size $k$ has one eigenvalue $\lambda$ repeated $k$ times on the diagonal, 1's just above it, and zeros elsewhere:

$$
\mathbf J_2(\lambda)=\begin{bmatrix}\lambda&1\\0&\lambda\end{bmatrix},\qquad
\mathbf J_3(\lambda)=\begin{bmatrix}\lambda&1&0\\0&\lambda&1\\0&0&\lambda\end{bmatrix}.
$$

It has only **one** independent eigenvector, $(1,0,\dots,0)$, since $\mathbf J-\lambda\mathbf I$ has rank $k-1$. The other basis vectors are **generalized eigenvectors**: for $\mathbf J_3$, $(\mathbf J-\lambda\mathbf I)\mathbf e_2=\mathbf e_1$ and $(\mathbf J-\lambda\mathbf I)\mathbf e_3=\mathbf e_2$. Each is mapped to the previous one, and the chain ends at an eigenvector. In general, a chain for $\mathbf A$ is

$$
(\mathbf A-\lambda\mathbf I)\mathbf x_1=\mathbf 0,\qquad(\mathbf A-\lambda\mathbf I)\mathbf x_2=\mathbf x_1,\qquad(\mathbf A-\lambda\mathbf I)\mathbf x_3=\mathbf x_2,\ \dots
\label{jordan-chain}
$$

and with $\mathbf M=[\mathbf x_1\ \mathbf x_2\ \cdots]$ these equations say exactly $\mathbf A\mathbf M=\mathbf M\mathbf J$.

!!! example "A non-triangular defective matrix"

    $\mathbf A=\begin{bmatrix}2&-1\\1&0\end{bmatrix}$: trace 2, determinant 1, so $\det(\mathbf A-\lambda\mathbf I)=(\lambda-1)^2$, a double eigenvalue $\lambda=1$. But $\mathbf A-\mathbf I=\begin{bmatrix}1&-1\\1&-1\end{bmatrix}$ has rank 1: only the eigenvector $\mathbf x_1=(1,1)$.

    Solve $(\mathbf A-\mathbf I)\mathbf x_2=\mathbf x_1$: $x-y=1$, so $\mathbf x_2=(1,0)$ works (any $(1,0)+c(1,1)$ does). With $\mathbf M=\begin{bmatrix}1&1\\1&0\end{bmatrix}$,
    $$
    \mathbf M^{-1}\mathbf A\mathbf M=\begin{bmatrix}1&1\\0&1\end{bmatrix}=\mathbf J .
    $$

## The Jordan form

**Theorem.** Every square matrix $\mathbf A$ is similar to a block-diagonal matrix

$$
\mathbf M^{-1}\mathbf A\mathbf M=\mathbf J=\begin{bmatrix}\mathbf J_{k_1}(\lambda_1)&&\\&\ddots&\\&&\mathbf J_{k_s}(\lambda_s)\end{bmatrix},
\label{jordan}
$$

unique up to the order of the blocks. There is one block per independent eigenvector. A diagonalizable matrix has only $1\times1$ blocks. The proof (Strang, Appendix B) builds the chains of Eq. [[#jordan-chain]] by induction on the size of the matrix.

**Reading the block structure from ranks.** For each eigenvalue $\lambda$ of multiplicity $m$:

- the number of blocks is $n-\operatorname{rank}(\mathbf A-\lambda\mathbf I)$ (the number of eigenvectors);
- the ranks of $(\mathbf A-\lambda\mathbf I)^2,(\mathbf A-\lambda\mathbf I)^3,\dots$ fix the block sizes.

For $3\times3$ matrices with a triple eigenvalue 2:

| matrix | $\operatorname{rank}(\mathbf A-2\mathbf I)$ | eigenvectors | Jordan form |
|---|---|---|---|
| $2\mathbf I$ | 0 | 3 | three $1\times1$ blocks |
| $\begin{bmatrix}2&0&0\\0&2&0\\1&1&2\end{bmatrix}$ | 1 | 2 | $\mathbf J_2(2)\oplus\mathbf J_1(2)$ |
| $\begin{bmatrix}2&1&0\\0&2&1\\0&0&2\end{bmatrix}$ | 2 | 1 | $\mathbf J_3(2)$ |

For the last one $(\mathbf A-2\mathbf I)^2$ has rank 1 and $(\mathbf A-2\mathbf I)^3=\mathbf 0$. A matrix with eigenvalues 2, 2, 3 such as $\begin{bmatrix}2&0&0\\1&2&0\\0&0&3\end{bmatrix}$ has Jordan form $\mathbf J_2(2)\oplus\mathbf J_1(3)$.

## Powers and exponentials of a Jordan block

Write $\mathbf J=\lambda\mathbf I+\mathbf N$ with $\mathbf N$ the 1's above the diagonal. $\mathbf N$ is **nilpotent** ($\mathbf N^k=\mathbf 0$ for a $k\times k$ block) and commutes with $\lambda\mathbf I$, so the binomial theorem stops early. For $k=2$:

$$
\mathbf J^m=\begin{bmatrix}\lambda^m&m\lambda^{m-1}\\0&\lambda^m\end{bmatrix},\qquad
e^{\mathbf Jt}=e^{\lambda t}(\mathbf I+t\mathbf N)=\begin{bmatrix}e^{\lambda t}&te^{\lambda t}\\0&e^{\lambda t}\end{bmatrix}.
$$

The extra factors $m$ and $t$ are what defective matrices add to powers and exponentials. In $d\mathbf u/dt=\mathbf A\mathbf u$ they produce the solutions $te^{\lambda t}$ of a repeated root, like the critically damped oscillator ([[linear-systems-of-odes-and-the-matrix-exponential]]). For a general matrix, $f(\mathbf A)=\mathbf Mf(\mathbf J)\mathbf M^{-1}$ ([[functions-of-matrices]]).

## The Jordan form is unstable

Change one entry of $\mathbf J_2(3)$ by a tiny $\varepsilon$:

$$
\begin{bmatrix}3&1\\\varepsilon&3\end{bmatrix}:\qquad\lambda=3\pm\sqrt\varepsilon .
$$

The double eigenvalue splits into two distinct ones, and the matrix becomes diagonalizable with Jordan form $\operatorname{diag}(3+\sqrt\varepsilon,3-\sqrt\varepsilon)$. The eigenvalues move by $\sqrt\varepsilon$, far more than $\varepsilon$: for $\varepsilon=10^{-10}$ they are $3\pm10^{-5}$. In floating point, every matrix is a slightly perturbed one, so the block structure cannot be computed reliably. Numerical codes therefore use the **Schur form** $\mathbf A=\mathbf U\mathbf T\mathbf U^\dagger$ (unitary $\mathbf U$, triangular $\mathbf T$, [[spectral-decomposition-and-normal-operators]]), which always exists and is computed stably. The Jordan form is a theoretical tool that classifies matrices up to similarity.

## Four ways to simplify a matrix

| when | similarity | result |
|---|---|---|
| $n$ independent eigenvectors | $\mathbf S^{-1}\mathbf A\mathbf S$ | diagonal $\boldsymbol\Lambda$ |
| always | $\mathbf M^{-1}\mathbf A\mathbf M$ | Jordan form $\mathbf J$ |
| always | $\mathbf U^{-1}\mathbf A\mathbf U$, $\mathbf U$ unitary | triangular $\mathbf T$ (Schur) |
| normal ($\mathbf A\mathbf A^\dagger=\mathbf A^\dagger\mathbf A$) | $\mathbf U^{-1}\mathbf A\mathbf U$, $\mathbf U$ unitary | diagonal $\boldsymbol\Lambda$ |

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Taking equal eigenvalues as proof of similarity.** Compare also the ranks of $\mathbf A-\lambda\mathbf I$ (and of its powers).
    - **Solving $(\mathbf A-\lambda\mathbf I)\mathbf x_2=\mathbf 0$ for the second chain vector.** The right side is the previous vector, $\mathbf x_1$.
    - **Thinking a generalized eigenvector is an eigenvector.** $\mathbf A\mathbf x_2=\lambda\mathbf x_2+\mathbf x_1$.
    - **Computing Jordan forms in floating point.** Use the Schur form; the Jordan structure is destroyed by rounding.

## Where it leads

The full list of factorizations, with their conditions, is in [[matrix-factorizations-summary]]. The $te^{\lambda t}$ solutions of repeated roots appear in [[linear-systems-of-odes-and-the-matrix-exponential]].

## Check yourself

1. Show that if $\mathbf B$ is similar to $\mathbf A$ and $\mathbf C$ is similar to $\mathbf B$, then $\mathbf C$ is similar to $\mathbf A$.
2. Explain why $\mathbf A$ is never similar to $\mathbf A+\mathbf I$.
3. Show that $\mathbf A\mathbf B$ is similar to $\mathbf B\mathbf A$ when $\mathbf B$ is invertible.
4. Are $\begin{bmatrix}1&0\\0&-1\end{bmatrix}$ and $\begin{bmatrix}0&1\\1&0\end{bmatrix}$ similar? Are $\begin{bmatrix}0&1\\0&0\end{bmatrix}$ and $\begin{bmatrix}0&0\\0&0\end{bmatrix}$?
5. Find the Jordan form of $\begin{bmatrix}0&1&0\\0&0&0\\0&0&0\end{bmatrix}$.
6. Compute $\mathbf J^m$ for $\mathbf J=\begin{bmatrix}3&1\\0&3\end{bmatrix}$ and check $m=2$ directly.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf B=\mathbf M^{-1}\mathbf A\mathbf M$ and $\mathbf C=\mathbf N^{-1}\mathbf B\mathbf N$ give $\mathbf C=(\mathbf M\mathbf N)^{-1}\mathbf A(\mathbf M\mathbf N)$.
2. Their traces differ by $n$ (all eigenvalues shift by 1).
3. $\mathbf B^{-1}(\mathbf B\mathbf A)\mathbf B=\mathbf A\mathbf B$.
4. Yes: both are symmetric with eigenvalues $1,-1$, so both are similar to $\operatorname{diag}(1,-1)$. No: the zero matrix is similar only to itself, and the first is a nonzero Jordan block.
5. Eigenvalue 0 three times, rank 1, so two blocks: $\mathbf J_2(0)\oplus\mathbf J_1(0)$, which is the matrix itself.
6. $\mathbf J^m=\begin{bmatrix}3^m&m3^{m-1}\\0&3^m\end{bmatrix}$; $\mathbf J^2=\begin{bmatrix}9&6\\0&9\end{bmatrix}$.

</details>

## Summary

- Similar matrices $\mathbf M^{-1}\mathbf A\mathbf M$: same eigenvalues, trace, determinant, rank and number of eigenvectors.
- A Jordan block $\lambda\mathbf I+\mathbf N$ has one eigenvector; chains $(\mathbf A-\lambda\mathbf I)\mathbf x_{j+1}=\mathbf x_j$ give generalized eigenvectors.
- Every matrix is similar to a Jordan form, one block per eigenvector; diagonalizable means all blocks are $1\times1$.
- Blocks bring $m\lambda^{m-1}$ into powers and $te^{\lambda t}$ into exponentials.
- The Jordan form is numerically unstable ($\sqrt\varepsilon$ splitting); use Schur in practice.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.6, pp. 325-340 (similar matrices and what they share, change of basis as similarity, the Jordan form and the four ways of simplifying a matrix), and Appendix B, pp. 466-472 (the Jordan form, generalized eigenvectors and the proof); Problems 5.6.1, 5.6.3 and 5.6.5 are the models for exercises 1-3.

The examples, the rank table and the perturbation demonstration are this note's own. All numbers come from `Claude outputs/part0_strang_ch2.py` (section G).
