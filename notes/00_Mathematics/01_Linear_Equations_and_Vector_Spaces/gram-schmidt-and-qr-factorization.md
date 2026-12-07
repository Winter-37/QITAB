---
id: gram-schmidt-and-qr-factorization
title: Orthogonal matrices, Gram–Schmidt and A = QR
summary: Orthonormal vectors are the best basis. With them as the columns of Q (QᵀQ = I), coordinates are dot products, the projection is QQᵀ, least squares is x̂ = Qᵀb, and lengths and angles are preserved. A square Q is an orthogonal matrix, Q⁻¹ = Qᵀ; rotations, permutations and Householder reflections I − 2uuᵀ are examples. Gram–Schmidt turns independent vectors into orthonormal ones by subtracting projections onto the earlier vectors and normalising. Recording the steps gives A = QR with R upper triangular, rᵢⱼ = qᵢᵀaⱼ, which solves least squares by Rx̂ = Qᵀb. Classical Gram–Schmidt loses orthogonality for nearly dependent columns; modified Gram–Schmidt and Householder QR do much better. Applied to 1, x, x², x³ on [−1, 1], Gram–Schmidt produces the Legendre polynomials.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, orthonormal, orthogonal-matrix, gram-schmidt, qr-factorization, householder, modified-gram-schmidt, legendre-polynomials, least-squares, orthogonalization, strang]
prerequisites: [projections-and-projection-matrices, least-squares-and-the-normal-equations]
related: [orthonormal-functions-and-operators, basis-orthogonalization, givens-rotations-and-householder-reflections, classical-orthogonal-polynomials, davidson-and-jacobi-davidson-methods, change-of-basis, unitary-matrices-exponential-logarithm, band-matrices-and-the-second-difference-matrix]
key: qr
order: 200
date: 2026-12-07
---

## Introduction

Every subspace has many bases, and some are much better than others. The best are **orthonormal**: mutually perpendicular unit vectors. With them, coordinates are plain dot products, projections need no matrix inverse, and rounding errors do not grow. This note shows what orthonormal bases buy, and how to build one from any basis by the **Gram–Schmidt process**, whose bookkeeping is the factorization $\mathbf A=\mathbf Q\mathbf R$.

**Why it matters in chemistry.** Basis functions centred on atoms overlap, so they are not orthonormal. Every calculation must orthogonalise them, explicitly or inside the solver. Davidson diagonalization orthogonalises each new trial vector against the old ones, and orthogonal polynomials, Fourier modes and canonical orbitals are all orthonormal sets. How the orthogonalization is done (in which order, by which algorithm) affects both the result and its numerical accuracy.

**The familiar picture.** Axes at right angles: to find how far east a point is, read the east coordinate and ignore the north one. With skewed axes, the two readings interfere and must be untangled by solving equations ([[change-of-basis]]). Gram–Schmidt straightens skewed axes one at a time.

**How this note gets there.** It defines orthonormal columns and orthogonal matrices and lists what they preserve, shows that coordinates, projections and least squares simplify, describes Gram–Schmidt and works it by hand, reads off $\mathbf A=\mathbf Q\mathbf R$, compares the numerical behaviour of three QR algorithms, and applies Gram–Schmidt to polynomials.

## Orthonormal columns and orthogonal matrices

Vectors $\mathbf q_1,\dots,\mathbf q_n$ are **orthonormal** if

$$
\mathbf q_i^{\mathsf T}\mathbf q_j=\delta_{ij}\qquad(0\text{ for }i\ne j,\ 1\text{ for }i=j).
$$

As the columns of an $m\times n$ matrix $\mathbf Q$, this reads $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I_n$. If $\mathbf Q$ is **square**, then $\mathbf Q^{\mathsf T}$ is its inverse; such a $\mathbf Q$ is called an **orthogonal matrix** (the name is traditional; "orthonormal matrix" would be more accurate), and then $\mathbf Q\mathbf Q^{\mathsf T}=\mathbf I$ as well, so its rows are orthonormal too. The complex analogue, $\mathbf U^\dagger\mathbf U=\mathbf I$, is a unitary matrix.

**Examples.**

- Rotations $\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix}$ and every permutation matrix.
- **Householder reflections** $\mathbf H=\mathbf I-2\mathbf u\mathbf u^{\mathsf T}$ with $\|\mathbf u\|=1$. They reflect in the plane perpendicular to $\mathbf u$, and are symmetric and orthogonal: $\mathbf H^{\mathsf T}\mathbf H=\mathbf I-4\mathbf u\mathbf u^{\mathsf T}+4\mathbf u(\mathbf u^{\mathsf T}\mathbf u)\mathbf u^{\mathsf T}=\mathbf I$. For $\mathbf u=\tfrac13(1,2,2)$,
  $$
  \mathbf H=\frac19\begin{bmatrix}7&-4&-4\\-4&1&-8\\-4&-8&1\end{bmatrix},\qquad\mathbf H\begin{bmatrix}1\\2\\2\end{bmatrix}=-\begin{bmatrix}1\\2\\2\end{bmatrix}.
  $$

**What $\mathbf Q$ preserves.** For any $\mathbf Q$ with orthonormal columns,

$$
(\mathbf Q\mathbf x)^{\mathsf T}(\mathbf Q\mathbf y)=\mathbf x^{\mathsf T}\mathbf Q^{\mathsf T}\mathbf Q\mathbf y=\mathbf x^{\mathsf T}\mathbf y,\qquad\|\mathbf Q\mathbf x\|=\|\mathbf x\| .
$$

Lengths and angles are unchanged. This is why computations with orthogonal matrices do not magnify rounding errors.

## Why orthonormal bases are convenient

**Coordinates are dot products.** If $\mathbf q_1,\dots,\mathbf q_n$ are an orthonormal basis of $\mathbb R^n$, then $\mathbf b=\sum_i(\mathbf q_i^{\mathsf T}\mathbf b)\,\mathbf q_i$: take the dot product of $\mathbf b=\sum c_i\mathbf q_i$ with $\mathbf q_j$, and every term but one vanishes. In matrix form, $\mathbf Q\mathbf c=\mathbf b$ is solved by $\mathbf c=\mathbf Q^{\mathsf T}\mathbf b$; no elimination is needed.

**Projection is $\mathbf Q\mathbf Q^{\mathsf T}$.** With $\mathbf A=\mathbf Q$ in $\mathbf P=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$ ([[projections-and-projection-matrices]]), the middle factor is $\mathbf I$:

$$
\mathbf P=\mathbf Q\mathbf Q^{\mathsf T}=\mathbf q_1\mathbf q_1^{\mathsf T}+\dots+\mathbf q_n\mathbf q_n^{\mathsf T},
$$

the sum of the projections onto the separate lines. With $\mathbf q_1=\tfrac13(1,2,2)$ and $\mathbf q_2=\tfrac13(2,1,-2)$, $\mathbf b=(1,1,1)$ has $\mathbf q_1^{\mathsf T}\mathbf b=\tfrac53$ and $\mathbf q_2^{\mathsf T}\mathbf b=\tfrac13$, so $\mathbf p=\tfrac53\mathbf q_1+\tfrac13\mathbf q_2=\tfrac19(7,11,8)$.

**Least squares is $\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$.** The normal equations $\mathbf Q^{\mathsf T}\mathbf Q\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$ have $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$.

For skewed bases, none of this holds: the projections onto separate non-orthogonal lines do not add up to the projection onto their span.

## The Gram–Schmidt process

Given independent $\mathbf a,\mathbf b,\mathbf c,\dots$, produce orthonormal $\mathbf q_1,\mathbf q_2,\mathbf q_3,\dots$ spanning the same spaces step by step:

1. $\mathbf q_1=\mathbf a/\|\mathbf a\|$.
2. Remove from $\mathbf b$ its component along $\mathbf q_1$: $\mathbf B=\mathbf b-(\mathbf q_1^{\mathsf T}\mathbf b)\mathbf q_1$, then $\mathbf q_2=\mathbf B/\|\mathbf B\|$.
3. Remove from $\mathbf c$ its components along $\mathbf q_1$ and $\mathbf q_2$: $\mathbf C=\mathbf c-(\mathbf q_1^{\mathsf T}\mathbf c)\mathbf q_1-(\mathbf q_2^{\mathsf T}\mathbf c)\mathbf q_2$, then $\mathbf q_3=\mathbf C/\|\mathbf C\|$.

and so on. Each subtracted term is a projection, so what remains is perpendicular to the earlier $\mathbf q$'s: $\mathbf q_1^{\mathsf T}\mathbf B=\mathbf q_1^{\mathsf T}\mathbf b-(\mathbf q_1^{\mathsf T}\mathbf b)(\mathbf q_1^{\mathsf T}\mathbf q_1)=0$. $\mathbf B$ is never zero, because $\mathbf b$ is not a multiple of $\mathbf a$ (independence).

![One Gram–Schmidt step in the plane: b is split into its projection p = (q₁ᵀb) q₁ along a and the remainder b − p, which is perpendicular to a; normalising the remainder gives q₂.](gram-schmidt-step.png)

!!! example "Gram–Schmidt by hand"

    $\mathbf a=(1,1,0)$, $\mathbf b=(1,0,1)$, $\mathbf c=(0,1,1)$.

    - $\mathbf q_1=\tfrac1{\sqrt2}(1,1,0)$.
    - $\mathbf q_1^{\mathsf T}\mathbf b=\tfrac1{\sqrt2}$, so $\mathbf B=(1,0,1)-\tfrac12(1,1,0)=(\tfrac12,-\tfrac12,1)$ and $\mathbf q_2=\tfrac1{\sqrt6}(1,-1,2)$.
    - $\mathbf q_1^{\mathsf T}\mathbf c=\tfrac1{\sqrt2}$ and $\mathbf q_2^{\mathsf T}\mathbf c=\tfrac1{\sqrt6}$, so
      $$
      \mathbf C=(0,1,1)-\tfrac12(1,1,0)-\tfrac16(1,-1,2)=\left(-\tfrac23,\tfrac23,\tfrac23\right),\qquad\mathbf q_3=\tfrac1{\sqrt3}(-1,1,1).
      $$

    Check: $\mathbf q_1^{\mathsf T}\mathbf q_2=\tfrac{1-1}{\sqrt{12}}=0$, $\mathbf q_1^{\mathsf T}\mathbf q_3=0$, $\mathbf q_2^{\mathsf T}\mathbf q_3=\tfrac{-1-1+2}{\sqrt{18}}=0$.

The result depends on the order of the input vectors: $\mathbf q_1$ always points along the first one.

## $\mathbf A=\mathbf Q\mathbf R$

Reverse the steps: each original vector is a combination of the $\mathbf q$'s found so far,

$$
\mathbf a=(\mathbf q_1^{\mathsf T}\mathbf a)\mathbf q_1,\qquad
\mathbf b=(\mathbf q_1^{\mathsf T}\mathbf b)\mathbf q_1+(\mathbf q_2^{\mathsf T}\mathbf b)\mathbf q_2,\qquad
\mathbf c=(\mathbf q_1^{\mathsf T}\mathbf c)\mathbf q_1+(\mathbf q_2^{\mathsf T}\mathbf c)\mathbf q_2+(\mathbf q_3^{\mathsf T}\mathbf c)\mathbf q_3 .
$$

In matrix form, with $\mathbf A=[\mathbf a\ \mathbf b\ \mathbf c]$,

$$
\mathbf A=\mathbf Q\mathbf R,\qquad
\mathbf R=\mathbf Q^{\mathsf T}\mathbf A=\begin{bmatrix}\mathbf q_1^{\mathsf T}\mathbf a&\mathbf q_1^{\mathsf T}\mathbf b&\mathbf q_1^{\mathsf T}\mathbf c\\0&\mathbf q_2^{\mathsf T}\mathbf b&\mathbf q_2^{\mathsf T}\mathbf c\\0&0&\mathbf q_3^{\mathsf T}\mathbf c\end{bmatrix}.
\label{qr}
$$

$\mathbf R$ is **upper triangular** because column $j$ of $\mathbf A$ is a combination of $\mathbf q_1,\dots,\mathbf q_j$ only, so $\mathbf q_i^{\mathsf T}\mathbf a_j=0$ for $i>j$. Its diagonal entries are the lengths $\|\mathbf a\|,\|\mathbf B\|,\|\mathbf C\|$, all positive. For the example,

$$
\mathbf R=\begin{bmatrix}\sqrt2&\tfrac1{\sqrt2}&\tfrac1{\sqrt2}\\0&\tfrac{\sqrt6}2&\tfrac1{\sqrt6}\\0&0&\tfrac2{\sqrt3}\end{bmatrix}\approx\begin{bmatrix}1.414&0.707&0.707\\0&1.225&0.408\\0&0&1.155\end{bmatrix},
$$

and $r_{11}r_{22}r_{33}=\sqrt2\cdot\tfrac{\sqrt6}2\cdot\tfrac2{\sqrt3}=2=|\det\mathbf A|$, since $\det\mathbf Q=\pm1$.

**Every $m\times n$ matrix with independent columns factors as $\mathbf A=\mathbf Q\mathbf R$**, with $\mathbf Q$ ($m\times n$) having orthonormal columns and $\mathbf R$ ($n\times n$) upper triangular and invertible. This is the third great factorization, after $\mathbf A=\mathbf L\mathbf U$ ([[lu-factorization-and-row-exchanges]]) and before the eigenvalue factorizations. For least squares, $\mathbf A^{\mathsf T}\mathbf A=\mathbf R^{\mathsf T}\mathbf Q^{\mathsf T}\mathbf Q\mathbf R=\mathbf R^{\mathsf T}\mathbf R$, and the normal equations become $\mathbf R\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$, solved by back substitution ([[least-squares-and-the-normal-equations]]).

## Gram–Schmidt in floating point

In exact arithmetic the order of the subtractions does not matter. In floating point it does. **Classical** Gram–Schmidt computes every coefficient $\mathbf q_i^{\mathsf T}\mathbf c$ from the original $\mathbf c$. **Modified** Gram–Schmidt subtracts each projection immediately and computes the next coefficient from the partly cleaned vector. **Householder QR** builds $\mathbf Q$ as a product of reflections $\mathbf I-2\mathbf u\mathbf u^{\mathsf T}$, each orthogonal by construction. The loss of orthogonality $\|\mathbf Q^{\mathsf T}\mathbf Q-\mathbf I\|$ for the nearly dependent columns of Hilbert matrices ([[band-matrices-and-the-second-difference-matrix]]):

| $n$ | condition number | classical GS | modified GS | Householder |
|---|---|---|---|---|
| 6 | $1.5\times10^{7}$ | $3\times10^{-4}$ | $1\times10^{-9}$ | $9\times10^{-16}$ |
| 8 | $1.5\times10^{10}$ | 1.4 | $4\times10^{-7}$ | $7\times10^{-16}$ |
| 10 | $1.6\times10^{13}$ | 3.5 | $3\times10^{-4}$ | $1\times10^{-15}$ |

Classical Gram–Schmidt has lost orthogonality completely by $n=8$; modified Gram–Schmidt loses it gradually (in proportion to the condition number); Householder keeps it to machine precision. Library QR routines use Householder reflections ([[givens-rotations-and-householder-reflections]]). When Gram–Schmidt is used anyway (as in Davidson's method), it is applied twice ("reorthogonalization") to restore accuracy.

## Gram–Schmidt for functions: Legendre polynomials

Functions on $[-1,1]$ have the inner product $\langle f,g\rangle=\int_{-1}^1f(x)g(x)\,dx$ ([[orthonormal-functions-and-operators]]). The powers $1,x,x^2,x^3$ are independent but not orthogonal ($\langle1,x^2\rangle=\tfrac23$). Gram–Schmidt (without normalising) gives

$$
1,\qquad x,\qquad x^2-\tfrac13,\qquad x^3-\tfrac35x .
$$

For example, $x^2-\frac{\langle x^2,1\rangle}{\langle1,1\rangle}1-\frac{\langle x^2,x\rangle}{\langle x,x\rangle}x=x^2-\frac{2/3}{2}-0$. Scaled so that their value at $x=1$ is 1, these are the **Legendre polynomials** $P_0=1$, $P_1=x$, $P_2=\tfrac12(3x^2-1)$, $P_3=\tfrac12(5x^3-3x)$, which reappear in the angular parts of atomic orbitals ([[classical-orthogonal-polynomials]]).

**In chemistry.** Gram–Schmidt applied to overlapping atomic orbitals ("Schmidt orthogonalization") keeps the first function unchanged and distorts the later ones more and more. The result depends on the arbitrary ordering. Symmetric (Löwdin) orthogonalization, $\mathbf S^{-1/2}$, treats all functions alike and changes each as little as possible ([[basis-orthogonalization]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Normalising before subtracting, or forgetting to normalise.** Subtract projections onto *unit* vectors $\mathbf q_i$ (or divide by $\mathbf q_i^{\mathsf T}\mathbf q_i$), then normalise the remainder.
    - **Projecting onto the original vectors instead of the $\mathbf q$'s.** $\mathbf c-(\text{proj onto }\mathbf a)-(\text{proj onto }\mathbf b)$ is not perpendicular to both unless $\mathbf a\perp\mathbf b$.
    - **Assuming $\mathbf Q\mathbf Q^{\mathsf T}=\mathbf I$ for rectangular $\mathbf Q$.** Only $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$; $\mathbf Q\mathbf Q^{\mathsf T}$ is a projection.
    - **Using classical Gram–Schmidt on nearly dependent vectors.** Use modified Gram–Schmidt with reorthogonalization, or Householder.
    - **Forgetting that the result depends on order.** Different orderings give different orthonormal bases of the same space.

## Where it leads

Infinite orthonormal sets of functions, Fourier series and the Dirac delta are in [[orthonormal-functions-and-operators]]. Orthogonal and unitary matrices as exponentials of antisymmetric generators are [[unitary-matrices-exponential-logarithm]]; the QR factorization is also the engine of the QR eigenvalue algorithm ([[givens-rotations-and-householder-reflections]]).

## Check yourself

1. Apply Gram–Schmidt to $(1,0,1)$ and $(1,1,1)$, and write $\mathbf A=\mathbf Q\mathbf R$.
2. Show that $\mathbf H=\mathbf I-2\mathbf u\mathbf u^{\mathsf T}$ (unit $\mathbf u$) satisfies $\mathbf H\mathbf u=-\mathbf u$ and $\mathbf H\mathbf v=\mathbf v$ for $\mathbf v\perp\mathbf u$.
3. Show that an orthogonal matrix that is upper triangular must be diagonal (with entries $\pm1$).
4. If $\mathbf A=\mathbf Q\mathbf R$, find a simple formula for the projection onto $C(\mathbf A)$.
5. Continue the Legendre construction: check that $x^3-\tfrac35x$ is orthogonal to $1$, $x$ and $x^2-\tfrac13$ on $[-1,1]$.
6. Find the closest straight line $C+Dx$ to $x^2$ on $[-1,1]$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf q_1=\tfrac1{\sqrt2}(1,0,1)$; $\mathbf q_1^{\mathsf T}(1,1,1)=\sqrt2$, so $\mathbf B=(1,1,1)-(1,0,1)=(0,1,0)=\mathbf q_2$. $\mathbf R=\begin{bmatrix}\sqrt2&\sqrt2\\0&1\end{bmatrix}$.
2. $\mathbf H\mathbf u=\mathbf u-2\mathbf u(\mathbf u^{\mathsf T}\mathbf u)=-\mathbf u$; $\mathbf H\mathbf v=\mathbf v-2\mathbf u(\mathbf u^{\mathsf T}\mathbf v)=\mathbf v$.
3. $\mathbf Q^{-1}=\mathbf Q^{\mathsf T}$ is lower triangular, but the inverse of an upper triangular matrix is upper triangular, so $\mathbf Q^{\mathsf T}$ is both: diagonal. Unit columns force entries $\pm1$.
4. $\mathbf P=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}=\mathbf Q\mathbf R(\mathbf R^{\mathsf T}\mathbf R)^{-1}\mathbf R^{\mathsf T}\mathbf Q^{\mathsf T}=\mathbf Q\mathbf Q^{\mathsf T}$.
5. The products with $1$ and $x^2-\tfrac13$ are integrals of odd functions over $[-1,1]$, so zero. With $x$: $\int_{-1}^1(x^4-\tfrac35x^2)dx=\tfrac25-\tfrac35\cdot\tfrac23=0$.
6. Project onto the orthogonal basis $1,x$: $C=\frac{\langle x^2,1\rangle}{\langle1,1\rangle}=\frac{2/3}{2}=\frac13$, $D=\frac{\langle x^2,x\rangle}{\langle x,x\rangle}=0$. The line is $y=\tfrac13$.

</details>

## Summary

- Orthonormal columns: $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$; square $\mathbf Q$: $\mathbf Q^{-1}=\mathbf Q^{\mathsf T}$; lengths and angles preserved.
- Coordinates $\mathbf c=\mathbf Q^{\mathsf T}\mathbf b$; projection $\mathbf Q\mathbf Q^{\mathsf T}$; least squares $\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$.
- Gram–Schmidt: subtract projections onto earlier $\mathbf q$'s, then normalise.
- $\mathbf A=\mathbf Q\mathbf R$, $r_{ij}=\mathbf q_i^{\mathsf T}\mathbf a_j$, $\mathbf R$ upper triangular; least squares by $\mathbf R\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$.
- Numerically: Householder > modified GS > classical GS.
- Functions: Gram–Schmidt on powers of $x$ gives Legendre polynomials.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 3.4, pp. 195-210 (orthonormal vectors and orthogonal matrices, rectangular $\mathbf Q$ and projections $\mathbf Q\mathbf Q^{\mathsf T}$, the Gram–Schmidt process, $\mathbf A=\mathbf Q\mathbf R$, modified Gram–Schmidt, Gram–Schmidt for functions and the Legendre polynomials); Problems 3.4.5, 3.4.11, 3.4.18, 3.4.24 and 3.4.25 are the models for exercises 2-6.

The worked examples and the floating-point comparison on Hilbert matrices (computed here with NumPy; Householder via `numpy.linalg.qr`) are this note's own. All numbers come from `Claude outputs/part0_strang_batch5.py` (section D), which also draws the figure.
