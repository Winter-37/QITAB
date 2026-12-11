---
id: polar-and-singular-value-decompositions
title: Polar and singular value decompositions
summary: Every linear operator is a unitary times a positive operator (polar decomposition, A = UJ = KU with J = √(A†A), K = √(AA†)), and every matrix is U Σ V† with non-negative singular values (SVD). Covers the proofs from the spectral theorem, a worked 2×2 example whose singular values are the golden ratio and its inverse, the relation to eigenvalues of A†A, optimal low-rank approximation by truncating the SVD, and Löwdin symmetric orthogonalization as the polar decomposition of the basis matrix.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, strang, polar-decomposition, singular-value-decomposition, svd, low-rank-approximation, eckart-young, lowdin-orthogonalization, positive-operator, nielsen-chuang]
prerequisites: [positive-definite-matrices, spectral-decomposition-and-normal-operators, functions-of-matrices]
related: [pseudoinverse-and-the-svd-subspaces, four-fundamental-subspaces, matrix-norms-and-condition-number, schmidt-decomposition-and-purification, basis-orthogonalization, unitary-matrices-exponential-logarithm, natural-orbitals]
key: svd
order: 100
date: 2026-12-11
---

## Introduction

Not every matrix can be diagonalized by a unitary change of basis, and a rectangular matrix cannot be diagonalized at all. Two decompositions work for every matrix, and both appear constantly in quantum chemistry and data analysis.

**The familiar picture.** Any linear transformation of the plane, however skewed, can be done in two steps: a stretch along two perpendicular axes, then a rotation. That is the **polar decomposition**, $\mathbf A=\mathbf U\mathbf J$: a unitary matrix (the rotation) times a positive one (the stretch).

**The singular value decomposition** writes any matrix as rotation, stretch, rotation: $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^\dagger$. The stretch factors, the **singular values**, say how important each direction is, and keeping only the largest ones gives the best low-rank approximation of the matrix. This underlies the Schmidt decomposition of entangled states, tensor-network compression, and Löwdin's symmetric orthogonalization of atomic orbitals.

**How this note gets there.** It first computes an SVD by hand from $\mathbf A^{\mathsf T}\mathbf A$ and draws what it does to a circle, then proves both decompositions from the spectral theorem, works a $2\times2$ polar example, relates the singular values to the eigenvalues of $\mathbf A^\dagger\mathbf A$, derives the optimal low-rank approximation, and shows Löwdin orthogonalization as a polar decomposition.

## The SVD by hand

For a real matrix, $\mathbf A^{\mathsf T}\mathbf A$ is symmetric and positive semidefinite ([[positive-definite-matrices]]). Its orthonormal eigenvectors $\mathbf v_i$ are the **right singular vectors**, and its eigenvalues are $\sigma_i^2$. Then $\mathbf u_i=\mathbf A\mathbf v_i/\sigma_i$ are orthonormal too, because $\mathbf u_i^{\mathsf T}\mathbf u_j=\mathbf v_i^{\mathsf T}\mathbf A^{\mathsf T}\mathbf A\mathbf v_j/(\sigma_i\sigma_j)=\delta_{ij}$. Column by column, $\mathbf A\mathbf v_i=\sigma_i\mathbf u_i$:

$$
\mathbf A\mathbf V=\mathbf U\boldsymbol\Sigma,\qquad\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^{\mathsf T}.
\label{svd}
$$

!!! example "A $2\times2$ SVD"

    $\mathbf A=\begin{bmatrix}2&2\\-1&1\end{bmatrix}$: $\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}5&3\\3&5\end{bmatrix}$ has eigenvalues 8 and 2 on $(1,1)/\sqrt2$ and $(1,-1)/\sqrt2$. So $\sigma_1=2\sqrt2$, $\sigma_2=\sqrt2$, and
    $$
    \mathbf u_1=\frac{\mathbf A\mathbf v_1}{\sigma_1}=\frac{(4,0)/\sqrt2}{2\sqrt2}=(1,0),\qquad\mathbf u_2=\frac{\mathbf A\mathbf v_2}{\sigma_2}=\frac{(0,-2)/\sqrt2}{\sqrt2}=(0,-1).
    $$
    Check: $\sigma_1\sigma_2=4=|\det\mathbf A|$. (A library may return some vectors with the opposite sign; each pair $\mathbf u_i,\mathbf v_i$ can flip together.)

**Geometry.** $\mathbf V^{\mathsf T}$ rotates (or reflects) the $\mathbf v$'s onto the axes, $\boldsymbol\Sigma$ stretches the axes by $\sigma_1,\sigma_2$, and $\mathbf U$ rotates the result into place. A circle becomes an ellipse whose half-axes are $\sigma_1\mathbf u_1$ and $\sigma_2\mathbf u_2$.

![The SVD of A = [1 0; 1 1] in four steps: the unit circle with the right singular vectors v₁ (blue) and v₂ (red); after Vᵀ they lie on the axes; Σ stretches the circle into an ellipse with half-axes 1.618 and 0.618; U rotates it into the final ellipse, the image of the unit circle under A.](svd-circle-to-ellipse.png)

**The four subspaces.** The SVD gives orthonormal bases for all four fundamental subspaces at once: $\mathbf v_1,\dots,\mathbf v_r$ for the row space, $\mathbf v_{r+1},\dots,\mathbf v_n$ for the nullspace, $\mathbf u_1,\dots,\mathbf u_r$ for the column space and $\mathbf u_{r+1},\dots,\mathbf u_m$ for the left nullspace ([[four-fundamental-subspaces]], [[pseudoinverse-and-the-svd-subspaces]]). A rank-one matrix $\mathbf x\mathbf y^{\mathsf T}$ has the single singular value $\|\mathbf x\|\|\mathbf y\|$ (for $(1,2)(1,1,1)^{\mathsf T}$: $\sqrt5\sqrt3=3.873$).

**Condition number.** $\sigma_1/\sigma_n$ measures how much $\mathbf A$ can magnify relative errors in solving $\mathbf A\mathbf x=\mathbf b$. For $\begin{bmatrix}1&0\\1&1\end{bmatrix}$ it is $\varphi^2=2.618$; for the $5\times5$ Hilbert matrix, $4.8\times10^5$ ([[matrix-norms-and-condition-number]]).

## Why another decomposition

The spectral theorem ([[spectral-decomposition-and-normal-operators]]) covers normal operators only, and only square ones. The polar and singular value decompositions cover every operator, by splitting it into pieces that are well understood: unitary operators, which rotate, and positive operators, which stretch along orthogonal axes.

## The polar decomposition

**Theorem.** For any linear operator $A$ on $V$ there are a unitary $U$ and positive operators $J$, $K$ with

$$
\boxed{\,A = UJ = KU ,\qquad J = \sqrt{A^\dagger A} ,\qquad K = \sqrt{AA^\dagger}\,}
$$

$J$ and $K$ are unique; $U$ is unique if $A$ is invertible, and then $U = AJ^{-1}$. The two forms are called the left and right polar decompositions. They generalize $z = e^{i\theta}|z|$ for complex numbers.

**Proof.** $A^\dagger A$ is positive, so $J = \sqrt{A^\dagger A}$ exists, with spectral decomposition $J = \sum_i\lambda_i|i\rangle\langle i|$, $\lambda_i\ge0$. Put $|\psi_i\rangle = A|i\rangle$; then $\langle\psi_i|\psi_j\rangle = \langle i|J^2|j\rangle = \lambda_i^2\delta_{ij}$. For $\lambda_i\neq0$ the vectors $|e_i\rangle = |\psi_i\rangle/\lambda_i$ are orthonormal; extend them by Gram-Schmidt to an orthonormal basis $\{|e_i\rangle\}$ and set $U = \sum_i|e_i\rangle\langle i|$. Then $UJ|i\rangle = \lambda_i|e_i\rangle = A|i\rangle$ for every $i$ (both sides vanish when $\lambda_i = 0$), so $A = UJ$. Finally $A = UJU^\dagger U = KU$ with $K = UJU^\dagger$ positive, and $AA^\dagger = K^2$ identifies $K$.

!!! example "A 2×2 example"

    For $A = \begin{pmatrix}1&0\\1&1\end{pmatrix}$, $A^{\rm T}A = \begin{pmatrix}2&1\\1&1\end{pmatrix}$ and

    $$
    J = \frac{1}{\sqrt5}\begin{pmatrix}3&1\\1&2\end{pmatrix} ,\qquad K = \frac{1}{\sqrt5}\begin{pmatrix}2&1\\1&3\end{pmatrix} ,\qquad U = \frac{1}{\sqrt5}\begin{pmatrix}2&-1\\1&2\end{pmatrix} .
    $$

    $U$ is a rotation by $\arctan\tfrac12 = 26.6^\circ$, and $UJ = KU = A$ (checked numerically, and against SciPy's `polar`). The eigenvalues of $J$, which are the singular values below, are $\varphi = 1.618034$ and $1/\varphi = 0.618034$, with $\varphi$ the golden ratio, because $\det A^{\rm T}A = 1$ and $\mathrm{tr}A^{\rm T}A = 3$.

## The singular value decomposition

**Theorem.** Any $m\times n$ matrix $A$ can be written

$$
\boxed{\,A = U\Sigma V^\dagger = \sum_{i=1}^r\sigma_i\,|u_i\rangle\langle v_i|\,}
$$

with $U$ ($m\times m$) and $V$ ($n\times n$) unitary and $\Sigma$ ($m\times n$) zero except for the **singular values** $\sigma_1\ge\sigma_2\ge\dots\ge\sigma_r>0$ on its diagonal, $r$ being the rank of $A$.

For square $A$ it follows from the polar decomposition: write $A = SJ$ and $J = TDT^\dagger$ (spectral decomposition, $D$ diagonal, non-negative); then $A = (ST)D\,T^\dagger$. For rectangular $A$ the same reasoning works with the orthonormal sets padded to full bases.

**Relations.**

- $A^\dagger A = V\Sigma^\dagger\Sigma V^\dagger$ and $AA^\dagger = U\Sigma\Sigma^\dagger U^\dagger$: the $|v_i\rangle$ and $|u_i\rangle$ are eigenvectors of $A^\dagger A$ and $AA^\dagger$, and $\sigma_i^2$ their common nonzero eigenvalues. Numerically, computing the SVD directly is more accurate than diagonalizing $A^\dagger A$, which squares the condition number.
- For a normal matrix the singular values are the moduli of the eigenvalues; for a positive one they are the eigenvalues.
- $\|A\|_2 = \sigma_1$ (largest stretch), $\|A\|_F^2 = \sum\sigma_i^2$, and $|\det A| = \prod\sigma_i$ for square $A$.
- The polar factors are $U_{\rm polar} = UV^\dagger$, $J = V\Sigma V^\dagger$, $K = U\Sigma U^\dagger$ (square case).

## Low-rank approximation

Truncating the SVD after $k$ terms, $A_k = \sum_{i\le k}\sigma_i|u_i\rangle\langle v_i|$, gives the best rank-$k$ approximation to $A$ in both the Frobenius and the spectral norm:

$$
\|A - A_k\|_F = \Big(\sum_{i>k}\sigma_i^2\Big)^{1/2} ,\qquad \|A - A_k\|_2 = \sigma_{k+1} .
$$

This optimality result (associated with Eckart and Young) is not in the three books used for Part 0; it was checked numerically. For a random complex $6\times4$ matrix, the truncation errors equal the formulas to all digits for $k = 1,2,3$, and 3000 other rank-$k$ matrices close to $A_k$ all did worse (for $k = 2$: 2.6853 for the truncation against at best 2.6936).

Truncated SVDs, and their special case for positive matrices (truncated eigendecompositions, as in [[natural-orbitals]]), underlie the Schmidt decomposition and its truncation in tensor-network methods ([[schmidt-decomposition-and-purification]]), and density fitting and compression of integral tensors.

## Löwdin orthogonalization as a polar decomposition

Let the columns of $C$ ($m\times n$) be the expansion coefficients of $n$ linearly independent but nonorthogonal functions, with overlap matrix $S = C^\dagger C$. **Symmetric (Löwdin) orthogonalization** replaces $C$ by $CS^{-1/2}$. Since $S^{1/2} = \sqrt{C^\dagger C}$ is exactly the positive factor $J$ of the polar decomposition $C = UJ$,

$$
CS^{-1/2} = U ,
$$

the isometric factor of $C$. This explains its special property: of all orthonormal sets, it is the one closest to the original functions in the least-squares sense, $\|C - U\|_F$ minimal. For a random real $5\times3$ example, $\|C - CS^{-1/2}\|_F = 2.31587$, against 2.41436 for the Gram-Schmidt set and at least 2.31603 for 2000 nearby orthonormal sets. The procedure is the one used in [[basis-orthogonalization]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Confusing singular values with eigenvalues.** They agree (up to sign) only for normal matrices; for $\begin{bmatrix}1&0\\1&1\end{bmatrix}$ the eigenvalues are 1, 1 but the singular values are 1.618, 0.618.
    - **Choosing the signs of $\mathbf u_i$ and $\mathbf v_i$ independently.** Compute $\mathbf u_i=\mathbf A\mathbf v_i/\sigma_i$, or the product will not reproduce $\mathbf A$.
    - **Computing the SVD through $\mathbf A^{\mathsf T}\mathbf A$ in floating point.** Fine by hand, but it squares the condition number; use a library SVD.
    - **Writing $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V$.** The right factor is $\mathbf V^{\mathsf T}$ (or $\mathbf V^\dagger$).

## Where it leads

The pseudoinverse and minimum-norm least squares come straight from the SVD ([[pseudoinverse-and-the-svd-subspaces]]). The Schmidt decomposition of a bipartite state is the SVD of its coefficient matrix ([[schmidt-decomposition-and-purification]]), and the DMET bath construction uses it ([[schmidt-decomposition-and-dmet-bath]]).

## Check yourself

1. Find the singular values of $\begin{bmatrix}3&0\\4&5\end{bmatrix}$ from $\mathbf A^{\mathsf T}\mathbf A$.
2. Find the SVD of the rank-one matrix $\begin{bmatrix}1&1&1\\2&2&2\end{bmatrix}$.
3. Show that $|\det\mathbf A|=\sigma_1\sigma_2\cdots\sigma_n$ for square $\mathbf A$.
4. Show that the singular values of a symmetric matrix are the absolute values of its eigenvalues.
5. For an orthogonal $\mathbf Q$, what are the singular values?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}25&20\\20&25\end{bmatrix}$, eigenvalues 45 and 5: $\sigma=\sqrt{45}=6.708$, $\sqrt5=2.236$.
2. $\mathbf A=\mathbf x\mathbf y^{\mathsf T}$ with $\mathbf x=(1,2)$, $\mathbf y=(1,1,1)$: $\sigma_1=\sqrt5\sqrt3$, $\mathbf u_1=(1,2)/\sqrt5$, $\mathbf v_1=(1,1,1)/\sqrt3$; all other singular values are 0.
3. $|\det\mathbf A|=|\det\mathbf U|\,\det\boldsymbol\Sigma\,|\det\mathbf V^{\mathsf T}|=\prod\sigma_i$, since $|\det|=1$ for orthogonal matrices.
4. $\mathbf A=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ gives $\mathbf A^{\mathsf T}\mathbf A=\mathbf Q\boldsymbol\Lambda^2\mathbf Q^{\mathsf T}$, so $\sigma_i=\sqrt{\lambda_i^2}=|\lambda_i|$.
5. All equal to 1, since $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$.

</details>

## Summary

- $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^\dagger=\sum\sigma_i\mathbf u_i\mathbf v_i^\dagger$ for every matrix; $\mathbf v_i$, $\sigma_i^2$ from $\mathbf A^\dagger\mathbf A$, $\mathbf u_i=\mathbf A\mathbf v_i/\sigma_i$.
- Geometry: rotate, stretch, rotate; circle → ellipse with half-axes $\sigma_i$.
- Orthonormal bases of the four subspaces; $\|\mathbf A\|_2=\sigma_1$, condition number $\sigma_1/\sigma_n$.
- Polar: $\mathbf A=\mathbf U\mathbf J$, $\mathbf J=\sqrt{\mathbf A^\dagger\mathbf A}$.
- Truncated SVD = best low-rank approximation; Löwdin orthogonalization = polar factor.

## Source

Nielsen and Chuang, *Quantum Computation and Quantum Information* (10th anniversary ed., Cambridge University Press, 2010), Sec. 2.1.10, pp. 78-79: Theorem 2.3 (polar decomposition) with proof, Corollary 2.4 (singular value decomposition), Exercises 2.48-2.50 (the last is the $2\times2$ example). Page numbers are those printed in the book.

The low-rank optimality and the polar interpretation of Löwdin orthogonalization are my additions (beyond the three books used for Part 0), checked in `mathematics/part0_batch5.py` (section B).

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 6.3, pp. 367-375 (the SVD from $\mathbf A^{\mathsf T}\mathbf A$, singular vectors as bases of the four subspaces, rank-one pieces, the condition number and applications). The section "The SVD by hand", its figure and the exercises were added in the December 2026 rewrite; numbers from `Claude outputs/part0_strang_ch2.py` (section J).
