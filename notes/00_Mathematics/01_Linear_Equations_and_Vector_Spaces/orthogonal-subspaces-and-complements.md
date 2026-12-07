---
id: orthogonal-subspaces-and-complements
title: Orthogonal subspaces and orthogonal complements
summary: Vectors are orthogonal when xᵀy = 0, which is exactly when Pythagoras holds, ‖x‖² + ‖y‖² = ‖x + y‖². Two subspaces are orthogonal when every vector of one is orthogonal to every vector of the other. The orthogonal complement V⊥ contains every vector orthogonal to V. The Fundamental Theorem of Linear Algebra, Part II: the nullspace is the orthogonal complement of the row space in Rⁿ, and the left nullspace is the orthogonal complement of the column space in Rᵐ. So every x splits uniquely as x_r + x_n. A maps the row space one-to-one onto the column space, and Ax = b is solvable exactly when b is orthogonal to every solution of Aᵀy = 0.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, orthogonality, orthogonal-subspaces, orthogonal-complement, fundamental-theorem-of-linear-algebra, row-space, nullspace, left-nullspace, pythagoras, fredholm-alternative, strang]
prerequisites: [four-fundamental-subspaces, vectors-dot-products-and-lengths, sums-intersections-and-kronecker-products]
related: [projections-and-projection-matrices, least-squares-and-the-normal-equations, graphs-and-networks, pseudoinverse-and-the-svd-subspaces, one-particle-rdm]
key: complements
order: 170
date: 2026-12-07
---

## Introduction

[[four-fundamental-subspaces]] counted the dimensions of the four subspaces of a matrix: $r$, $n-r$, $r$, $m-r$. Along the way, perpendicular directions kept appearing: rows perpendicular to nullspace vectors, columns perpendicular to left-nullspace vectors. This note proves that this always happens and turns it into the second half of the **Fundamental Theorem of Linear Algebra**: the four subspaces meet at right angles.

**Why it matters.** Right angles make splitting easy. If a space is divided into two perpendicular pieces, every vector has exactly one part in each, and the parts can be found by projection. Quantum chemistry relies on such splittings all the time: occupied and virtual orbitals span perpendicular subspaces, a fragment space and its complement in embedding, a model space and the space outside it in perturbation theory.

**The familiar picture.** The floor of a room and a vertical line through a corner are perpendicular: every arrow in the room is uniquely "floor part plus vertical part". Two walls are *not* orthogonal subspaces even though they meet at a right angle: they share the line where they meet, and that line is not perpendicular to itself.

**How this note gets there.** It defines orthogonal vectors through Pythagoras, then orthogonal subspaces and complements, proves Part II of the fundamental theorem, splits a vector into row-space and nullspace parts, shows that $\mathbf A$ is invertible from row space to column space, and states the solvability test for $\mathbf A\mathbf x=\mathbf b$.

## Orthogonal vectors

The squared length of $\mathbf x$ is $\|\mathbf x\|^2=\mathbf x^{\mathsf T}\mathbf x$ ([[vectors-dot-products-and-lengths]]). Expanding,

$$
\|\mathbf x+\mathbf y\|^2=\|\mathbf x\|^2+\|\mathbf y\|^2+2\,\mathbf x^{\mathsf T}\mathbf y .
\label{pythagoras}
$$

So **Pythagoras' law $\|\mathbf x\|^2+\|\mathbf y\|^2=\|\mathbf x+\mathbf y\|^2$ holds exactly when $\mathbf x^{\mathsf T}\mathbf y=0$.** That is the definition: $\mathbf x$ and $\mathbf y$ are **orthogonal** when $\mathbf x^{\mathsf T}\mathbf y=0$.

!!! example "Checking Pythagoras"

    $\mathbf x=(1,2,2)$, $\mathbf y=(2,1,-2)$: $\mathbf x^{\mathsf T}\mathbf y=2+2-4=0$. Then $\|\mathbf x\|^2=\|\mathbf y\|^2=9$ and $\mathbf x+\mathbf y=(3,3,0)$ has $\|\mathbf x+\mathbf y\|^2=18=9+9$. For the non-orthogonal pair $(1,2,2)$ and $(1,1,0)$, $9+2=11$ but $\|(2,3,2)\|^2=17$: the extra $6$ is $2\,\mathbf x^{\mathsf T}\mathbf y$.

**Orthogonal vectors are independent.** If nonzero $\mathbf v_1,\dots,\mathbf v_k$ are mutually orthogonal and $c_1\mathbf v_1+\dots+c_k\mathbf v_k=\mathbf 0$, take the dot product with $\mathbf v_j$: all terms vanish except $c_j\|\mathbf v_j\|^2$, so $c_j=0$. Only $\mathbf 0$ is orthogonal to itself.

## Orthogonal subspaces and complements

**Definition.** Subspaces $V$ and $W$ are **orthogonal** if $\mathbf v^{\mathsf T}\mathbf w=0$ for every $\mathbf v\in V$ and every $\mathbf w\in W$. Then $V\cap W=\{\mathbf 0\}$, and their dimensions add to at most $n$ (their sum is a direct sum, [[sums-intersections-and-kronecker-products]]). It is enough to check basis vectors: if each basis vector of $V$ is orthogonal to each basis vector of $W$, every combination is too.

**Definition.** The **orthogonal complement** of $V$ in $\mathbb R^n$ is

$$
V^\perp=\{\mathbf w\in\mathbb R^n:\ \mathbf v^{\mathsf T}\mathbf w=0\ \text{for all }\mathbf v\in V\},
$$

the set of *all* vectors orthogonal to $V$ ("V perp"). It is a subspace. If the rows of a matrix $\mathbf A$ are a basis of $V$, then $\mathbf w\perp V$ means $\mathbf A\mathbf w=\mathbf 0$, so

$$
V^\perp=N(\mathbf A),\qquad\dim V^\perp=n-\dim V .
$$

!!! example "Complements in $\mathbb R^3$ and $\mathbb R^4$"

    - The plane $V$ spanned by $(1,1,0)$ and $(1,0,1)$: $V^\perp$ is the nullspace of $\begin{bmatrix}1&1&0\\1&0&1\end{bmatrix}$, the line through $(-1,1,1)$.
    - The line through $(1,1,1,1)$ in $\mathbb R^4$: its complement is the 3-dimensional space $x_1+x_2+x_3+x_4=0$, with basis $(-1,1,0,0)$, $(-1,0,1,0)$, $(-1,0,0,1)$.
    - The $z$ axis and the $xy$ plane are complements in $\mathbb R^3$. The $z$ axis and the $x$ axis are orthogonal but *not* complements: the $y$ direction is missing.

Taking the complement twice gives back the original subspace: $(V^\perp)^\perp=V$.

## The Fundamental Theorem, Part II

For an $m\times n$ matrix $\mathbf A$:

$$
N(\mathbf A)=C(\mathbf A^{\mathsf T})^\perp\ \text{ in }\mathbb R^n,\qquad
N(\mathbf A^{\mathsf T})=C(\mathbf A)^\perp\ \text{ in }\mathbb R^m .
\label{complements}
$$

**Proof.** $\mathbf A\mathbf x=\mathbf 0$ says, row by row,

$$
\begin{bmatrix}\text{row }1\\\vdots\\\text{row }m\end{bmatrix}\mathbf x=\begin{bmatrix}0\\\vdots\\0\end{bmatrix}:\qquad(\text{row }i)\cdot\mathbf x=0\ \text{for every }i .
$$

So $\mathbf x$ is orthogonal to every row, hence to every combination of rows: $N(\mathbf A)\perp C(\mathbf A^{\mathsf T})$. Conversely, a vector orthogonal to every row satisfies each of these equations, so it is in the nullspace. Thus the nullspace is *all* of the orthogonal complement, not just part of it. The second statement is the first applied to $\mathbf A^{\mathsf T}$. $\square$

The dimensions agree with Part I: $r+(n-r)=n$ and $r+(m-r)=m$.

!!! example "The running example"

    For $\mathbf A=\begin{bmatrix}1&2&1&1\\2&4&3&4\\3&6&4&5\end{bmatrix}$ of [[solving-ax-0-and-ax-b]], each of the three rows has zero dot product with each nullspace vector $(-2,1,0,0)$ and $(1,0,-2,1)$, and each of the four columns has zero dot product with the left-nullspace vector $(-1,-1,1)$.

## Splitting a vector: $\mathbf x=\mathbf x_r+\mathbf x_n$

Because $C(\mathbf A^{\mathsf T})$ and $N(\mathbf A)$ are complements in $\mathbb R^n$, **every $\mathbf x$ splits uniquely** as

$$
\mathbf x=\mathbf x_r+\mathbf x_n,\qquad\mathbf x_r\in C(\mathbf A^{\mathsf T}),\quad\mathbf x_n\in N(\mathbf A),\quad\mathbf x_r\perp\mathbf x_n .
$$

To find the parts, write $\mathbf x$ in a basis made of a row-space basis followed by a nullspace basis: $r+(n-r)=n$ independent vectors, so they are a basis of $\mathbb R^n$.

!!! example "The simplest case: $\mathbf A=[1\ 1\ 1]$"

    The row space is the line through $(1,1,1)$ and the nullspace is the plane $x+y+z=0$. For $\mathbf x=(2,1,0)$,
    $$
    \mathbf x_r=\tfrac{2+1+0}{3}(1,1,1)=(1,1,1),\qquad\mathbf x_n=\mathbf x-\mathbf x_r=(1,0,-1),
    $$
    and indeed $1+0-1=0$ and $\mathbf x_r\cdot\mathbf x_n=0$.

![The 1 by 3 matrix A = [1 1 1]. The row space is the dashed line through (1, 1, 1); the nullspace is the grey plane x + y + z = 0 perpendicular to it. The vector x = (2, 1, 0) is the sum of its row-space part (1, 1, 1) and its nullspace part (1, 0, −1).](row-space-nullspace-split.png)

For the running $3\times4$ matrix and $\mathbf x=(1,1,1,1)$, solving for the coefficients in the basis $(1,2,0,-1)$, $(0,0,1,2)$, $(-2,1,0,0)$, $(1,0,-2,1)$ gives

$$
\mathbf x_r=\tfrac1{13}(8,16,11,14),\qquad\mathbf x_n=\tfrac1{13}(5,-3,2,-1),\qquad\mathbf x_r\cdot\mathbf x_n=0 .
$$

## What $\mathbf A$ really does

Since $\mathbf A\mathbf x_n=\mathbf 0$,

$$
\mathbf A\mathbf x=\mathbf A\mathbf x_r .
$$

The nullspace part is simply lost; all the action happens on the row space. In the example, $\mathbf A\mathbf x=\mathbf A\mathbf x_r=(5,13,18)$.

**From the row space, $\mathbf A$ is invertible onto the column space.** Every $\mathbf b$ in $C(\mathbf A)$ is $\mathbf A\mathbf x_r$ for **exactly one** $\mathbf x_r$ in the row space. It exists because $\mathbf b=\mathbf A\mathbf x=\mathbf A\mathbf x_r$ for any solution $\mathbf x$. It is unique because if $\mathbf A\mathbf x_r=\mathbf A\mathbf x_r'$, then $\mathbf x_r-\mathbf x_r'$ lies in the row space *and* in the nullspace, which meet only in $\mathbf 0$. (Adding $3(-2,1,0,0)$ to $\mathbf x$ above changes $\mathbf x_n$ but not $\mathbf x_r$.) So an $r$-dimensional space is carried one-to-one onto an $r$-dimensional space: every matrix is invertible "in the middle". The inverse of that piece is the pseudoinverse ([[pseudoinverse-and-the-svd-subspaces]]), and the particular solution $\mathbf x_r$ is the shortest solution of $\mathbf A\mathbf x=\mathbf b$.

## When is $\mathbf A\mathbf x=\mathbf b$ solvable?

The second complement statement gives a test with no elimination:

$$
\mathbf A\mathbf x=\mathbf b\ \text{has a solution}\iff\mathbf b\perp N(\mathbf A^{\mathsf T})\iff\mathbf y^{\mathsf T}\mathbf b=0\ \text{whenever }\mathbf A^{\mathsf T}\mathbf y=\mathbf 0 .
$$

Either $\mathbf A\mathbf x=\mathbf b$ has a solution, or there is a $\mathbf y$ with $\mathbf A^{\mathsf T}\mathbf y=\mathbf 0$ and $\mathbf y^{\mathsf T}\mathbf b\ne0$, never both (the **Fredholm alternative**). For the running matrix, $\mathbf y=(-1,-1,1)$: $\mathbf b=(1,2,3)$ passes ($-1-2+3=0$) and $\mathbf b=(1,1,1)$ fails ($-1$). In a circuit, this is Kirchhoff's voltage law ([[graphs-and-networks]]).

**In chemistry.** The occupied molecular orbitals span a subspace of the one-electron space, and the virtual orbitals span its orthogonal complement. Every function of the space has exactly one occupied part and one virtual part. The closed-shell density matrix is the projector onto the occupied part ([[projections-and-projection-matrices]], [[one-particle-rdm]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Calling meeting planes orthogonal subspaces.** Two walls share a line; orthogonal subspaces share only $\mathbf 0$.
    - **Confusing "orthogonal" with "complement".** The $x$ and $z$ axes are orthogonal; the complement of the $z$ axis is the whole $xy$ plane.
    - **Putting the row space and the column space together.** The row space pairs with the nullspace (in $\mathbb R^n$); the column space with the left nullspace (in $\mathbb R^m$).
    - **Checking orthogonality on a few vectors only.** It must hold for basis vectors of both subspaces (then it holds for all).

## Where it leads

Finding $\mathbf x_r$, or the part of $\mathbf b$ in $C(\mathbf A)$, is a projection: [[projections-and-projection-matrices]]. When $\mathbf b$ is not in the column space, the error of the best approximation lies in the left nullspace, which is the geometry of [[least-squares-and-the-normal-equations]]. The singular value decomposition gives orthonormal bases for all four subspaces at once ([[pseudoinverse-and-the-svd-subspaces]]).

## Check yourself

1. Find all vectors orthogonal to both $(1,3,1)$ and $(2,7,2)$.
2. Can a matrix have $(1,2,-3)$ in its row space and $(2,-3,5)$ in its nullspace?
3. Find the orthogonal complement of the plane spanned by $(1,1,0)$ and $(1,0,1)$, and split $\mathbf x=(3,0,0)$ into a part in the plane and a part in the complement.
4. Explain why $\mathbf A\mathbf x=\mathbf b$ and $\mathbf A^{\mathsf T}\mathbf y=\mathbf 0$ with $\mathbf y^{\mathsf T}\mathbf b=1$ cannot both have solutions.
5. If $V$ is a subspace of $\mathbb R^5$ of dimension 2, what is $\dim V^\perp$? Can a $3\times5$ matrix have $V$ as its row space and as its nullspace at once?
6. Show that if $\mathbf A^{\mathsf T}\mathbf A\mathbf x=\mathbf 0$ then $\mathbf A\mathbf x=\mathbf 0$. (Hint: compute $\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf A\mathbf x$.)

<details class="answers" markdown="1">
<summary>Answers</summary>

1. The nullspace of $\begin{bmatrix}1&3&1\\2&7&2\end{bmatrix}$: multiples of $(-1,0,1)$.
2. No: row space and nullspace are orthogonal, but $(1,2,-3)\cdot(2,-3,5)=2-6-15=-19\ne0$.
3. The complement is the line through $\mathbf n=(-1,1,1)$. Its part of $\mathbf x$ is $\frac{\mathbf n\cdot\mathbf x}{\mathbf n\cdot\mathbf n}\mathbf n=-(-1,1,1)=(1,-1,-1)$, and the plane part is $(3,0,0)-(1,-1,-1)=(2,1,1)=(1,1,0)+(1,0,1)$.
4. From the first, $\mathbf y^{\mathsf T}\mathbf b=\mathbf y^{\mathsf T}\mathbf A\mathbf x=(\mathbf A^{\mathsf T}\mathbf y)^{\mathsf T}\mathbf x=0$, contradicting $\mathbf y^{\mathsf T}\mathbf b=1$.
5. $\dim V^\perp=3$. No: row space and nullspace are complements and meet only in $\mathbf 0$, and their dimensions $r$ and $5-r$ cannot both be 2.
6. $\mathbf x^{\mathsf T}\mathbf A^{\mathsf T}\mathbf A\mathbf x=(\mathbf A\mathbf x)^{\mathsf T}(\mathbf A\mathbf x)=\|\mathbf A\mathbf x\|^2=0$, so $\mathbf A\mathbf x=\mathbf 0$. (Hence $\mathbf A^{\mathsf T}\mathbf A$ and $\mathbf A$ have the same nullspace.)

</details>

## Summary

- $\mathbf x\perp\mathbf y\iff\mathbf x^{\mathsf T}\mathbf y=0\iff$ Pythagoras holds; orthogonal nonzero vectors are independent.
- $V^\perp$ = all vectors orthogonal to $V$; $\dim V+\dim V^\perp=n$; $(V^\perp)^\perp=V$.
- Fundamental Theorem, Part II: $N(\mathbf A)=C(\mathbf A^{\mathsf T})^\perp$, $N(\mathbf A^{\mathsf T})=C(\mathbf A)^\perp$.
- $\mathbf x=\mathbf x_r+\mathbf x_n$ uniquely; $\mathbf A\mathbf x=\mathbf A\mathbf x_r$; $\mathbf A$ is one-to-one from row space onto column space.
- $\mathbf A\mathbf x=\mathbf b$ is solvable iff $\mathbf b\perp N(\mathbf A^{\mathsf T})$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 3.1, pp. 159-170 (orthogonal vectors and Pythagoras, orthogonal subspaces, orthogonal complements, the Fundamental Theorem Part II, the splitting $\mathbf x=\mathbf x_r+\mathbf x_n$, the matrix as an invertible map from row space to column space, the solvability condition); Problems 3.1.6, 3.1.15, 3.1.9 and 3.1.11 are the models for exercises 1-4.

The examples are written for this note (the running $3\times4$ matrix comes from [[solving-ax-0-and-ax-b]]); the chemistry remark is an addition. All numbers come from `Claude outputs/part0_strang_batch5.py` (section A), which also draws the figure.
