---
id: matrix-factorizations-summary
title: Matrix factorizations at a glance
summary: A one-page synopsis of Chapters 1 and 2. Every important matrix factorization gets one row giving its form, when it exists, what the factors contain, its cost, what it is used for in quantum chemistry, and the note that derives it. Covers PA = LU, LDLᵀ and Cholesky RᵀR, A = QR, SΛS⁻¹, QΛQᵀ, Schur UTU†, Jordan MJM⁻¹, the generalized problem XᵀMX = I with XᵀAX = Λ, the SVD UΣVᵀ, the polar form, the pseudoinverse, and the exponential U = e^X. Also gives a decision guide for which factorization to use, and a "linear algebra in a nutshell" list of equivalent conditions for invertibility.
status: in-progress
kind: reference
level: introductory
tags: [basics, linear-algebra, matrix-factorizations, summary, lu, cholesky, qr, eigendecomposition, svd, schur, jordan, polar, pseudoinverse, strang]
prerequisites: [lu-factorization-and-row-exchanges, gram-schmidt-and-qr-factorization, diagonalization-and-powers-of-a-matrix, polar-and-singular-value-decompositions]
related: [four-fundamental-subspaces, matrix-eigenvalue-problem, similarity-and-the-jordan-form, congruence-law-of-inertia-and-generalized-eigenproblem, pseudoinverse-and-the-svd-subspaces, unitary-matrices-exponential-logarithm, choosing-a-symmetric-eigensolver]
order: 150
date: 2026-12-11
---

## Introduction

Chapters 1 and 2 are, in the end, a collection of ways to write a matrix as a product of simpler ones. Each factorization makes one kind of question easy. $\mathbf L\mathbf U$ makes solving cheap, $\mathbf Q\mathbf R$ makes least squares stable, $\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ makes powers and functions trivial, and $\mathbf U\boldsymbol\Sigma\mathbf V^{\mathsf T}$ exposes rank and conditioning. This note is the map: one table with every factorization, followed by a guide to choosing one. It contains no new results; each row points to the note that derives it.

**How to use it.** Read the table once after finishing the chapter, then come back to it when a derivation says "factor $\mathbf S$" or "diagonalize $\mathbf F$" and you need to recall which factorization is meant and what it requires.

## The factorizations

| factorization | exists when | factors | cost ($n\times n$) | typical use | derived in |
|---|---|---|---|---|---|
| $\mathbf P\mathbf A=\mathbf L\mathbf U$ | always (with row exchanges $\mathbf P$) | $\mathbf L$ unit lower triangular (multipliers), $\mathbf U$ upper triangular (pivots) | $\tfrac13n^3$ | solving $\mathbf A\mathbf x=\mathbf b$, determinants | [[lu-factorization-and-row-exchanges]] |
| $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ | symmetric, no zero pivot | $\mathbf D$ diagonal pivots | $\tfrac16n^3$ | inertia (signs of eigenvalues) | [[inverses-and-transposes]], [[congruence-law-of-inertia-and-generalized-eigenproblem]] |
| $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ (Cholesky) | symmetric positive definite | $\mathbf R$ upper triangular, positive diagonal | $\tfrac16n^3$ | overlap matrices, $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$, density fitting | [[positive-definite-matrices]], [[cholesky-and-generalized-eigenproblem]] |
| $\mathbf A=\mathbf Q\mathbf R$ | independent columns ($m\times n$) | $\mathbf Q$ orthonormal columns, $\mathbf R$ upper triangular | $2mn^2$ (Householder) | least squares, orthogonalization, QR eigenvalue algorithm | [[gram-schmidt-and-qr-factorization]] |
| $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$ | $n$ independent eigenvectors | $\mathbf S$ eigenvectors, $\boldsymbol\Lambda$ eigenvalues | iterative, $O(n^3)$ | powers, $e^{\mathbf At}$, Markov chains | [[diagonalization-and-powers-of-a-matrix]] |
| $\mathbf A=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ ($\mathbf U\boldsymbol\Lambda\mathbf U^\dagger$) | symmetric (Hermitian); more generally normal | orthonormal eigenvectors, real (complex for normal) eigenvalues | $O(n^3)$ | Hamiltonians, Fock matrices, $\mathbf S^{-1/2}$ | [[matrix-eigenvalue-problem]], [[spectral-decomposition-and-normal-operators]] |
| $\mathbf A=\mathbf U\mathbf T\mathbf U^\dagger$ (Schur) | always | $\mathbf U$ unitary, $\mathbf T$ upper triangular with eigenvalues on the diagonal | $O(n^3)$ | stable eigenvalues of non-symmetric matrices | [[spectral-decomposition-and-normal-operators]] |
| $\mathbf A=\mathbf M\mathbf J\mathbf M^{-1}$ (Jordan) | always (in exact arithmetic) | Jordan blocks, generalized eigenvectors | not computed in practice | theory of defective matrices, $te^{\lambda t}$ | [[similarity-and-the-jordan-form]] |
| $\mathbf X^{\mathsf T}\mathbf M\mathbf X=\mathbf I$, $\mathbf X^{\mathsf T}\mathbf A\mathbf X=\boldsymbol\Lambda$ | $\mathbf A$ symmetric, $\mathbf M$ positive definite | $\mathbf M$-orthonormal generalized eigenvectors | $O(n^3)$ | Roothaan equations, normal modes | [[congruence-law-of-inertia-and-generalized-eigenproblem]] |
| $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^{\mathsf T}$ (SVD) | always, any shape | orthonormal $\mathbf U$, $\mathbf V$; singular values $\sigma_i\ge0$ | $O(mn^2)$ | rank, conditioning, low-rank compression, Schmidt decomposition, DMET bath | [[polar-and-singular-value-decompositions]] |
| $\mathbf A=\mathbf Q\mathbf H$ (polar) | always (square) | $\mathbf Q$ unitary, $\mathbf H=\sqrt{\mathbf A^\dagger\mathbf A}$ positive | via SVD | Löwdin orthogonalization | [[polar-and-singular-value-decompositions]] |
| $\mathbf A^+=\mathbf V\boldsymbol\Sigma^+\mathbf U^{\mathsf T}$ | always | inverted nonzero singular values | via SVD | minimum-norm least squares, near-dependent bases | [[pseudoinverse-and-the-svd-subspaces]] |
| $\mathbf U=e^{\mathbf X}$ | $\mathbf U$ unitary | $\mathbf X$ anti-Hermitian | via eigenvalues | orbital rotations, optimization | [[unitary-matrices-exponential-logarithm]] |

Costs are leading terms for dense matrices; "$O(n^3)$" for eigen- and singular value decompositions hides constants of roughly 5-20, depending on whether vectors are needed.

## Which one to use

- **Solve $\mathbf A\mathbf x=\mathbf b$, square, well conditioned:** $\mathbf L\mathbf U$ (Cholesky if symmetric positive definite). Never form $\mathbf A^{-1}$.
- **Overdetermined least squares:** $\mathbf Q\mathbf R$; the SVD if the columns may be (nearly) dependent.
- **Eigenvalues of a symmetric or Hermitian matrix:** $\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ via a library routine ([[choosing-a-symmetric-eigensolver]]); with an overlap matrix, reduce the generalized problem first.
- **Eigenvalues of a non-symmetric matrix:** the Schur form; be aware of non-orthogonal eigenvectors and possible near-defectiveness.
- **Rank, numerical null spaces, compression, entanglement:** the SVD.
- **Functions of a matrix ($e^{\mathbf A}$, $\mathbf S^{-1/2}$, $\log\mathbf U$):** diagonalize (symmetric case) and apply the function to the eigenvalues.
- **Count eigenvalues below a value:** $\mathbf L\mathbf D\mathbf L^{\mathsf T}$ of the shifted matrix.

## Linear algebra in a nutshell

For an $n\times n$ matrix $\mathbf A$, all of these are equivalent ([[four-fundamental-subspaces]]):

| $\mathbf A$ invertible | $\mathbf A$ singular |
|---|---|
| columns independent; rows independent | columns dependent; rows dependent |
| rank $n$; $N(\mathbf A)=\{\mathbf 0\}$ | rank $<n$; $N(\mathbf A)$ contains $\mathbf x\ne\mathbf 0$ |
| $\mathbf A\mathbf x=\mathbf b$ has exactly one solution for every $\mathbf b$ | $\mathbf A\mathbf x=\mathbf b$ has no solution or infinitely many |
| $n$ nonzero pivots | fewer than $n$ pivots |
| $\det\mathbf A\ne0$ | $\det\mathbf A=0$ |
| 0 is not an eigenvalue | 0 is an eigenvalue |
| all singular values positive | some $\sigma_i=0$ |
| $\mathbf A^{\mathsf T}\mathbf A$ positive definite | $\mathbf A^{\mathsf T}\mathbf A$ only semidefinite |

## Check yourself

1. Which factorization would you use to (a) test whether an overlap matrix is positive definite, (b) find the shortest solution of an underdetermined system, (c) compute $\mathbf A^{100}$ for a $2\times2$ matrix with distinct eigenvalues, (d) count Hessian eigenvalues below zero?
2. Why is the Jordan form missing from numerical libraries, while the Schur form is not?
3. For a real symmetric positive definite matrix, how are its eigendecomposition, its SVD and its polar decomposition related?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. (a) Attempt Cholesky; (b) the pseudoinverse via the SVD; (c) $\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$; (d) $\mathbf L\mathbf D\mathbf L^{\mathsf T}$ (count negative pivots), or the eigenvalues.
2. The Jordan structure changes under arbitrarily small perturbations (a double eigenvalue splits by $\sqrt\varepsilon$), so it cannot be computed reliably in floating point; the Schur form is computed by unitary transformations, which are stable.
3. They coincide: $\mathbf A=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ is also its SVD ($\mathbf U=\mathbf V=\mathbf Q$, $\boldsymbol\Sigma=\boldsymbol\Lambda$), and its polar decomposition has $\mathbf Q_{\text{polar}}=\mathbf I$, $\mathbf H=\mathbf A$.

</details>

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Appendix C, pp. 473-474 (the list of matrix factorizations with their requirements), and Appendix F, p. 486 (linear algebra in a nutshell: the equivalent conditions for invertibility). The table is reorganised for this notebook, with costs, chemistry uses and links added; every entry is derived in the linked notes.
