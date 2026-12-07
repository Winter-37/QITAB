---
id: linear-independence-basis-and-dimension
title: Linear independence, span, basis and dimension
summary: Vectors are linearly independent when the only combination giving zero is the trivial one; put them in the columns of a matrix and they are independent exactly when its nullspace is {0}, i.e. when every column has a pivot. More than m vectors in Rᵐ are always dependent. A basis of a space is an independent set that spans it; every vector then has unique coordinates in that basis. All bases of a space have the same number of vectors, its dimension (proved by writing one basis in terms of the other). Examples: Rⁿ has dimension n, a plane through the origin 2, polynomials of degree ≤ 3 dimension 4, symmetric n×n matrices n(n+1)/2, the solutions of y'' + y = 0 dimension 2. Near-dependence of basis functions shows up as a tiny eigenvalue of the overlap matrix.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, linear-independence, linear-dependence, span, basis, dimension, coordinates, function-space, overlap-matrix, basis-set, strang]
prerequisites: [solving-ax-0-and-ax-b, vector-spaces-and-subspaces]
related: [four-fundamental-subspaces, change-of-basis, gram-schmidt-and-qr-factorization, basis-orthogonalization, orthonormal-functions-and-operators, polynomial-interpolation]
key: independent
order: 100
date: 2026-12-07
---

## Introduction

How big is a subspace? A line through the origin "is one-dimensional" and a plane "is two-dimensional", but what does that mean for the nullspace of a $3\times4$ matrix, or for the set of solutions of a differential equation? This note makes the counting precise. The answer rests on three ideas, **independence**, **span** and **basis**, and one theorem: every basis of a space has the same number of vectors, and that number is the **dimension**.

**Why it matters in quantum chemistry.** Every calculation starts by choosing a **basis set**: a list of functions (Gaussians on the atoms) whose combinations approximate the orbitals. The words are the same as here, and so is the mathematics. If the basis functions are independent, $N$ functions give an $N$-dimensional space and $N$ molecular orbitals. If some are (nearly) combinations of the others, the overlap matrix becomes (nearly) singular and the calculation must remove the redundancy ([[basis-orthogonalization]]).

**The familiar picture.** Two arrows in a plane, not along one line, are enough to reach every point of the plane, and neither is wasted. Three arrows in a plane are one too many: one of them is a combination of the other two. One arrow is too few. "Exactly enough, none wasted" is what a basis is; the number needed is the dimension.

**How this note gets there.** It defines independence and gives a test with matrices (the nullspace), shows why too many vectors are always dependent, defines span and basis and proves that coordinates in a basis are unique, proves that all bases have the same size, and computes dimensions of familiar spaces, including function spaces. It ends with the overlap-matrix illustration, mistakes, exercises and a summary.

## Linear independence

**Definition.** Vectors $\mathbf v_1,\dots,\mathbf v_k$ are **linearly independent** if

$$
c_1\mathbf v_1+c_2\mathbf v_2+\dots+c_k\mathbf v_k=\mathbf 0\quad\text{only when}\quad c_1=c_2=\dots=c_k=0 .
\label{independent}
$$

Otherwise they are **linearly dependent**: some combination with not all coefficients zero gives $\mathbf 0$, and then (dividing by a nonzero coefficient) at least one vector is a combination of the others.

**Small cases.**

- One vector is independent unless it is $\mathbf 0$ (and any set containing $\mathbf 0$ is dependent: $1\cdot\mathbf 0=\mathbf 0$).
- Two vectors are dependent exactly when one is a multiple of the other: they lie on one line.
- Three vectors in $\mathbb R^3$ are dependent exactly when they lie in one plane through the origin.

**The test: put the vectors in the columns of a matrix.** With $\mathbf A=[\mathbf v_1\ \cdots\ \mathbf v_k]$, a combination $c_1\mathbf v_1+\dots+c_k\mathbf v_k$ is $\mathbf A\mathbf c$. So

$$
\text{the columns of }\mathbf A\text{ are independent}\iff N(\mathbf A)=\{\mathbf 0\}\iff\text{every column has a pivot}\iff r=k .
$$

!!! example "Dependent and independent triples in $\mathbb R^3$"

    *$(1,1,0)$, $(0,1,1)$, $(2,3,1)$.* Elimination on $\begin{bmatrix}1&0&2\\1&1&3\\0&1&1\end{bmatrix}$ gives rank 2: the third column has no pivot. Its special solution is $(-2,-1,1)$, i.e.
    $$
    -2(1,1,0)-(0,1,1)+(2,3,1)=(0,0,0):
    $$
    the third vector is $2\mathbf v_1+\mathbf v_2$. **Dependent.**

    *$(1,1,0)$, $(0,1,1)$, $(1,0,1)$.* Now $\det\begin{bmatrix}1&0&1\\1&1&0\\0&1&1\end{bmatrix}=2\ne0$, rank 3, only $\mathbf c=\mathbf 0$. **Independent.**

**Too many vectors are always dependent.** If $k>m$, then $k$ vectors in $\mathbb R^m$ form an $m\times k$ matrix with more columns than rows; at most $m$ columns have pivots, so there is a free variable and a nonzero $\mathbf c$ with $\mathbf A\mathbf c=\mathbf 0$. For example $(1,1)$, $(2,3)$, $(1,2)$ in $\mathbb R^2$: $1(1,1)-1(2,3)+1(1,2)=(0,0)$.

**Rows and pivots.** The nonzero rows of an echelon matrix $\mathbf U$ are independent (a combination giving zero must have coefficient 0 on the first row, because of its pivot, then on the second, and so on), and so are its pivot columns (the same argument from the bottom up).

## Spanning a space

The vectors $\mathbf w_1,\dots,\mathbf w_\ell$ **span** a space $V$ if every vector in $V$ is a combination of them ([[vector-spaces-and-subspaces]]). The columns of $\mathbf A$ span $C(\mathbf A)$ by definition; the standard unit vectors $\mathbf e_1,\dots,\mathbf e_n$ span $\mathbb R^n$. A spanning set may contain useless vectors: $(1,0,0)$, $(0,1,0)$ and $(-2,0,0)$ span the $xy$-plane, but the third is not needed.

Independence and spanning pull in opposite directions. Adding vectors can only help spanning and can only hurt independence. A basis is where the two meet.

## Basis

**Definition.** A **basis** for a vector space $V$ is a set of vectors that

1. is **linearly independent** (not too many), and
2. **spans** $V$ (not too few).

**Coordinates are unique.** If $\mathbf v_1,\dots,\mathbf v_k$ is a basis of $V$, every $\mathbf v\in V$ can be written as $\mathbf v=a_1\mathbf v_1+\dots+a_k\mathbf v_k$ (spanning) in **only one way**: if also $\mathbf v=b_1\mathbf v_1+\dots+b_k\mathbf v_k$, subtracting gives $\mathbf 0=\sum(a_i-b_i)\mathbf v_i$, and independence forces $a_i=b_i$. The numbers $a_1,\dots,a_k$ are the **coordinates** of $\mathbf v$ in this basis.

!!! example "Coordinates in a non-standard basis of $\mathbb R^3$"

    $(1,1,0)$, $(0,1,1)$, $(1,0,1)$ are independent (above) and three independent vectors in $\mathbb R^3$ span it (shown below), so they are a basis. The coordinates of $\mathbf v=(2,3,1)$ solve
    $$
    a(1,1,0)+b(0,1,1)+c(1,0,1)=(2,3,1)\quad\Rightarrow\quad a=2,\ b=1,\ c=0 .
    $$
    In the standard basis the same vector has coordinates $(2,3,1)$. Same vector, different coordinates: how coordinates change from one basis to another is [[change-of-basis]].

**A space has many bases.** The columns of any invertible $n\times n$ matrix are a basis of $\mathbb R^n$. What all bases share is their *number* of vectors.

**Bases for the subspaces of a matrix.** For the column space, the **pivot columns** are a basis; for the nullspace, the **special solutions** ([[solving-ax-0-and-ax-b]]). Both facts are proved in [[four-fundamental-subspaces]].

## Dimension

**Theorem.** If $\mathbf v_1,\dots,\mathbf v_m$ and $\mathbf w_1,\dots,\mathbf w_n$ are both bases of the same space $V$, then $m=n$.

**Proof.** Suppose $n>m$. Each $\mathbf w_j$ is in $V$, so it is a combination of the $\mathbf v$'s (they span): $\mathbf w_j=\sum_ia_{ij}\mathbf v_i$. Collect the coefficients in an $m\times n$ matrix $\mathbf A=(a_{ij})$ and write this, column by column, as

$$
[\mathbf w_1\ \cdots\ \mathbf w_n]=[\mathbf v_1\ \cdots\ \mathbf v_m]\,\mathbf A,\qquad\text{i.e.}\qquad\mathbf W=\mathbf V\mathbf A .
$$

$\mathbf A$ has more columns than rows ($n>m$), so there is a nonzero $\mathbf x$ with $\mathbf A\mathbf x=\mathbf 0$. Then $\mathbf W\mathbf x=\mathbf V\mathbf A\mathbf x=\mathbf 0$: a nontrivial combination of the $\mathbf w$'s gives zero, contradicting their independence. So $n\le m$. Exchanging the roles of the two bases gives $m\le n$. $\square$

**Definition.** The **dimension** $\dim V$ of a space is the number of vectors in any basis. The zero space $\{\mathbf 0\}$ has dimension 0 (its basis is empty).

**Consequences.** In a space of dimension $d$:

- any $d+1$ vectors are dependent (the proof above, with the $\mathbf v$'s a basis);
- any $d-1$ vectors fail to span (otherwise a basis with fewer than $d$ vectors could be extracted);
- **any $d$ independent vectors form a basis**, and any $d$ vectors that span form a basis. (If $d$ independent vectors did not span, adding a vector outside their span would give $d+1$ independent vectors.)
- Any independent set can be **extended** to a basis by adding vectors, and any spanning set can be **reduced** to a basis by discarding vectors.

This is why the only subspaces of $\mathbb R^3$ are $\{\mathbf 0\}$, lines, planes and $\mathbb R^3$: dimensions 0, 1, 2, 3.

!!! example "A plane in $\mathbb R^3$ and two of its bases"

    The plane $x-2y+z=0$ is the nullspace of the $1\times3$ matrix $[1\ \,-2\ \,1]$. One pivot, two free variables, so the special solutions $(2,1,0)$ and $(-1,0,1)$ are a basis and the dimension is 2. Another basis: $(1,1,1)$ and $(1,0,-1)$ (both satisfy the equation, and neither is a multiple of the other). Three vectors in the plane, such as $(1,1,1)$, $(1,0,-1)$, $(2,1,0)$, must be dependent: indeed $(2,1,0)=(1,1,1)+(1,0,-1)$. The vector $(1,1,1)$ has coordinates $(1,1)$ in the first basis: $(2,1,0)+(-1,0,1)$.

## Dimensions of familiar spaces

| space | a basis | dimension |
|---|---|---|
| $\mathbb R^n$ | $\mathbf e_1,\dots,\mathbf e_n$ | $n$ |
| a line / plane through $\mathbf 0$ in $\mathbb R^3$ | one / two independent vectors in it | 1 / 2 |
| $C(\mathbf A)$, $\mathbf A$ of rank $r$ | the $r$ pivot columns of $\mathbf A$ | $r$ |
| $N(\mathbf A)$, $\mathbf A$ is $m\times n$ of rank $r$ | the $n-r$ special solutions | $n-r$ |
| $m\times n$ matrices | the $mn$ matrices with a single 1 | $mn$ |
| symmetric $n\times n$ matrices | one matrix per entry on or above the diagonal | $n(n+1)/2$ |
| antisymmetric $n\times n$ matrices | one per entry above the diagonal | $n(n-1)/2$ |
| polynomials of degree $\le3$ | $1,\,t,\,t^2,\,t^3$ | 4 |
| polynomials of degree $\le3$ with $p(1)=0$ | $t-1,\ t^2-1,\ t^3-1$ | 3 |
| solutions of $y''+y=0$ | $\cos x,\ \sin x$ | 2 |
| all functions on $[0,1]$ | no finite basis | infinite |

The symmetric-matrix count matters in practice: a symmetric $n\times n$ matrix, like an overlap or Fock matrix, has $n(n+1)/2$ independent entries, and the antisymmetric matrices of dimension $n(n-1)/2$ are exactly the independent orbital-rotation parameters ([[unitary-matrices-exponential-logarithm]]).

**Independence of functions.** Functions $f_1,\dots,f_k$ are independent if $c_1f_1(x)+\dots+c_kf_k(x)=0$ **for all** $x$ forces every $c_i=0$. For $1,t,t^2,t^3$: a polynomial of degree at most 3 that vanishes everywhere has all coefficients zero. That this basis has exactly 4 elements is the reason a cubic is determined by its values at 4 distinct points ([[polynomial-interpolation]]).

## Near-dependence: the overlap matrix

In exact arithmetic vectors are either independent or not. In computation the important question is *how* independent. For basis functions $\chi_1,\dots,\chi_N$ with overlap matrix $S_{\mu\nu}=\int\chi_\mu\chi_\nu$ (a Gram matrix, [[inverses-and-transposes]]):

- if some combination $\sum c_\mu\chi_\mu$ is exactly zero, then $\mathbf S\mathbf c=\mathbf 0$ and $\mathbf S$ is singular: the functions are dependent;
- if some combination is merely *small*, $\mathbf S$ has a small eigenvalue: the functions are **nearly dependent**.

!!! example "Three Gaussians on $[0,1]$"

    For $\chi_a(x)=e^{-ax^2}$ with $a=1$, $1.1$ and $5$, integrated over $0\le x\le1$, the overlap matrix has eigenvalues $2.1\times10^{-5}$, $0.050$ and $1.40$. The functions with $a=1$ and $a=1.1$ are almost the same function, so one combination of the three is nearly zero, and the smallest eigenvalue is tiny. Solving equations with such an $\mathbf S$ is ill-conditioned ([[band-matrices-and-the-second-difference-matrix]]); quantum-chemistry codes therefore drop the eigenvector directions whose overlap eigenvalue falls below a threshold such as $10^{-6}$ (canonical orthogonalization, [[basis-orthogonalization]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Checking independence pairwise.** Three vectors can be pairwise non-parallel and still dependent (they lie in one plane): $(1,1,0)$, $(0,1,1)$, $(2,3,1)$.
    - **Calling a set a basis because it spans.** It must also be independent, and vice versa.
    - **Saying "the basis" of a space.** A space has infinitely many bases; only the dimension is fixed.
    - **Taking the basis of $C(\mathbf A)$ from $\mathbf U$ or $\mathbf R$.** Use the *pivot columns of $\mathbf A$*; the columns of $\mathbf U$ span a different space.
    - **Counting the vectors in a spanning set as the dimension.** Only an independent spanning set counts.
    - **Treating "nearly dependent" as "independent".** In floating point a tiny overlap eigenvalue behaves like a dependence.

## Where it leads

The dimensions of all four subspaces of a matrix, and the theorem that row rank equals column rank, are in [[four-fundamental-subspaces]]. How coordinates change between bases is [[change-of-basis]]; turning any basis into an orthonormal one is [[gram-schmidt-and-qr-factorization]]. Bases of function spaces with infinitely many members, such as Fourier series and orthogonal polynomials, are in [[orthonormal-functions-and-operators]].

## Check yourself

1. Which of these are bases of $\mathbb R^3$? (a) $(1,2,0)$, $(0,1,-1)$; (b) $(1,1,-1)$, $(2,3,4)$, $(4,1,-1)$, $(0,1,-1)$; (c) $(1,2,2)$, $(-1,2,1)$, $(0,8,0)$; (d) $(1,2,2)$, $(-1,2,1)$, $(0,8,6)$.
2. Show that $(1,1)$, $(2,3)$, $(1,2)$ are dependent by finding the combination that gives zero.
3. Find a basis and the dimension of the plane $x+y+z=0$, and the coordinates of $(1,-2,1)$ in your basis.
4. The functions $y=A\cos x+B\cos2x+C\cos3x$ form a space of dimension 3. Find a basis for the subspace with $y(0)=0$.
5. What is the dimension of the space of $2\times2$ matrices with trace zero? Give a basis.
6. Explain why a basis of $\mathbb R^n$ must contain exactly $n$ vectors, using the facts about $\mathbf A\mathbf c=\mathbf 0$ for wide and tall matrices.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. (a) Independent but only two vectors: they do not span $\mathbb R^3$. Not a basis. (b) Four vectors in $\mathbb R^3$: dependent (they do span, rank 3). Not a basis. (c) Rank 3: a basis. (d) Rank 2: $-2(1,2,2)-2(-1,2,1)+(0,8,6)=\mathbf 0$. Not a basis.
2. $1\cdot(1,1)-1\cdot(2,3)+1\cdot(1,2)=(0,0)$.
3. Special solutions of $[1\ 1\ 1]$: $(-1,1,0)$ and $(-1,0,1)$, dimension 2. $(1,-2,1)=a(-1,1,0)+b(-1,0,1)$ needs $a=-2$, $b=1$; check the first component: $2-1=1$. Coordinates $(-2,1)$.
4. $y(0)=A+B+C=0$, a plane in the 3-dimensional space of coefficients, so dimension 2. Basis: $\cos x-\cos2x$ and $\cos2x-\cos3x$.
5. $a_{11}+a_{22}=0$ leaves 3 free entries: dimension 3. Basis $\begin{bmatrix}1&0\\0&-1\end{bmatrix}$, $\begin{bmatrix}0&1\\0&0\end{bmatrix}$, $\begin{bmatrix}0&0\\1&0\end{bmatrix}$.
6. Put the basis vectors in the columns of an $n\times k$ matrix. Independence needs a pivot in every column, so $k\le n$. Spanning $\mathbb R^n$ needs $\mathbf A\mathbf c=\mathbf b$ solvable for every $\mathbf b$, i.e. a pivot in every row, so $k\ge n$. Hence $k=n$.

</details>

## Summary

- Independent: only the trivial combination gives $\mathbf 0$. Test: columns of $\mathbf A$ independent $\iff N(\mathbf A)=\{\mathbf 0\}\iff r=$ number of columns.
- More than $m$ vectors in $\mathbb R^m$ are dependent.
- Basis = independent + spanning; coordinates in a basis are unique.
- All bases of a space have the same size: the dimension. In dimension $d$, $d$ independent vectors are automatically a basis.
- $\dim C(\mathbf A)=r$, $\dim N(\mathbf A)=n-r$; symmetric $n\times n$: $n(n+1)/2$; polynomials of degree $\le3$: 4.
- Near-dependence = small eigenvalue of the overlap (Gram) matrix.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.3, pp. 103-110 (linear independence, the nullspace test, $n>m$ implies dependence, spanning, basis and uniqueness of coordinates, dimension and the proof that all bases have the same size, extending and reducing to a basis, function spaces); Problems 2.3.39, 2.3.42 and 2.3.44 are the models for exercises 4 and 1.

The examples are written for this note. The proof of the dimension theorem follows Strang's $\mathbf W=\mathbf V\mathbf A$ argument. The overlap-matrix example (three Gaussians on $[0,1]$) and the link to orbital-rotation parameters are additions. All numbers come from `Claude outputs/part0_strang_batch3.py` (section C).
