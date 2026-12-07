---
id: inverses-and-transposes
title: Inverse matrices, transposes and symmetric matrices
summary: The inverse of a square matrix A is the matrix A⁻¹ with A⁻¹A = AA⁻¹ = I; it exists exactly when elimination finds n nonzero pivots, it is unique, and a one-sided inverse of a square matrix is automatically two-sided. (AB)⁻¹ = B⁻¹A⁻¹. Gauss–Jordan elimination on [A | I] produces [I | A⁻¹] in about n³ operations, three times the cost of LU, which is why one solves instead of inverting. The transpose flips a matrix across its diagonal; (AB)ᵀ = BᵀAᵀ, (A⁻¹)ᵀ = (Aᵀ)⁻¹ and (Ax)·y = x·(Aᵀy). Symmetric matrices (Aᵀ = A) include every RᵀR, whose entries are dot products of the columns of R, and factor as A = LDLᵀ. Permutation matrices satisfy P⁻¹ = Pᵀ. Block elimination gives the Schur complement and the inverse of a 2×2 block matrix.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, inverse-matrix, gauss-jordan, transpose, symmetric-matrix, gram-matrix, ldlt, permutation-matrix, schur-complement, block-inverse, invertibility, strang]
prerequisites: [lu-factorization-and-row-exchanges]
related: [matrices-and-determinants, band-matrices-and-the-second-difference-matrix, dirac-notation, cholesky-and-generalized-eigenproblem, basis-orthogonalization, four-fundamental-subspaces, neumann-series-and-operator-expansions, matrix-calculus]
key: productinverse
order: 60
date: 2026-12-07
---

## Introduction

For an ordinary number $a\ne0$ the equation $ax=b$ is solved by dividing: $x=a^{-1}b$. Matrices cannot be divided, but many of them have an **inverse**, a matrix $\mathbf A^{-1}$ that undoes $\mathbf A$ the way $1/a$ undoes multiplication by $a$. When it exists, $\mathbf A\mathbf x=\mathbf b$ has the single solution $\mathbf x=\mathbf A^{-1}\mathbf b$. Inverses appear throughout quantum chemistry in formulas: the orthogonalizer $\mathbf S^{-1/2}$, the resolvent $(E-\mathbf H)^{-1}$ of perturbation theory and Green's functions, and the response $\mathbf x=-\mathbf A^{-1}\mathbf b$ of coupled-perturbed equations.

**The catch.** Not every square matrix has an inverse, just as 0 has no reciprocal; the matrices without one are exactly the singular matrices of [[geometry-of-linear-equations]]. And even when the inverse exists, *computing* it is almost never the best way to solve equations: it costs three times as much as the [[lu-factorization-and-row-exchanges|LU factorization]] and is less accurate. The inverse is a tool for thinking and for formulas; the LU factors are the tool for computing.

**The transpose.** The second operation of this note is much simpler. The **transpose** $\mathbf A^{\mathsf T}$ flips a matrix across its main diagonal, so rows become columns. It is the matrix version of moving a factor from one side of a dot product to the other, and it singles out the **symmetric** matrices, $\mathbf A^{\mathsf T}=\mathbf A$, which are the most important class in physics: overlap matrices, Fock matrices, Hessians and density matrices are all symmetric (or their complex cousins, Hermitian).

**How this note gets there.** It defines the inverse and proves its basic properties, derives the $2\times2$ formula, shows how to invert products, computes an inverse by Gauss–Jordan elimination, and proves that "invertible" means "$n$ pivots". It then defines the transpose, proves its rules, studies symmetric matrices and $\mathbf R^{\mathsf T}\mathbf R$, shows that symmetric matrices factor as $\mathbf L\mathbf D\mathbf L^{\mathsf T}$, and ends with block matrices and the Schur complement, mistakes, exercises and a summary.

## The inverse: definition and first facts

**Definition.** A square $n\times n$ matrix $\mathbf A$ is **invertible** if there is a matrix $\mathbf A^{-1}$ with

$$
\mathbf A^{-1}\mathbf A=\mathbf I\qquad\text{and}\qquad\mathbf A\mathbf A^{-1}=\mathbf I .
\label{inverse}
$$

A matrix that is not invertible is **singular**. Only square matrices are considered here; rectangular matrices can have one-sided inverses, which come up in [[four-fundamental-subspaces]].

**Fact 1: an inverse is unique.** Suppose $\mathbf B\mathbf A=\mathbf I$ and $\mathbf A\mathbf C=\mathbf I$. Then, by associativity,

$$
\mathbf B=\mathbf B\mathbf I=\mathbf B(\mathbf A\mathbf C)=(\mathbf B\mathbf A)\mathbf C=\mathbf I\mathbf C=\mathbf C .
$$

So a left inverse and a right inverse must be the same matrix, and there can be only one.

**Fact 2: the solution of $\mathbf A\mathbf x=\mathbf b$.** If $\mathbf A$ is invertible, multiply $\mathbf A\mathbf x=\mathbf b$ on the left by $\mathbf A^{-1}$: $\mathbf x=\mathbf A^{-1}\mathbf b$. There is exactly one solution for every $\mathbf b$.

**Fact 3: a test for singularity.** If $\mathbf A\mathbf x=\mathbf 0$ for some $\mathbf x\ne\mathbf 0$, then $\mathbf A$ has no inverse: an inverse would give $\mathbf x=\mathbf A^{-1}\mathbf 0=\mathbf 0$. For example $\begin{bmatrix}1&2\\2&4\end{bmatrix}\begin{bmatrix}2\\-1\end{bmatrix}=\begin{bmatrix}0\\0\end{bmatrix}$, so this matrix is singular. (Its second column is twice the first.)

## The $2\times2$ inverse

Look for $\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}$ by trying a matrix that "swaps and negates": multiply

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}
=\begin{bmatrix}ad-bc&-ab+ba\\cd-dc&-cb+da\end{bmatrix}=(ad-bc)\,\mathbf I .
$$

Dividing by the number $ad-bc$ (when it is not zero) gives the inverse:

$$
\begin{bmatrix}a&b\\c&d\end{bmatrix}^{-1}=\frac{1}{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}.
\label{twobytwo}
$$

The number $ad-bc$ is the **determinant**. The matrix is invertible exactly when $ad-bc\ne0$; when $ad-bc=0$ the two columns are parallel and the matrix is singular.

!!! example "By hand"

    $\begin{bmatrix}3&1\\5&2\end{bmatrix}$: $ad-bc=6-5=1$, so the inverse is $\begin{bmatrix}2&-1\\-5&3\end{bmatrix}$. Check: $\begin{bmatrix}3&1\\5&2\end{bmatrix}\begin{bmatrix}2&-1\\-5&3\end{bmatrix}=\begin{bmatrix}6-5&-3+3\\10-10&-5+6\end{bmatrix}=\mathbf I$.

**Diagonal matrices** are inverted entry by entry: $\mathrm{diag}(d_1,\dots,d_n)^{-1}=\mathrm{diag}(1/d_1,\dots,1/d_n)$, provided no $d_i$ is zero. **Elimination matrices** are inverted by changing the sign of the off-diagonal entry ([[lu-factorization-and-row-exchanges]]).

## The inverse of a product

If $\mathbf A$ and $\mathbf B$ are invertible, so is $\mathbf A\mathbf B$, and

$$
(\mathbf A\mathbf B)^{-1}=\mathbf B^{-1}\mathbf A^{-1}.
\label{productinverse}
$$

**Proof.** Multiply, using associativity to move the brackets: $(\mathbf A\mathbf B)(\mathbf B^{-1}\mathbf A^{-1})=\mathbf A(\mathbf B\mathbf B^{-1})\mathbf A^{-1}=\mathbf A\mathbf I\mathbf A^{-1}=\mathbf I$, and the same in the other order. $\square$

The order reverses, for the reason socks and shoes do: if $\mathbf B$ acts first and $\mathbf A$ second, undoing them means undoing $\mathbf A$ first. For three factors, $(\mathbf A\mathbf B\mathbf C)^{-1}=\mathbf C^{-1}\mathbf B^{-1}\mathbf A^{-1}$. This is exactly how $\mathbf L$ was built from the inverses of the elimination matrices.

!!! example "The order matters"

    $\mathbf A=\begin{bmatrix}1&2\\0&1\end{bmatrix}$, $\mathbf B=\begin{bmatrix}1&0\\3&1\end{bmatrix}$, $\mathbf A\mathbf B=\begin{bmatrix}7&2\\3&1\end{bmatrix}$ with determinant 1, so $(\mathbf A\mathbf B)^{-1}=\begin{bmatrix}1&-2\\-3&7\end{bmatrix}$. Indeed $\mathbf B^{-1}\mathbf A^{-1}=\begin{bmatrix}1&0\\-3&1\end{bmatrix}\begin{bmatrix}1&-2\\0&1\end{bmatrix}=\begin{bmatrix}1&-2\\-3&7\end{bmatrix}$, while the wrong order gives $\mathbf A^{-1}\mathbf B^{-1}=\begin{bmatrix}7&-2\\-3&1\end{bmatrix}$.

**There is no formula for $(\mathbf A+\mathbf B)^{-1}$** in general. The sum of two invertible matrices may even be singular ($\mathbf I+(-\mathbf I)=\mathbf 0$). Expansions such as $(\mathbf I-\mathbf X)^{-1}=\mathbf I+\mathbf X+\mathbf X^2+\dots$ hold only under conditions ([[neumann-series-and-operator-expansions]]).

## Computing the inverse: Gauss–Jordan elimination

$\mathbf A\mathbf A^{-1}=\mathbf I$ read column by column says: column $j$ of $\mathbf A^{-1}$ is the solution $\mathbf x_j$ of $\mathbf A\mathbf x_j=\mathbf e_j$, where $\mathbf e_j$ is column $j$ of $\mathbf I$. So finding $\mathbf A^{-1}$ means solving $n$ systems with the same matrix. **Gauss–Jordan elimination** solves them all at once by working on the wide matrix $[\mathbf A\mid\mathbf I]$: eliminate below the pivots (forward), then *above* them (backward), then divide each row by its pivot. When the left half has become $\mathbf I$, the right half is $\mathbf A^{-1}$.

!!! example "Gauss–Jordan on a $3\times3$ matrix"

    $$
    \mathbf A=\begin{bmatrix}1&1&0\\1&2&1\\0&1&2\end{bmatrix}.
    $$

    *Forward.* $R_2-R_1$, then $R_3-R_2$:
    $$
    \left[\begin{array}{rrr|rrr}1&1&0&1&0&0\\1&2&1&0&1&0\\0&1&2&0&0&1\end{array}\right]
    \to
    \left[\begin{array}{rrr|rrr}1&1&0&1&0&0\\0&1&1&-1&1&0\\0&1&2&0&0&1\end{array}\right]
    \to
    \left[\begin{array}{rrr|rrr}1&1&0&1&0&0\\0&1&1&-1&1&0\\0&0&1&1&-1&1\end{array}\right].
    $$
    The left half is now $\mathbf U$ (pivots 1, 1, 1) and the right half is $\mathbf L^{-1}$.

    *Backward.* $R_2-R_3$, then $R_1-R_2$:
    $$
    \to
    \left[\begin{array}{rrr|rrr}1&1&0&1&0&0\\0&1&0&-2&2&-1\\0&0&1&1&-1&1\end{array}\right]
    \to
    \left[\begin{array}{rrr|rrr}1&0&0&3&-2&1\\0&1&0&-2&2&-1\\0&0&1&1&-1&1\end{array}\right].
    $$
    The pivots are all 1, so no division is needed, and
    $$
    \mathbf A^{-1}=\begin{bmatrix}3&-2&1\\-2&2&-1\\1&-1&1\end{bmatrix}.
    $$
    Check one entry of $\mathbf A\mathbf A^{-1}$: row 2 times column 1 is $1\cdot3+2\cdot(-2)+1\cdot1=0$, as it should be.

**Why it works.** Every step is a multiplication on the left by an elementary matrix: an elimination matrix, a row exchange, or a diagonal matrix that divides rows by pivots. The whole process multiplies $[\mathbf A\mid\mathbf I]$ on the left by one product $\mathbf M$ of such matrices. At the end, $\mathbf M\mathbf A=\mathbf I$ and the right half is $\mathbf M\mathbf I=\mathbf M$. So the right half is a left inverse of $\mathbf A$, and by Fact 1 it is *the* inverse.

**Cost.** The forward half on $\mathbf A$ costs $n^3/3$ as usual; the work on the right half and the backward half bring the total to about $n^3$ operations, three times the cost of computing $\mathbf L$ and $\mathbf U$. Then multiplying $\mathbf A^{-1}\mathbf b$ costs $n^2$, the same as the two triangular solves with $\mathbf L$ and $\mathbf U$. So for solving equations, the inverse costs three times as much and is no faster afterwards; in floating point it is also usually less accurate. **Solve, do not invert**: `numpy.linalg.solve(A, b)` rather than `numpy.linalg.inv(A) @ b`.

## Invertible means n pivots

**Theorem.** A square matrix $\mathbf A$ is invertible if and only if elimination (with row exchanges allowed) produces $n$ nonzero pivots.

*If $n$ pivots appear,* Gauss–Jordan elimination can be completed, and the argument above produces a matrix $\mathbf M$ with $\mathbf M\mathbf A=\mathbf I$. It is also a right inverse: the same steps solve $\mathbf A\mathbf x_j=\mathbf e_j$ for every $j$, so $\mathbf A\mathbf M=\mathbf I$.

*If a pivot is missing,* say elimination finds no nonzero entry at or below the pivot position in column $k$. Then the reduced matrix has, in column $k$, nonzeros only in rows above $k$; column $k$ is a combination of the earlier pivot columns (solve the triangular system they form). So some combination of the columns of the reduced matrix, with coefficient 1 on column $k$, gives $\mathbf 0$: there is an $\mathbf x\ne\mathbf 0$ with $\mathbf U\mathbf x=\mathbf 0$, hence $\mathbf A\mathbf x=\mathbf 0$ (row operations do not change the solutions), and by Fact 3 $\mathbf A$ is singular. $\square$

**A one-sided inverse of a square matrix is two-sided.** If $\mathbf B\mathbf A=\mathbf I$ then $\mathbf A\mathbf x=\mathbf 0$ forces $\mathbf x=\mathbf B\mathbf A\mathbf x=\mathbf 0$, so $\mathbf A$ has all its pivots and is invertible, and $\mathbf B=\mathbf A^{-1}$ by Fact 1. In practice: to check an inverse it is enough to check one product.

## Triangular inverses and the uniqueness of LDU

**The inverse of a lower triangular matrix is lower triangular**, and if the diagonal entries are 1 so are those of the inverse. Reason: solving $\mathbf L\mathbf x_j=\mathbf e_j$ by forward substitution gives $x_1=\dots=x_{j-1}=0$ (the right side is zero there) and $x_j=1$. Note that the inverse is *not* simply $\mathbf L$ with signs changed once $\mathbf L$ has more than one column of multipliers: for the $\mathbf L$ of [[lu-factorization-and-row-exchanges]],

$$
\begin{bmatrix}1&0&0\\3&1&0\\-1&-3&1\end{bmatrix}^{-1}=\begin{bmatrix}1&0&0\\-3&1&0\\-8&3&1\end{bmatrix},
$$

which is the forward elimination matrix $\mathbf E=\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}$, mixed entry $-8$ included. Upper triangular matrices behave the same way.

**Uniqueness of $\mathbf A=\mathbf L\mathbf D\mathbf U$.** Suppose an invertible $\mathbf A$ has two such factorizations, $\mathbf L_1\mathbf D_1\mathbf U_1=\mathbf L_2\mathbf D_2\mathbf U_2$ (unit triangular $\mathbf L$'s and $\mathbf U$'s, diagonal $\mathbf D$'s with nonzero entries). Multiply on the left by $\mathbf L_2^{-1}$ and on the right by $\mathbf U_1^{-1}$:

$$
\mathbf L_2^{-1}\mathbf L_1\,\mathbf D_1=\mathbf D_2\,\mathbf U_2\mathbf U_1^{-1}.
$$

The left side is lower triangular, the right side upper triangular, so both are diagonal. On the left, $\mathbf L_2^{-1}\mathbf L_1$ is unit lower triangular; a unit lower triangular matrix times $\mathbf D_1$ is diagonal only if the unit triangular factor is $\mathbf I$. So $\mathbf L_1=\mathbf L_2$, then $\mathbf D_1=\mathbf D_2\mathbf U_2\mathbf U_1^{-1}$ forces $\mathbf U_2\mathbf U_1^{-1}=\mathbf I$ in the same way, and $\mathbf D_1=\mathbf D_2$. $\square$

## The transpose

**Definition.** The transpose $\mathbf A^{\mathsf T}$ of an $m\times n$ matrix is the $n\times m$ matrix whose rows are the columns of $\mathbf A$:

$$
(\mathbf A^{\mathsf T})_{ij}=a_{ji},\qquad
\begin{bmatrix}2&1&4\\0&0&3\end{bmatrix}^{\mathsf T}=\begin{bmatrix}2&0\\1&0\\4&3\end{bmatrix}.
$$

A column vector becomes a row vector, and $(\mathbf A^{\mathsf T})^{\mathsf T}=\mathbf A$. The transpose of a lower triangular matrix is upper triangular.

**Rules.**

$$
(\mathbf A+\mathbf B)^{\mathsf T}=\mathbf A^{\mathsf T}+\mathbf B^{\mathsf T},\qquad
(\mathbf A\mathbf B)^{\mathsf T}=\mathbf B^{\mathsf T}\mathbf A^{\mathsf T},\qquad
(\mathbf A^{-1})^{\mathsf T}=(\mathbf A^{\mathsf T})^{-1}.
\label{transposerules}
$$

*Proof of the product rule.* Entry $(i,j)$ of $(\mathbf A\mathbf B)^{\mathsf T}$ is entry $(j,i)$ of $\mathbf A\mathbf B$, namely $\sum_ka_{jk}b_{ki}$. Entry $(i,j)$ of $\mathbf B^{\mathsf T}\mathbf A^{\mathsf T}$ is $\sum_k(\mathbf B^{\mathsf T})_{ik}(\mathbf A^{\mathsf T})_{kj}=\sum_kb_{ki}a_{jk}$, the same sum. The order reverses, as for inverses.

*Proof of the inverse rule.* Transpose $\mathbf A\mathbf A^{-1}=\mathbf I$ using the product rule: $(\mathbf A^{-1})^{\mathsf T}\mathbf A^{\mathsf T}=\mathbf I^{\mathsf T}=\mathbf I$. So $(\mathbf A^{-1})^{\mathsf T}$ is the inverse of $\mathbf A^{\mathsf T}$. $\square$

With $\mathbf A=\begin{bmatrix}1&2\\0&1\end{bmatrix}$ and $\mathbf B=\begin{bmatrix}1&0\\3&1\end{bmatrix}$ from above: $(\mathbf A\mathbf B)^{\mathsf T}=\begin{bmatrix}7&3\\2&1\end{bmatrix}=\mathbf B^{\mathsf T}\mathbf A^{\mathsf T}$, while $\mathbf A^{\mathsf T}\mathbf B^{\mathsf T}=\begin{bmatrix}1&3\\2&7\end{bmatrix}$.

**What the transpose means.** The dot product is a row times a column, $\mathbf x\cdot\mathbf y=\mathbf x^{\mathsf T}\mathbf y$ ([[vectors-dot-products-and-lengths]]). Then

$$
(\mathbf A\mathbf x)\cdot\mathbf y=(\mathbf A\mathbf x)^{\mathsf T}\mathbf y=\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf y=\mathbf x\cdot(\mathbf A^{\mathsf T}\mathbf y).
\label{adjoint}
$$

$\mathbf A^{\mathsf T}$ is the matrix that moves to the other side of a dot product. This is the property that generalizes to operators: in quantum mechanics, with complex vectors, it becomes the Hermitian adjoint, $\langle\mathbf A\phi|\psi\rangle=\langle\phi|\mathbf A^\dagger\psi\rangle$ with $\mathbf A^\dagger=(\mathbf A^{\mathsf T})^*$ ([[dirac-notation]]).

## Symmetric matrices

**Definition.** $\mathbf A$ is **symmetric** if $\mathbf A^{\mathsf T}=\mathbf A$, that is $a_{ij}=a_{ji}$: each entry equals its mirror image across the diagonal. A symmetric matrix is square. If it is invertible, its inverse is symmetric too, since $(\mathbf A^{-1})^{\mathsf T}=(\mathbf A^{\mathsf T})^{-1}=\mathbf A^{-1}$. The Gauss–Jordan example above was symmetric, and so was its inverse.

**$\mathbf R^{\mathsf T}\mathbf R$ is always symmetric.** For any $m\times n$ matrix $\mathbf R$, $(\mathbf R^{\mathsf T}\mathbf R)^{\mathsf T}=\mathbf R^{\mathsf T}(\mathbf R^{\mathsf T})^{\mathsf T}=\mathbf R^{\mathsf T}\mathbf R$. Its entry $(i,j)$ is the dot product of column $i$ and column $j$ of $\mathbf R$, which is visibly symmetric in $i$ and $j$. Such a matrix of dot products is called a **Gram matrix**. Example:

$$
\mathbf R=\begin{bmatrix}1&2\\0&1\\1&0\end{bmatrix},\qquad
\mathbf R^{\mathsf T}\mathbf R=\begin{bmatrix}2&2\\2&5\end{bmatrix},\qquad
\mathbf R\mathbf R^{\mathsf T}=\begin{bmatrix}5&2&1\\2&1&0\\1&0&1\end{bmatrix}.
$$

Both are symmetric, but they are different matrices of different sizes. The overlap matrix of quantum chemistry, $S_{\mu\nu}=\langle\chi_\mu|\chi_\nu\rangle$, is a Gram matrix of the basis functions, and least-squares fitting leads to the Gram matrix $\mathbf A^{\mathsf T}\mathbf A$ ([[least-squares-and-the-normal-equations]]).

**Symmetric matrices factor as $\mathbf L\mathbf D\mathbf L^{\mathsf T}$.** If $\mathbf A=\mathbf A^{\mathsf T}$ has an $\mathbf L\mathbf D\mathbf U$ factorization, transposing gives $\mathbf A=\mathbf A^{\mathsf T}=\mathbf U^{\mathsf T}\mathbf D\mathbf L^{\mathsf T}$, another factorization of the same kind ($\mathbf U^{\mathsf T}$ is unit lower triangular, $\mathbf L^{\mathsf T}$ unit upper triangular). By uniqueness, $\mathbf U=\mathbf L^{\mathsf T}$:

$$
\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}.
\label{ldlt}
$$

The unit upper factor is simply $\mathbf L^{\mathsf T}$, so elimination on a symmetric matrix needs to compute only the multipliers and pivots, working on the lower half; that roughly halves the work, to about $n^3/6$.

!!! example "$\mathbf L\mathbf D\mathbf L^{\mathsf T}$ by hand"

    $$
    \mathbf A=\begin{bmatrix}4&2&2\\2&5&1\\2&1&6\end{bmatrix}:\quad
    \ell_{21}=\ell_{31}=\tfrac24=\tfrac12 .
    $$
    Rows 2 and 3 become $(0,4,0)$ and $(0,0,5)$; no further elimination is needed ($\ell_{32}=0$). So
    $$
    \mathbf A=\begin{bmatrix}1&0&0\\\tfrac12&1&0\\\tfrac12&0&1\end{bmatrix}
    \begin{bmatrix}4&0&0\\0&4&0\\0&0&5\end{bmatrix}
    \begin{bmatrix}1&\tfrac12&\tfrac12\\0&1&0\\0&0&1\end{bmatrix}.
    $$
    All pivots are positive here; such matrices are **positive definite**, and then $\mathbf L\mathbf D\mathbf L^{\mathsf T}=(\mathbf L\mathbf D^{1/2})(\mathbf L\mathbf D^{1/2})^{\mathsf T}$ is the Cholesky factorization ([[cholesky-and-generalized-eigenproblem]], [[positive-definite-matrices]]).

**Permutation matrices: the inverse is the transpose.** Each row of $\mathbf P$ is a different standard unit vector, so $\mathbf P\mathbf P^{\mathsf T}$ has entries (row $i$)·(row $j$) $=\delta_{ij}$: $\mathbf P\mathbf P^{\mathsf T}=\mathbf I$ and $\mathbf P^{-1}=\mathbf P^{\mathsf T}$. Matrices with $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$ are called **orthogonal**; permutations are the simplest examples, rotations the most familiar ([[gram-schmidt-and-qr-factorization]]).

## Block matrices and the Schur complement

Elimination works on blocks as it does on numbers, provided the pivot block is invertible and the order of products is kept. For

$$
\mathbf M=\begin{bmatrix}\mathbf A&\mathbf B\\\mathbf C&\mathbf D\end{bmatrix}
$$

(with $\mathbf A$ square and invertible), subtract $\mathbf C\mathbf A^{-1}$ times the first block row from the second:

$$
\begin{bmatrix}\mathbf I&\mathbf 0\\-\mathbf C\mathbf A^{-1}&\mathbf I\end{bmatrix}
\begin{bmatrix}\mathbf A&\mathbf B\\\mathbf C&\mathbf D\end{bmatrix}
=\begin{bmatrix}\mathbf A&\mathbf B\\\mathbf 0&\mathbf D-\mathbf C\mathbf A^{-1}\mathbf B\end{bmatrix}.
$$

The new lower-right block,

$$
\mathbf S=\mathbf D-\mathbf C\mathbf A^{-1}\mathbf B ,
\label{schur}
$$

is the **Schur complement** of $\mathbf A$: the "pivot" that remains after the first block is eliminated. $\mathbf M$ is invertible exactly when $\mathbf S$ is, and finishing the block Gauss–Jordan elimination gives

$$
\mathbf M^{-1}=\begin{bmatrix}\mathbf A^{-1}+\mathbf A^{-1}\mathbf B\mathbf S^{-1}\mathbf C\mathbf A^{-1}&-\mathbf A^{-1}\mathbf B\mathbf S^{-1}\\-\mathbf S^{-1}\mathbf C\mathbf A^{-1}&\mathbf S^{-1}\end{bmatrix}.
$$

!!! example "A $4\times4$ matrix in $2\times2$ blocks"

    $$
    \mathbf M=\left[\begin{array}{rr|rr}2&1&1&0\\1&3&0&1\\\hline1&0&2&1\\0&1&1&3\end{array}\right],\qquad
    \mathbf S=\mathbf D-\mathbf C\mathbf A^{-1}\mathbf B=\begin{bmatrix}7/5&6/5\\6/5&13/5\end{bmatrix}.
    $$
    The block formula for $\mathbf M^{-1}$ agrees with direct inversion, and $\det\mathbf M=11=\det\mathbf A\cdot\det\mathbf S=5\cdot\tfrac{11}{5}$.

Schur complements appear whenever a problem is split into a part that is kept and a part that is "folded in": Löwdin partitioning and effective Hamiltonians, the self-energy of a Green's function, and the downfolding of the environment onto an embedded fragment.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **$(\mathbf A\mathbf B)^{-1}=\mathbf A^{-1}\mathbf B^{-1}$.** Wrong order: it is $\mathbf B^{-1}\mathbf A^{-1}$. The same reversal holds for transposes.
    - **$(\mathbf A+\mathbf B)^{-1}=\mathbf A^{-1}+\mathbf B^{-1}$.** False; there is no general formula.
    - **Inverting a triangular matrix by flipping signs.** That works only for a single elimination matrix; in general the inverse has mixed entries.
    - **Computing $\mathbf A^{-1}\mathbf b$ to solve $\mathbf A\mathbf x=\mathbf b$.** Three times the work and less accurate than solving with $\mathbf L$ and $\mathbf U$.
    - **Talking about the inverse of a rectangular matrix.** Only square matrices have two-sided inverses.
    - **Assuming $\mathbf R^{\mathsf T}\mathbf R=\mathbf R\mathbf R^{\mathsf T}$.** Both are symmetric, but they differ (and usually have different sizes).

## Where it leads

The determinant, which appeared as $ad-bc$, is developed in [[matrices-and-determinants]], and the cofactor formula for $\mathbf A^{-1}$ in [[determinant-formulas-cofactors-and-cramers-rule]]. One-sided inverses of rectangular matrices and the pseudoinverse belong to [[four-fundamental-subspaces]] and [[pseudoinverse-and-the-svd-subspaces]]. Symmetric and Hermitian matrices are the subject of the eigenvalue chapter ([[matrix-eigenvalue-problem]]), and symmetric matrices with positive pivots of [[positive-definite-matrices]]. Derivatives of $\mathbf A^{-1}$ with respect to a parameter are in [[matrix-calculus]].

## Check yourself

1. Invert $\begin{bmatrix}4&7\\2&6\end{bmatrix}$ and check the product.
2. Invert the elimination matrix $\begin{bmatrix}1&0&0\\0&1&0\\-5&0&1\end{bmatrix}$. Then invert $\begin{bmatrix}1&0&0\\-2&1&0\\0&-3&1\end{bmatrix}$; why is the answer not just a sign change?
3. Use Gauss–Jordan to invert $\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$.
4. Show that $\begin{bmatrix}1&2\\2&4\end{bmatrix}$ has no inverse in two ways: with $ad-bc$, and with a vector $\mathbf x\ne\mathbf 0$ that it sends to zero.
5. Check $(\mathbf A^{\mathsf T})^{-1}=(\mathbf A^{-1})^{\mathsf T}$ for $\mathbf A=\begin{bmatrix}1&2\\3&4\end{bmatrix}$.
6. For $\mathbf R=\begin{bmatrix}1&2\\0&1\\1&0\end{bmatrix}$, compute $\mathbf R^{\mathsf T}\mathbf R$ and explain its $(1,2)$ entry as a dot product.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $ad-bc=24-14=10$; inverse $\tfrac1{10}\begin{bmatrix}6&-7\\-2&4\end{bmatrix}=\begin{bmatrix}0.6&-0.7\\-0.2&0.4\end{bmatrix}$. Row 1 times column 1: $4(0.6)+7(-0.2)=1$.
2. $\begin{bmatrix}1&0&0\\0&1&0\\5&0&1\end{bmatrix}$. For the second, the inverse is $\begin{bmatrix}1&0&0\\2&1&0\\6&3&1\end{bmatrix}$: the matrix is a product of two elimination matrices, $\mathbf E_{21}\mathbf E_{32}$, and its inverse $\mathbf E_{32}^{-1}\mathbf E_{21}^{-1}$ is in the "mixing" order, which creates the entry $6=2\cdot3$.
3. $\tfrac14\begin{bmatrix}3&2&1\\2&4&2\\1&2&3\end{bmatrix}$. (The pivots are $2,\tfrac32,\tfrac43$ and their product, the determinant, is 4.)
4. $ad-bc=4-4=0$. And $\begin{bmatrix}1&2\\2&4\end{bmatrix}\begin{bmatrix}2\\-1\end{bmatrix}=\begin{bmatrix}0\\0\end{bmatrix}$.
5. $\mathbf A^{-1}=\tfrac1{-2}\begin{bmatrix}4&-2\\-3&1\end{bmatrix}=\begin{bmatrix}-2&1\\1.5&-0.5\end{bmatrix}$, whose transpose is $\begin{bmatrix}-2&1.5\\1&-0.5\end{bmatrix}$; inverting $\mathbf A^{\mathsf T}=\begin{bmatrix}1&3\\2&4\end{bmatrix}$ gives $\tfrac1{-2}\begin{bmatrix}4&-3\\-2&1\end{bmatrix}$, the same.
6. $\begin{bmatrix}2&2\\2&5\end{bmatrix}$. The $(1,2)$ entry is column 1 of $\mathbf R$ dotted with column 2: $(1,0,1)\cdot(2,1,0)=2$.

</details>

## Summary

- $\mathbf A^{-1}\mathbf A=\mathbf A\mathbf A^{-1}=\mathbf I$; the inverse is unique; for square matrices one side is enough.
- Invertible $\iff$ $n$ nonzero pivots $\iff$ $\mathbf A\mathbf x=\mathbf 0$ only for $\mathbf x=\mathbf 0$. For $2\times2$: $ad-bc\ne0$.
- $(\mathbf A\mathbf B)^{-1}=\mathbf B^{-1}\mathbf A^{-1}$ and $(\mathbf A\mathbf B)^{\mathsf T}=\mathbf B^{\mathsf T}\mathbf A^{\mathsf T}$; $(\mathbf A^{-1})^{\mathsf T}=(\mathbf A^{\mathsf T})^{-1}$.
- Gauss–Jordan: $[\mathbf A\mid\mathbf I]\to[\mathbf I\mid\mathbf A^{-1}]$, about $n^3$ operations; solve with LU instead whenever possible.
- $(\mathbf A\mathbf x)\cdot\mathbf y=\mathbf x\cdot(\mathbf A^{\mathsf T}\mathbf y)$. $\mathbf R^{\mathsf T}\mathbf R$ is symmetric (a Gram matrix). Symmetric $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$. $\mathbf P^{-1}=\mathbf P^{\mathsf T}$.
- Block elimination leaves the Schur complement $\mathbf D-\mathbf C\mathbf A^{-1}\mathbf B$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.6, pp. 50-58 (the inverse and its properties, the $2\times2$ inverse, inverse of a product, the Gauss–Jordan method and its operation count, invertible = nonsingular, the transpose and its rules, symmetric matrices, $\mathbf R^{\mathsf T}\mathbf R$, $\mathbf L\mathbf D\mathbf L^{\mathsf T}$); Sec. 1.5, p. 41 (uniqueness of $\mathbf L\mathbf D\mathbf U$, whose proof Strang leaves as an exercise with inverses). Block elimination and the Schur complement appear in Strang's problems on block matrices.

The examples, the proof of the "missing pivot" direction, the uniqueness proof and the Schur-complement section are written for this note; Exercise 3 is the $3\times3$ second-difference matrix of [[band-matrices-and-the-second-difference-matrix]]. The Gauss–Jordan operation count was checked by counting the operations of the algorithm in code (it is $n^3$ to leading order). All numbers come from `Claude outputs/part0_strang_batch2.py` (section B).
