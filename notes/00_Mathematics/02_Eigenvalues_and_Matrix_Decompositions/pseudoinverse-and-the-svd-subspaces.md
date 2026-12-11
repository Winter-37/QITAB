---
id: pseudoinverse-and-the-svd-subspaces
title: The pseudoinverse and the four subspaces from the SVD
summary: The SVD A = UΣVᵀ gives orthonormal bases for all four fundamental subspaces at once, and A maps vᵢ to σᵢuᵢ. The pseudoinverse A⁺ = VΣ⁺Uᵀ inverts the invertible part, sending uᵢ back to vᵢ/σᵢ and the left nullspace to zero. x⁺ = A⁺b is the shortest of all least-squares solutions. For full column rank A⁺ = (AᵀA)⁻¹Aᵀ, and for full row rank A⁺ = Aᵀ(AAᵀ)⁻¹. AA⁺ and A⁺A are the projections onto the column space and the row space, and the four Penrose conditions characterize A⁺. Dropping tiny singular values (a truncated pseudoinverse) is how near-dependent bases are handled in canonical orthogonalization.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, pseudoinverse, moore-penrose, svd, four-fundamental-subspaces, minimum-norm, least-squares, rank-deficient, truncated-svd, canonical-orthogonalization, strang]
prerequisites: [polar-and-singular-value-decompositions, least-squares-and-the-normal-equations, orthogonal-subspaces-and-complements]
related: [four-fundamental-subspaces, projections-and-projection-matrices, basis-orthogonalization, diis-extrapolation, matrix-factorizations-summary]
key: pseudoinverse
order: 110
date: 2026-12-11
---

## Introduction

A square invertible matrix has an inverse. A rectangular or singular matrix does not, yet $\mathbf A\mathbf x=\mathbf b$ still deserves a best answer. When there is no exact solution, least squares gives one ([[least-squares-and-the-normal-equations]]). When there are many, the natural choice is the shortest. The **pseudoinverse** $\mathbf A^+$ delivers both at once, for every matrix, and the singular value decomposition shows exactly how.

**Why it matters in chemistry.** Overcomplete or nearly dependent basis sets make the overlap matrix singular or nearly so; canonical orthogonalization handles this by discarding small eigenvalues, which is a truncated pseudoinverse. DIIS extrapolation solves small least-squares systems that become ill-conditioned near convergence. Fitting with redundant parameters, and inverting response matrices with zero modes, need the same tool.

**The familiar picture.** Projecting a 3D object onto a wall loses depth. No inverse can recover the depth, but for any shadow one can choose the "simplest" object casting it: the one with no depth at all. That choice is the pseudoinverse.

**How this note gets there.** It reads the four subspaces from the SVD, defines $\mathbf A^+$, works simple examples, proves that $\mathbf A^+\mathbf b$ is the minimum-norm least-squares solution, relates $\mathbf A^+$ to the one-sided inverses of Chapter 1, lists the Penrose conditions, and ends with the truncated pseudoinverse.

## The four subspaces from the SVD

Write $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^{\mathsf T}$ ($m\times n$, rank $r$) with $\sigma_1\ge\dots\ge\sigma_r>0$ ([[polar-and-singular-value-decompositions]]). Then:

| subspace | orthonormal basis | dimension |
|---|---|---|
| row space $C(\mathbf A^{\mathsf T})$ | $\mathbf v_1,\dots,\mathbf v_r$ | $r$ |
| nullspace $N(\mathbf A)$ | $\mathbf v_{r+1},\dots,\mathbf v_n$ | $n-r$ |
| column space $C(\mathbf A)$ | $\mathbf u_1,\dots,\mathbf u_r$ | $r$ |
| left nullspace $N(\mathbf A^{\mathsf T})$ | $\mathbf u_{r+1},\dots,\mathbf u_m$ | $m-r$ |

and $\mathbf A\mathbf v_i=\sigma_i\mathbf u_i$ for $i\le r$, $\mathbf A\mathbf v_i=\mathbf 0$ for $i>r$. This is the complete picture of [[four-fundamental-subspaces]] and [[orthogonal-subspaces-and-complements]]: $\mathbf A$ carries the row space onto the column space, one orthonormal direction at a time with stretch $\sigma_i$, and kills the nullspace.

## Definition

Invert what can be inverted and send the rest to zero:

$$
\mathbf A^+=\mathbf V\boldsymbol\Sigma^+\mathbf U^{\mathsf T},\qquad\boldsymbol\Sigma^+=\operatorname{diag}\Bigl(\frac1{\sigma_1},\dots,\frac1{\sigma_r},0,\dots,0\Bigr)\ (n\times m).
\label{pseudoinverse}
$$

So $\mathbf A^+\mathbf u_i=\mathbf v_i/\sigma_i$ for $i\le r$ and $\mathbf A^+\mathbf u_i=\mathbf 0$ for $i>r$. If $\mathbf A$ is square and invertible, $\mathbf A^+=\mathbf A^{-1}$. For a diagonal matrix, invert the nonzero entries: $\operatorname{diag}(3,0,\tfrac12)^+=\operatorname{diag}(\tfrac13,0,2)$.

!!! example "Pseudoinverses of singular matrices"

    $\mathbf A=\begin{bmatrix}1&1\\1&1\end{bmatrix}=2\,\mathbf u\mathbf v^{\mathsf T}$ with $\mathbf u=\mathbf v=(1,1)/\sqrt2$, $\sigma_1=2$:
    $$
    \mathbf A^+=\tfrac12\mathbf v\mathbf u^{\mathsf T}=\frac14\begin{bmatrix}1&1\\1&1\end{bmatrix}.
    $$
    In general, for a rank-one $\mathbf A=\mathbf x\mathbf y^{\mathsf T}$, $\mathbf A^+=\mathbf y\mathbf x^{\mathsf T}/(\|\mathbf x\|^2\|\mathbf y\|^2)$; for $\begin{bmatrix}1&2\\2&4\end{bmatrix}$ this gives $\mathbf A^{\mathsf T}/25$. The nilpotent $\begin{bmatrix}0&1\\0&0\end{bmatrix}$ has pseudoinverse $\begin{bmatrix}0&0\\1&0\end{bmatrix}$.

## The minimum-norm least-squares solution

**Theorem.** Among all $\mathbf x$ that minimise $\|\mathbf A\mathbf x-\mathbf b\|$, the one of smallest length is $\mathbf x^+=\mathbf A^+\mathbf b$.

*Proof.* In the orthonormal bases, $\|\mathbf A\mathbf x-\mathbf b\|=\|\boldsymbol\Sigma\mathbf y-\mathbf c\|$ with $\mathbf y=\mathbf V^{\mathsf T}\mathbf x$, $\mathbf c=\mathbf U^{\mathsf T}\mathbf b$ (orthogonal matrices keep lengths). The error is $\sum_{i\le r}(\sigma_iy_i-c_i)^2+\sum_{i>r}c_i^2$. The second sum cannot be changed (that part of $\mathbf b$ lies in the left nullspace); the first vanishes for $y_i=c_i/\sigma_i$, $i\le r$. The remaining $y_i$, $i>r$ (nullspace components), do not affect the error, and $\|\mathbf x\|=\|\mathbf y\|$ is smallest when they are zero. That is $\mathbf y=\boldsymbol\Sigma^+\mathbf c$, i.e. $\mathbf x=\mathbf A^+\mathbf b$. $\square$

In words: $\mathbf x^+$ lies in the row space, with no nullspace part ([[orthogonal-subspaces-and-complements]]), and $\mathbf A\mathbf x^+$ is the projection of $\mathbf b$ onto the column space.

!!! example "A rank-deficient least-squares problem"

    $\mathbf A=\begin{bmatrix}1&1\\1&1\\1&1\end{bmatrix}$, $\mathbf b=(1,2,3)$. Every $\mathbf x$ with $x_1+x_2=2$ (the mean of $\mathbf b$) is a least-squares solution: $\mathbf A^{\mathsf T}\mathbf A$ is singular and the normal equations do not single one out. The pseudoinverse $\mathbf A^+=\tfrac16\begin{bmatrix}1&1&1\\1&1&1\end{bmatrix}$ gives $\mathbf x^+=(1,1)$, of length $\sqrt2$, shorter than, for example, $(2,0)$ of length 2. And $\mathbf A\mathbf x^+=(2,2,2)$ is the projection of $\mathbf b$.

## Full rank: the one-sided inverses again

- **Independent columns** ($r=n$): $\mathbf A^+=(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$, the left inverse of [[four-fundamental-subspaces]], and $\mathbf x^+$ is the ordinary least-squares solution. For $\mathbf A=\begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}$, $\mathbf A^+=\begin{bmatrix}\tfrac43&\tfrac13&-\tfrac23\\-\tfrac12&0&\tfrac12\end{bmatrix}$.
- **Independent rows** ($r=m$): $\mathbf A^+=\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$, a right inverse, and $\mathbf x^+$ is the shortest exact solution. For $\begin{bmatrix}1&0&0\\0&2&0\end{bmatrix}$ this is $\begin{bmatrix}1&0\\0&\tfrac12\\0&0\end{bmatrix}$: of all right inverses, the one with zero third row.

## Projections and the Penrose conditions

$$
\mathbf A\mathbf A^+=\sum_{i\le r}\mathbf u_i\mathbf u_i^{\mathsf T}=\text{projection onto }C(\mathbf A),\qquad
\mathbf A^+\mathbf A=\sum_{i\le r}\mathbf v_i\mathbf v_i^{\mathsf T}=\text{projection onto }C(\mathbf A^{\mathsf T}).
$$

For the $3\times2$ example, $\mathbf A\mathbf A^+=\tfrac13\mathbf J_3$ (all entries $\tfrac13$) and $\mathbf A^+\mathbf A=\tfrac12\mathbf J_2$. $\mathbf A^+$ is the unique matrix satisfying the four **Penrose conditions**

$$
\mathbf A\mathbf A^+\mathbf A=\mathbf A,\quad\mathbf A^+\mathbf A\mathbf A^+=\mathbf A^+,\quad(\mathbf A\mathbf A^+)^{\mathsf T}=\mathbf A\mathbf A^+,\quad(\mathbf A^+\mathbf A)^{\mathsf T}=\mathbf A^+\mathbf A ,
$$

which is why it is also called the Moore–Penrose inverse.

## The truncated pseudoinverse

In floating point, singular values are rarely exactly zero. $\begin{bmatrix}1&1\\1&1+10^{-8}\end{bmatrix}$ is invertible, with singular values $2$ and $5\times10^{-9}$, and its true inverse has entries near $10^8$, amplifying any noise in $\mathbf b$ by that factor. Treating every $\sigma_i$ below a threshold as zero gives a stable answer: with a relative cutoff $10^{-6}$, the pseudoinverse is $\tfrac14\begin{bmatrix}1&1\\1&1\end{bmatrix}$, the same as for the exactly singular matrix. Library routines (`numpy.linalg.pinv`, `scipy.linalg.pinv`) take such a cutoff. **Canonical orthogonalization** of an AO basis does the same with the overlap matrix: eigenvectors of $\mathbf S$ with eigenvalues below about $10^{-6}$ are dropped, and the rest scaled by $s_i^{-1/2}$ ([[basis-orthogonalization]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Using $(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$ when the columns are dependent.** $\mathbf A^{\mathsf T}\mathbf A$ is then singular; use the SVD.
    - **Expecting $\mathbf A^+\mathbf A=\mathbf I$ or $\mathbf A\mathbf A^+=\mathbf I$.** Each is only a projection unless the rank is full on that side.
    - **Thinking $(\mathbf A\mathbf B)^+=\mathbf B^+\mathbf A^+$ always.** It fails in general (it holds, for instance, when $\mathbf A$ has orthonormal columns or $\mathbf B$ orthonormal rows).
    - **Choosing the truncation threshold blindly.** Too small leaves noise amplification; too large discards real information.

## Where it leads

The full list of factorizations with the SVD and pseudoinverse in context is [[matrix-factorizations-summary]]. Basis-set linear dependence and canonical orthogonalization are [[basis-orthogonalization]]; DIIS and its regularisation are [[diis-extrapolation]].

## Check yourself

1. Find $\mathbf A^+$ for $\mathbf A=\begin{bmatrix}1&2\\2&4\end{bmatrix}$.
2. Find the pseudoinverse of the row $\begin{bmatrix}1&2\end{bmatrix}$ and the shortest solution of $x_1+2x_2=5$.
3. Check the four Penrose conditions for $\mathbf A=\begin{bmatrix}1&1\\1&1\end{bmatrix}$, $\mathbf A^+=\tfrac14\mathbf A$.
4. Show that $\mathbf x^+=\mathbf A^+\mathbf b$ is orthogonal to every vector in $N(\mathbf A)$.
5. What is $\mathbf A^+$ for $\mathbf A=\begin{bmatrix}0&1\\0&0\end{bmatrix}$? Verify $\mathbf A\mathbf A^+$ and $\mathbf A^+\mathbf A$ are projections.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Rank one, $\mathbf x=(1,2)$, $\mathbf y=(1,2)$: $\mathbf A^+=\mathbf A^{\mathsf T}/25=\tfrac1{25}\begin{bmatrix}1&2\\2&4\end{bmatrix}$.
2. $\begin{bmatrix}1&2\end{bmatrix}^+=\tfrac15\begin{bmatrix}1\\2\end{bmatrix}$; $\mathbf x^+=(1,2)$, length $\sqrt5$, the point of the line closest to the origin.
3. $\mathbf A^2=2\mathbf A$, so $\mathbf A\mathbf A^+=\tfrac14\mathbf A^2=\tfrac12\mathbf A$ (symmetric), $\mathbf A\mathbf A^+\mathbf A=\tfrac12\mathbf A^2=\mathbf A$, and $\mathbf A^+\mathbf A\mathbf A^+=\tfrac1{16}\mathbf A^3=\tfrac14\mathbf A=\mathbf A^+$.
4. $\mathbf x^+=\mathbf V\boldsymbol\Sigma^+\mathbf U^{\mathsf T}\mathbf b$ is a combination of $\mathbf v_1,\dots,\mathbf v_r$, which span the row space, orthogonal to $N(\mathbf A)$.
5. $\mathbf A^+=\begin{bmatrix}0&0\\1&0\end{bmatrix}$; $\mathbf A\mathbf A^+=\begin{bmatrix}1&0\\0&0\end{bmatrix}$ and $\mathbf A^+\mathbf A=\begin{bmatrix}0&0\\0&1\end{bmatrix}$, both projections.

</details>

## Summary

- SVD bases: $\mathbf v_{1..r}$ row space, $\mathbf v_{r+1..n}$ nullspace, $\mathbf u_{1..r}$ column space, $\mathbf u_{r+1..m}$ left nullspace.
- $\mathbf A^+=\mathbf V\boldsymbol\Sigma^+\mathbf U^{\mathsf T}$: invert the nonzero $\sigma_i$.
- $\mathbf x^+=\mathbf A^+\mathbf b$ is the shortest least-squares solution; it lies in the row space.
- Full column rank: $(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$; full row rank: $\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$.
- $\mathbf A\mathbf A^+$, $\mathbf A^+\mathbf A$ are projections; Penrose conditions; truncate tiny $\sigma_i$ in practice.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 6.3, pp. 367-375 (the SVD and the four subspaces, the pseudoinverse $\mathbf A^+=\mathbf V\boldsymbol\Sigma^+\mathbf U^{\mathsf T}$, the minimum-length least-squares solution, $\mathbf A\mathbf A^+$ and $\mathbf A^+\mathbf A$ as projections).

The examples, the truncated-pseudoinverse demonstration and the chemistry remarks are this note's own; the Penrose conditions are standard and checked numerically here. All numbers come from `Claude outputs/part0_strang_ch2.py` (section K).
