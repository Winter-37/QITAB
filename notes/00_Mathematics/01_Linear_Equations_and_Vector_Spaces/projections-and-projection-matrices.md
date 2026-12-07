---
id: projections-and-projection-matrices
title: Projections, cosines and projection matrices
summary: The projection of b onto the line through a is p = (aᵀb/aᵀa)a, chosen so that the error e = b − p is perpendicular to a. The same calculation gives the cosine of the angle between two vectors and the Schwarz inequality |aᵀb| ≤ ‖a‖‖b‖. Projection onto the column space of A with independent columns requires Aᵀ(b − Ax̂) = 0, so x̂ = (AᵀA)⁻¹Aᵀb, p = Ax̂ and P = A(AᵀA)⁻¹Aᵀ. Orthogonal projection matrices are exactly those with P² = P and Pᵀ = P, and I − P projects onto the orthogonal complement. AᵀA is invertible exactly when the columns of A are independent. A closed-shell density matrix in an orthonormal basis is such a projector.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, projection, projection-matrix, idempotent, cosine, schwarz-inequality, cauchy-schwarz, normal-equations, gram-matrix, density-matrix, strang]
prerequisites: [orthogonal-subspaces-and-complements, inverses-and-transposes, linear-transformations]
related: [least-squares-and-the-normal-equations, gram-schmidt-and-qr-factorization, one-particle-rdm, projection-operators-and-symmetry-adapted-functions, density-fitting-and-cholesky-decomposition, positive-definite-matrices]
key: projection-matrix
order: 180
date: 2026-12-07
---

## Introduction

Drop a perpendicular from a point to a line, and the foot of the perpendicular is the point of the line **closest** to the original point. That is a **projection**, and it is the single most useful geometric operation in applied linear algebra. Least-squares fitting, Gram–Schmidt orthogonalization, Fourier series and the variational method all reduce to "find the closest point in a subspace".

**Why it matters in chemistry.** The closed-shell density matrix is the projector onto the occupied orbitals. Symmetry-adapted functions are made by projection operators, and density fitting projects a product of orbitals onto an auxiliary basis. The idempotency condition $\mathbf D^2=\mathbf D$, which every Hartree–Fock density matrix satisfies, is precisely the statement that $\mathbf D$ is a projection.

**The familiar picture.** At noon, the shadow of a stick on flat ground is its projection onto the ground: the light rays (the "error" directions) are perpendicular to the ground. The shadow of a shadow is the same shadow: projecting twice does nothing new.

**How this note gets there.** It projects onto a line and reads off the cosine and the Schwarz inequality, writes the projection as a matrix, projects onto a general subspace (the column space of $\mathbf A$), proves when $\mathbf A^{\mathsf T}\mathbf A$ is invertible, characterises projection matrices by $\mathbf P^2=\mathbf P$, $\mathbf P^{\mathsf T}=\mathbf P$, and ends with the density matrix.

## Projection onto a line

Given $\mathbf b$ and a nonzero $\mathbf a$, the projection of $\mathbf b$ onto the line through $\mathbf a$ is a multiple $\mathbf p=\hat x\mathbf a$. The best multiple makes the **error** $\mathbf e=\mathbf b-\hat x\mathbf a$ perpendicular to $\mathbf a$:

$$
\mathbf a^{\mathsf T}(\mathbf b-\hat x\mathbf a)=0\quad\Longrightarrow\quad\hat x=\frac{\mathbf a^{\mathsf T}\mathbf b}{\mathbf a^{\mathsf T}\mathbf a},\qquad
\mathbf p=\frac{\mathbf a^{\mathsf T}\mathbf b}{\mathbf a^{\mathsf T}\mathbf a}\,\mathbf a .
\label{projection-line}
$$

**Why perpendicular means closest.** For any other point $c\mathbf a$ of the line, $\mathbf b-c\mathbf a=\mathbf e+(\hat x-c)\mathbf a$ is a sum of two perpendicular vectors, so by Pythagoras ([[orthogonal-subspaces-and-complements]]) $\|\mathbf b-c\mathbf a\|^2=\|\mathbf e\|^2+(\hat x-c)^2\|\mathbf a\|^2\ge\|\mathbf e\|^2$, with equality only for $c=\hat x$.

!!! example "Projecting $(3,3,3)$ onto $(1,2,2)$"

    $\mathbf a^{\mathsf T}\mathbf b=3+6+6=15$ and $\mathbf a^{\mathsf T}\mathbf a=9$, so $\hat x=5/3$ and
    $$
    \mathbf p=\tfrac53(1,2,2)=\left(\tfrac53,\tfrac{10}3,\tfrac{10}3\right),\qquad
    \mathbf e=\mathbf b-\mathbf p=\left(\tfrac43,-\tfrac13,-\tfrac13\right).
    $$
    Check: $\mathbf e\cdot\mathbf a=\tfrac43-\tfrac23-\tfrac23=0$.

**Cosine of an angle.** Writing $\mathbf p=\|\mathbf b\|\cos\theta\,\frac{\mathbf a}{\|\mathbf a\|}$ (the right-angled triangle $\mathbf p$, $\mathbf e$, $\mathbf b$) and comparing with Eq. [[#projection-line]] gives

$$
\cos\theta=\frac{\mathbf a^{\mathsf T}\mathbf b}{\|\mathbf a\|\,\|\mathbf b\|}.
$$

In the example $\cos\theta=15/(3\cdot3\sqrt3)=5\sqrt3/9\approx0.962$, an angle of about $15.8^\circ$.

**The Schwarz inequality.** The error has non-negative length:

$$
\|\mathbf e\|^2=\|\mathbf b\|^2-\frac{(\mathbf a^{\mathsf T}\mathbf b)^2}{\mathbf a^{\mathsf T}\mathbf a}\ge0
\quad\Longrightarrow\quad
|\mathbf a^{\mathsf T}\mathbf b|\le\|\mathbf a\|\,\|\mathbf b\| ,
$$

with equality only when $\mathbf b$ is on the line ($\mathbf e=\mathbf 0$). This is why $|\cos\theta|\le1$. In the example, $\|\mathbf e\|^2=27-225/9=2$ and $15\le9\sqrt3\approx15.59$. The same inequality for functions, $\left|\int fg\right|\le\sqrt{\int f^2}\sqrt{\int g^2}$, bounds overlap integrals.

## The projection matrix onto a line

Since $\mathbf p=\mathbf a\,\hat x=\mathbf a\frac{\mathbf a^{\mathsf T}\mathbf b}{\mathbf a^{\mathsf T}\mathbf a}$, the projection is a matrix times $\mathbf b$:

$$
\mathbf P=\frac{\mathbf a\mathbf a^{\mathsf T}}{\mathbf a^{\mathsf T}\mathbf a},\qquad
\mathbf P_{(1,2,2)}=\frac19\begin{bmatrix}1&2&2\\2&4&4\\2&4&4\end{bmatrix}.
$$

It is column times row, so rank 1; its column space is the line and its nullspace the plane perpendicular to $\mathbf a$. It is symmetric, and $\mathbf P^2=\frac{\mathbf a(\mathbf a^{\mathsf T}\mathbf a)\mathbf a^{\mathsf T}}{(\mathbf a^{\mathsf T}\mathbf a)^2}=\mathbf P$. (For a unit vector, $\mathbf P=\mathbf a\mathbf a^{\mathsf T}$, as in [[linear-transformations]].) Scaling $\mathbf a$ does not change $\mathbf P$: it depends on the line, not on the vector chosen along it.

**Transposes from inner products.** One more fact used below: for any $\mathbf x$, $\mathbf y$,

$$
(\mathbf A\mathbf x)^{\mathsf T}\mathbf y=\mathbf x^{\mathsf T}(\mathbf A^{\mathsf T}\mathbf y),
$$

which can serve as the definition of $\mathbf A^{\mathsf T}$: it is the matrix that moves from one side of a dot product to the other.

## Projection onto a subspace

Now project $\mathbf b\in\mathbb R^m$ onto the column space of an $m\times n$ matrix $\mathbf A$ with **independent columns** $\mathbf a_1,\dots,\mathbf a_n$. The projection is a combination $\mathbf p=\mathbf A\hat{\mathbf x}$, and the error must be perpendicular to every column:

$$
\mathbf a_i^{\mathsf T}(\mathbf b-\mathbf A\hat{\mathbf x})=0\ \ (i=1,\dots,n)
\quad\Longleftrightarrow\quad
\mathbf A^{\mathsf T}(\mathbf b-\mathbf A\hat{\mathbf x})=\mathbf 0 .
$$

In the language of [[orthogonal-subspaces-and-complements]]: $\mathbf e$ lies in the left nullspace $N(\mathbf A^{\mathsf T})=C(\mathbf A)^\perp$. So

$$
\mathbf A^{\mathsf T}\mathbf A\,\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b,\qquad
\mathbf p=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}\mathbf b,\qquad
\mathbf P=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}.
\label{projection-matrix}
$$

For one column, $\mathbf A=\mathbf a$, this is Eq. [[#projection-line]]. Note that $\mathbf P\ne\mathbf A\mathbf A^{-1}(\mathbf A^{\mathsf T})^{-1}\mathbf A^{\mathsf T}=\mathbf I$: a rectangular $\mathbf A$ has no inverse, so the product $(\mathbf A^{\mathsf T}\mathbf A)^{-1}$ cannot be split.

!!! example "Projecting onto a plane in $\mathbb R^3$"

    $\mathbf A=\begin{bmatrix}1&1\\1&0\\0&1\end{bmatrix}$ (columns $(1,1,0)$, $(1,0,1)$), $\mathbf b=(1,2,3)$:
    $$
    \mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}2&1\\1&2\end{bmatrix},\quad\mathbf A^{\mathsf T}\mathbf b=\begin{bmatrix}3\\4\end{bmatrix},\quad
    \hat{\mathbf x}=\begin{bmatrix}2/3\\5/3\end{bmatrix},\quad
    \mathbf p=\mathbf A\hat{\mathbf x}=\tfrac13(7,2,5),\quad\mathbf e=\tfrac43(-1,1,1).
    $$
    Check: $\mathbf A^{\mathsf T}\mathbf e=\mathbf 0$; the error points along $(-1,1,1)$, the normal to the plane. The projection matrix is
    $$
    \mathbf P=\frac13\begin{bmatrix}2&1&1\\1&2&-1\\1&-1&2\end{bmatrix}=\mathbf I-\frac{\mathbf n\mathbf n^{\mathsf T}}{\mathbf n^{\mathsf T}\mathbf n},\qquad\mathbf n=(-1,1,1),
    $$
    with trace 2, the dimension of the plane.

![Left: b = (3, 3, 3) is projected onto the line through a = (1, 2, 2); p = (5/3) a, and the error e = b − p is perpendicular to the line. Right: b = (1, 2, 3) is projected onto the plane spanned by (1, 1, 0) and (1, 0, 1); p = (7, 2, 5)/3 lies in the plane and e = (−4, 4, 4)/3 sticks out perpendicular to it.](projection-onto-line-and-plane.png)

## When is $\mathbf A^{\mathsf T}\mathbf A$ invertible?

$\mathbf A^{\mathsf T}\mathbf A$ is square ($n\times n$) and symmetric. **It is invertible exactly when the columns of $\mathbf A$ are independent.** Proof: $\mathbf A^{\mathsf T}\mathbf A$ and $\mathbf A$ have the same nullspace. If $\mathbf A\mathbf x=\mathbf 0$ then clearly $\mathbf A^{\mathsf T}\mathbf A\mathbf x=\mathbf 0$. Conversely, if $\mathbf A^{\mathsf T}\mathbf A\mathbf x=\mathbf 0$, multiply by $\mathbf x^{\mathsf T}$: $\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf A\mathbf x=\|\mathbf A\mathbf x\|^2=0$, so $\mathbf A\mathbf x=\mathbf 0$. Independent columns mean $N(\mathbf A)=\{\mathbf 0\}$, hence $N(\mathbf A^{\mathsf T}\mathbf A)=\{\mathbf 0\}$.

With dependent columns, for example $\mathbf A=\begin{bmatrix}1&2\\1&2\\1&2\end{bmatrix}$, $\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}3&6\\6&12\end{bmatrix}$ is singular. The column space is still a fine subspace (a line), but Eq. [[#projection-matrix]] needs a basis: keep only independent columns. $\mathbf A^{\mathsf T}\mathbf A$ is the Gram matrix of the columns; for basis functions it is the overlap matrix, and its near-singularity signals a near-dependent basis ([[linear-independence-basis-and-dimension]]).

## What makes a projection matrix

**$\mathbf P$ is an orthogonal projection matrix exactly when $\mathbf P^2=\mathbf P$ and $\mathbf P^{\mathsf T}=\mathbf P$.**

- For $\mathbf P=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$: $\mathbf P^2=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}(\mathbf A^{\mathsf T}\mathbf A)(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}=\mathbf P$, and $\mathbf P^{\mathsf T}=\mathbf P$ because $\mathbf A^{\mathsf T}\mathbf A$ is symmetric.
- Conversely, if $\mathbf P^2=\mathbf P=\mathbf P^{\mathsf T}$, then $\mathbf P\mathbf b$ is in $C(\mathbf P)$, and the error $\mathbf b-\mathbf P\mathbf b$ is perpendicular to every $\mathbf P\mathbf c$ in that space: $(\mathbf P\mathbf c)^{\mathsf T}(\mathbf b-\mathbf P\mathbf b)=\mathbf c^{\mathsf T}(\mathbf P-\mathbf P^2)\mathbf b=0$.

$\mathbf P^2=\mathbf P$ alone (without symmetry) gives an **oblique** projection, along a direction that is not perpendicular. For example, $\mathbf P_1\mathbf P_2=\begin{bmatrix}1/2&1/2\\0&0\end{bmatrix}$, the product of the projections onto the $x$ axis and onto the line $y=x$, is not even idempotent: its square is $\tfrac12\mathbf P_1\mathbf P_2$. The product of two orthogonal projections is an orthogonal projection only when the two commute.

**The complementary projector.** $\mathbf I-\mathbf P$ is also symmetric and idempotent; it projects onto $C(\mathbf A)^\perp=N(\mathbf A^{\mathsf T})$ and gives the error: $\mathbf e=(\mathbf I-\mathbf P)\mathbf b$. Every $\mathbf b$ splits as $\mathbf P\mathbf b+(\mathbf I-\mathbf P)\mathbf b$. For instance, the projection onto the plane $x+y+z=0$ is $\mathbf I-\tfrac13\mathbf J$ ($\mathbf J$ the all-ones matrix). Further facts: the eigenvalues of a projection are 0 and 1, and $\operatorname{tr}\mathbf P=\operatorname{rank}\mathbf P$ = the dimension of the subspace.

## The density matrix is a projector

In an orthonormal basis, let the occupied orbitals of a closed-shell determinant be the orthonormal columns of $\mathbf C_{\text{occ}}$ ($\mathbf C_{\text{occ}}^{\mathsf T}\mathbf C_{\text{occ}}=\mathbf I$). Then $(\mathbf A^{\mathsf T}\mathbf A)^{-1}=\mathbf I$ in Eq. [[#projection-matrix]] and

$$
\mathbf D=\mathbf C_{\text{occ}}\mathbf C_{\text{occ}}^{\mathsf T},\qquad\mathbf D^2=\mathbf D,\qquad\operatorname{tr}\mathbf D=N_{\text{occ}} .
$$

With $\mathbf q_1=\tfrac1{\sqrt2}(1,1,0)$ and $\mathbf q_2=\tfrac1{\sqrt6}(1,-1,2)$ as two "occupied orbitals" in a 3-function space,

$$
\mathbf D=\frac13\begin{bmatrix}2&1&1\\1&2&-1\\1&-1&2\end{bmatrix},\qquad
\mathbf I-\mathbf D=\frac13\begin{bmatrix}1&-1&-1\\-1&1&1\\-1&1&1\end{bmatrix}\ (\text{the virtual projector}).
$$

This is the same matrix as in the plane example: both project onto the plane spanned by $(1,1,0)$ and $(1,0,1)$. (The spin-summed closed-shell density is $2\mathbf D$; conventions are in [[one-particle-rdm]].) In a non-orthonormal AO basis the condition becomes $\mathbf D\mathbf S\mathbf D=\mathbf D$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Splitting $(\mathbf A^{\mathsf T}\mathbf A)^{-1}$ as $\mathbf A^{-1}(\mathbf A^{\mathsf T})^{-1}$.** Only valid for square invertible $\mathbf A$, where $\mathbf P=\mathbf I$.
    - **Using dependent columns in $\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$.** $\mathbf A^{\mathsf T}\mathbf A$ is then singular.
    - **Forgetting $\mathbf a^{\mathsf T}\mathbf a$ in the denominator.** $\mathbf a\mathbf a^{\mathsf T}$ is a projector only for a unit vector.
    - **Assuming $\mathbf P^2=\mathbf P$ is enough.** Without $\mathbf P^{\mathsf T}=\mathbf P$ the projection is oblique, not to the closest point.
    - **Expecting $\mathbf P$ to be invertible.** A projection onto a proper subspace kills the complement; only $\mathbf P=\mathbf I$ is invertible.

## Where it leads

When $\mathbf b$ is data and $\mathbf A\mathbf x=\mathbf b$ has no solution, $\hat{\mathbf x}$ is the least-squares solution: [[least-squares-and-the-normal-equations]]. With orthonormal columns everything simplifies to $\mathbf P=\mathbf Q\mathbf Q^{\mathsf T}$, which is the reason for Gram–Schmidt ([[gram-schmidt-and-qr-factorization]]). Symmetry projection operators are [[projection-operators-and-symmetry-adapted-functions]]; the positive (semi)definiteness of $\mathbf A^{\mathsf T}\mathbf A$ is in [[positive-definite-matrices]].

## Check yourself

1. Project $\mathbf b=(1,1)$ onto the line through $\mathbf a=(1,3)$, and check that the error is perpendicular to $\mathbf a$.
2. Find the projection matrix onto the line through $(1,1,1)$. What are its rank and trace?
3. Find the matrix that projects every point of the plane onto the line $x+2y=0$.
4. Show that $\mathbf P=\mathbf I-\tfrac13\mathbf J$ (with $\mathbf J$ the $3\times3$ all-ones matrix) satisfies $\mathbf P^2=\mathbf P$, and say onto which subspace it projects.
5. If $\mathbf P$ is the projection onto $C(\mathbf A)$, what is the projection onto $N(\mathbf A^{\mathsf T})$? What is $\mathbf P(\mathbf I-\mathbf P)$?
6. Prove the Schwarz inequality for unit vectors directly from $0\le\|\mathbf a-\mathbf b\|^2$ and $0\le\|\mathbf a+\mathbf b\|^2$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\hat x=\frac{1+3}{10}=\frac25$, $\mathbf p=(\tfrac25,\tfrac65)$, $\mathbf e=(\tfrac35,-\tfrac15)$, and $\mathbf e\cdot\mathbf a=\tfrac35-\tfrac35=0$.
2. $\mathbf P=\tfrac13\mathbf J$ (all entries $\tfrac13$); rank 1, trace 1.
3. The line is spanned by $\mathbf a=(2,-1)$: $\mathbf P=\tfrac15\begin{bmatrix}4&-2\\-2&1\end{bmatrix}$.
4. $\mathbf J^2=3\mathbf J$, so $\mathbf P^2=\mathbf I-\tfrac23\mathbf J+\tfrac19\cdot3\mathbf J=\mathbf I-\tfrac13\mathbf J=\mathbf P$. It projects onto the plane $x+y+z=0$, the complement of the line through $(1,1,1)$.
5. $\mathbf I-\mathbf P$; and $\mathbf P(\mathbf I-\mathbf P)=\mathbf P-\mathbf P^2=\mathbf 0$ (projecting onto perpendicular spaces one after the other gives zero).
6. For unit vectors, $\|\mathbf a\mp\mathbf b\|^2=2\mp2\mathbf a^{\mathsf T}\mathbf b\ge0$ gives $-1\le\mathbf a^{\mathsf T}\mathbf b\le1$. For general vectors, apply this to $\mathbf a/\|\mathbf a\|$ and $\mathbf b/\|\mathbf b\|$.

</details>

## Summary

- Onto a line: $\mathbf p=\frac{\mathbf a^{\mathsf T}\mathbf b}{\mathbf a^{\mathsf T}\mathbf a}\mathbf a$, $\mathbf P=\frac{\mathbf a\mathbf a^{\mathsf T}}{\mathbf a^{\mathsf T}\mathbf a}$; $\cos\theta=\frac{\mathbf a^{\mathsf T}\mathbf b}{\|\mathbf a\|\|\mathbf b\|}$; Schwarz $|\mathbf a^{\mathsf T}\mathbf b|\le\|\mathbf a\|\|\mathbf b\|$.
- Onto $C(\mathbf A)$: $\mathbf A^{\mathsf T}\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b$, $\mathbf P=\mathbf A(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$; the error lies in $N(\mathbf A^{\mathsf T})$.
- $\mathbf A^{\mathsf T}\mathbf A$ is invertible iff the columns of $\mathbf A$ are independent.
- Orthogonal projection $\iff\mathbf P^2=\mathbf P=\mathbf P^{\mathsf T}$; $\mathbf I-\mathbf P$ projects onto the complement; $\operatorname{tr}\mathbf P=\operatorname{rank}\mathbf P$.
- Closed-shell density matrix (orthonormal basis): $\mathbf D=\mathbf C_{\text{occ}}\mathbf C_{\text{occ}}^{\mathsf T}$, $\mathbf D^2=\mathbf D$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 3.2, pp. 171-179 (projection onto a line, cosines, the Schwarz inequality, transposes from inner products, the rank-one projection matrix), and Sec. 3.3, pp. 180-185 (projection onto a subspace, $\mathbf A^{\mathsf T}\mathbf A$ and its invertibility, projection matrices and $\mathbf P^2=\mathbf P=\mathbf P^{\mathsf T}$); Problems 3.2.12, 3.2.24, 3.3.9 and 3.3.20 are the models for exercises 3, 1, 4 and 5.

The examples, the oblique-projection remark and the density-matrix section are this note's own. All numbers come from `Claude outputs/part0_strang_batch5.py` (section B), which also draws the figure.
