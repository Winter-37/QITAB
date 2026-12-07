---
id: four-fundamental-subspaces
title: The four fundamental subspaces and the rank
summary: Every m×n matrix A of rank r has four subspaces. The column space C(A) and the left nullspace N(Aᵀ) live in Rᵐ; the row space C(Aᵀ) and the nullspace N(A) live in Rⁿ. Their dimensions are r, m − r, r and n − r (the Fundamental Theorem of Linear Algebra, Part I). Bases come from elimination: the pivot columns of A, the last m − r rows of the elimination matrix E (EA = U), the nonzero rows of R, and the special solutions. Row operations keep the row space and the nullspace, and keep every dependence among the columns, so row rank equals column rank. Full row rank (r = m) means a solution exists for every b and A has a right inverse; full column rank (r = n) means at most one solution and A has a left inverse. Rank-one matrices are columns times rows, uvᵀ.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, four-fundamental-subspaces, column-space, nullspace, row-space, left-nullspace, rank, rank-nullity, row-rank-equals-column-rank, one-sided-inverse, rank-one-matrix, fundamental-theorem-of-linear-algebra, strang]
prerequisites: [linear-independence-basis-and-dimension, solving-ax-0-and-ax-b, inverses-and-transposes]
related: [orthogonal-subspaces-and-complements, graphs-and-networks, least-squares-and-the-normal-equations, pseudoinverse-and-the-svd-subspaces, polar-and-singular-value-decompositions, schmidt-decomposition-and-dmet-bath, polynomial-interpolation]
key: fundamental
order: 110
date: 2026-12-07
---

## Introduction

The last three notes found two subspaces attached to a matrix: the column space, which says which right-hand sides can be reached, and the nullspace, which says how much freedom a solution has. Transposing the matrix gives two more, and the four together tell the whole story of $\mathbf A\mathbf x=\mathbf b$. Strang calls the result the **Fundamental Theorem of Linear Algebra**; this note proves its first half, the dimensions, and [[orthogonal-subspaces-and-complements]] the second half, the right angles between them.

**The familiar picture.** A matrix $\mathbf A$ ($m\times n$) takes an input $\mathbf x\in\mathbb R^n$ to an output $\mathbf A\mathbf x\in\mathbb R^m$. In the input space, some directions are "killed" (sent to zero): they form the **nullspace**. In the output space, only some directions are "reached": they form the **column space**. The other two subspaces are their partners: the **row space** in the input space holds the directions $\mathbf A$ does not kill, and the **left nullspace** in the output space holds the directions $\mathbf A$ never reaches. A single number, the **rank** $r$, fixes the size of all four.

**Why it matters.** Questions such as "how many independent equations does this system really contain?", "how many independent orbitals does this density matrix describe?" and "how many bath orbitals can a fragment of $n$ orbitals couple to?" are all questions about the rank and the four subspaces. The last one is the dimension count behind the DMET bath ([[schmidt-decomposition-and-dmet-bath]]).

**How this note gets there.** It defines the four subspaces and where they live, finds a basis for each on the running example of [[solving-ax-0-and-ax-b]], proves the dimension formulas (including row rank = column rank), draws all four for a small rank-one matrix, then treats full-rank matrices and one-sided inverses, rank-one matrices, and the list of equivalent conditions for invertibility. It ends with mistakes, exercises and a summary.

## The four subspaces

For an $m\times n$ matrix $\mathbf A$:

| subspace | definition | lives in | dimension |
|---|---|---|---|
| column space $C(\mathbf A)$ | all combinations of the columns; all $\mathbf A\mathbf x$ | $\mathbb R^m$ | $r$ |
| nullspace $N(\mathbf A)$ | all $\mathbf x$ with $\mathbf A\mathbf x=\mathbf 0$ | $\mathbb R^n$ | $n-r$ |
| row space $C(\mathbf A^{\mathsf T})$ | all combinations of the rows | $\mathbb R^n$ | $r$ |
| left nullspace $N(\mathbf A^{\mathsf T})$ | all $\mathbf y$ with $\mathbf A^{\mathsf T}\mathbf y=\mathbf 0$, i.e. $\mathbf y^{\mathsf T}\mathbf A=\mathbf 0^{\mathsf T}$ | $\mathbb R^m$ | $m-r$ |

The row space is the column space of $\mathbf A^{\mathsf T}$ (the rows of $\mathbf A$ are the columns of $\mathbf A^{\mathsf T}$, written as column vectors). The left nullspace is called that because $\mathbf y$ multiplies $\mathbf A$ from the **left**: $\mathbf y^{\mathsf T}\mathbf A=\mathbf 0^{\mathsf T}$ says that the combination of the **rows** of $\mathbf A$ with coefficients $y_1,\dots,y_m$ is the zero row.

The last column is the **Fundamental Theorem of Linear Algebra, Part I**:

$$
\dim C(\mathbf A)=\dim C(\mathbf A^{\mathsf T})=r,\qquad
\dim N(\mathbf A)=n-r,\qquad
\dim N(\mathbf A^{\mathsf T})=m-r .
\label{fundamental}
$$

Note the two sums: $r+(n-r)=n$ in the input space and $r+(m-r)=m$ in the output space.

## Bases from elimination: the running example

$$
\mathbf A=\begin{bmatrix}1&2&1&1\\2&4&3&4\\3&6&4&5\end{bmatrix},\quad
\mathbf U=\begin{bmatrix}1&2&1&1\\0&0&1&2\\0&0&0&0\end{bmatrix},\quad
\mathbf R=\begin{bmatrix}1&2&0&-1\\0&0&1&2\\0&0&0&0\end{bmatrix},
$$

with $m=3$, $n=4$, pivots in columns 1 and 3, rank $r=2$ ([[solving-ax-0-and-ax-b]]).

**1. Row space ($\dim=r=2$).** Row operations replace rows by combinations of rows, and every step can be undone. So the rows of $\mathbf U$ and $\mathbf R$ span the **same** row space as the rows of $\mathbf A$. The nonzero rows of $\mathbf R$ are independent (each has a 1 where the others have 0), so they are a basis:

$$
C(\mathbf A^{\mathsf T})=\operatorname{span}\bigl((1,2,0,-1),\ (0,0,1,2)\bigr).
$$

**2. Nullspace ($\dim=n-r=2$).** Row operations do not change the solutions of $\mathbf A\mathbf x=\mathbf 0$. The special solutions are a basis: they span (every solution is a combination of them) and they are independent (special solution $j$ has a 1 in free position $j$ where the others have 0):

$$
N(\mathbf A)=\operatorname{span}\bigl((-2,1,0,0),\ (1,0,-2,1)\bigr).
$$

**3. Column space ($\dim=r=2$).** Here row operations **do** change the space: $C(\mathbf U)$ consists of vectors with third component 0, while $C(\mathbf A)$ does not. What they preserve is every **dependence** among the columns: $\mathbf A\mathbf x=\mathbf 0$ exactly when $\mathbf U\mathbf x=\mathbf 0$, so a combination of columns of $\mathbf A$ is zero exactly when the same combination of the columns of $\mathbf U$ is zero. In $\mathbf U$ the pivot columns are independent and every other column is a combination of them; therefore the same holds for the corresponding columns of $\mathbf A$. **A basis of $C(\mathbf A)$ is the pivot columns of $\mathbf A$ itself:**

$$
C(\mathbf A)=\operatorname{span}\bigl((1,2,3),\ (1,3,4)\bigr).
$$

The dependencies are the special solutions: column 2 $=2\times$column 1, and column 4 $=-$column 1 $+\,2\times$column 3.

**4. Left nullspace ($\dim=m-r=1$).** Elimination itself finds it. Collect the elimination steps in one matrix $\mathbf E$ with $\mathbf E\mathbf A=\mathbf U$ (with row exchanges, $\mathbf E=\mathbf L^{-1}\mathbf P$). The last $m-r$ rows of $\mathbf U$ are zero, so the last $m-r$ rows of $\mathbf E$ are combinations of the rows of $\mathbf A$ that give zero: they lie in $N(\mathbf A^{\mathsf T})$. Here the steps were "row 2 $-$ 2 row 1, row 3 $-$ 3 row 1, row 3 $-$ row 2", so

$$
\mathbf E=\begin{bmatrix}1&0&0\\-2&1&0\\-1&-1&1\end{bmatrix},\qquad
\mathbf E\mathbf A=\mathbf U,\qquad
N(\mathbf A^{\mathsf T})=\operatorname{span}\bigl((-1,-1,1)\bigr).
$$

Check: $-(\text{row 1})-(\text{row 2})+(\text{row 3})=(-1-2+3,\,-2-4+6,\,-1-3+4,\,-1-4+5)=\mathbf 0$. This $\mathbf y$ is exactly the solvability condition of [[solving-ax-0-and-ax-b]]: $\mathbf A\mathbf x=\mathbf b$ is solvable iff $-b_1-b_2+b_3=0$, that is iff $\mathbf y\cdot\mathbf b=0$. In general:

$$
\mathbf b\in C(\mathbf A)\iff\mathbf y\cdot\mathbf b=0\ \text{ for every }\mathbf y\in N(\mathbf A^{\mathsf T}).
$$

(This is the first glimpse of the orthogonality proved in [[orthogonal-subspaces-and-complements]]: every row is perpendicular to every nullspace vector, and every column to every left-nullspace vector, as the reader can check on this example.)

## Why the dimensions are what they are

The arguments above already contain the proof of Eq. [[#fundamental]] for any matrix:

- **Row space:** the $r$ nonzero rows of $\mathbf R$ are a basis, so $\dim C(\mathbf A^{\mathsf T})=r$.
- **Column space:** the $r$ pivot columns of $\mathbf A$ are a basis, so $\dim C(\mathbf A)=r$.
- **Nullspace:** the $n-r$ special solutions are a basis, so $\dim N(\mathbf A)=n-r$.
- **Left nullspace:** apply the nullspace count to $\mathbf A^{\mathsf T}$, an $n\times m$ matrix whose rank is also $r$ (its column space is the row space of $\mathbf A$): $\dim N(\mathbf A^{\mathsf T})=m-r$.

**Row rank equals column rank.** The first two lines say that the number of independent rows equals the number of independent columns, for **every** matrix. For a $10\times12$ matrix this is not at all obvious; here it follows from counting pivots. It also says that a square matrix with independent rows has independent columns.

**Rank–nullity.** $\dim C(\mathbf A)+\dim N(\mathbf A)=n$: the number of reached dimensions plus the number of killed dimensions is the number of input dimensions.

## A picture: a rank-one $2\times2$ matrix

$$
\mathbf A=\begin{bmatrix}2&4\\1&2\end{bmatrix}:\quad m=n=2,\quad r=1 .
$$

- column space: multiples of $(2,1)$ (column 2 is twice column 1);
- nullspace: multiples of $(-2,1)$, since $-2(2,1)+(4,2)=\mathbf 0$;
- row space: multiples of $(1,2)$ (row 1 is twice row 2);
- left nullspace: multiples of $(1,-2)$, since $(\text{row }1)-2(\text{row }2)=\mathbf 0$.

All four are lines (dimensions $1,1,1,1$). In each plane the two lines are **perpendicular**: $(1,2)\cdot(-2,1)=0$ and $(2,1)\cdot(1,-2)=0$. That is no accident; it is the second half of the fundamental theorem. If the last entry changes from 2 to 3, the rank becomes 2, the column and row spaces become all of $\mathbb R^2$, and the two nullspaces shrink to $\{\mathbf 0\}$.

![The four subspaces of the rank-one matrix A with rows (2, 4) and (1, 2). In the input space R², the row space (multiples of (1,2)) and the nullspace (multiples of (−2,1)) are perpendicular lines. In the output space R², the column space (multiples of (2,1)) and the left nullspace (multiples of (1,−2)) are perpendicular lines.](four-subspaces-rank-one.png)

## Full rank: existence, uniqueness and one-sided inverses

Always $r\le m$ and $r\le n$. The two extreme cases have clean meanings.

**Full row rank, $r=m$ (requires $m\le n$).** There are no zero rows in $\mathbf U$, no conditions on $\mathbf b$: **$\mathbf A\mathbf x=\mathbf b$ has at least one solution for every $\mathbf b$**, and $C(\mathbf A)=\mathbb R^m$. Then $\mathbf A$ has a **right inverse** $\mathbf C$ ($n\times m$) with $\mathbf A\mathbf C=\mathbf I_m$, and $\mathbf x=\mathbf C\mathbf b$ is a solution. One right inverse is $\mathbf C=\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$; that $\mathbf A\mathbf A^{\mathsf T}$ is invertible when $r=m$ is shown in [[least-squares-and-the-normal-equations]].

**Full column rank, $r=n$ (requires $m\ge n$).** No free variables, $N(\mathbf A)=\{\mathbf 0\}$: **$\mathbf A\mathbf x=\mathbf b$ has at most one solution**. Then $\mathbf A$ has a **left inverse** $\mathbf B$ ($n\times m$) with $\mathbf B\mathbf A=\mathbf I_n$, and a solution, if it exists, is $\mathbf x=\mathbf B\mathbf b$. One left inverse is $\mathbf B=(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$.

!!! example "One-sided inverses of a $2\times3$ matrix"

    $\mathbf A=\begin{bmatrix}1&0&0\\0&2&0\end{bmatrix}$ has $r=m=2$. Every matrix of the form
    $$
    \mathbf C=\begin{bmatrix}1&0\\0&\tfrac12\\c_{31}&c_{32}\end{bmatrix}
    $$
    satisfies $\mathbf A\mathbf C=\mathbf I_2$, for any $c_{31},c_{32}$: right inverses exist but are not unique (existence without uniqueness). The formula $\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$ picks $c_{31}=c_{32}=0$, the choice that later turns out to be the pseudoinverse ([[pseudoinverse-and-the-svd-subspaces]]). $\mathbf A$ has no left inverse: $\mathbf B\mathbf A$ always has a zero third column. The transpose $\mathbf A^{\mathsf T}$ ($3\times2$, $r=n=2$) has left inverses $\mathbf B$ with $\mathbf B\mathbf A^{\mathsf T}=\mathbf I_2$, and $\mathbf A^{\mathsf T}\mathbf x=\mathbf b$ is solvable only when $b_3=0$ (uniqueness without existence).

**Square matrices.** For $m=n$ the two cases coincide: $r=m$ if and only if $r=n$. Existence for every $\mathbf b$ implies uniqueness, and uniqueness implies existence; a one-sided inverse is automatically two-sided ([[inverses-and-transposes]]). All of the following are therefore equivalent for an $n\times n$ matrix:

1. $\mathbf A$ is invertible;
2. the rank is $n$; elimination gives $n$ pivots ($\mathbf P\mathbf A=\mathbf L\mathbf D\mathbf U$ with nonzero $\mathbf D$);
3. the columns are independent ($N(\mathbf A)=\{\mathbf 0\}$);
4. the columns span $\mathbb R^n$ ($\mathbf A\mathbf x=\mathbf b$ solvable for every $\mathbf b$);
5. the rows are independent; the rows span $\mathbb R^n$;
6. $\det\mathbf A\ne0$ ([[matrices-and-determinants]]);
7. $0$ is not an eigenvalue of $\mathbf A$ ([[eigenvalues-and-eigenvectors]]).

**An application: polynomial interpolation.** A polynomial $p(t)=x_1+x_2t+\dots+x_nt^{n-1}$ through $n$ points $(t_i,b_i)$ with distinct $t_i$ solves a square system whose matrix has rows $(1,t_i,t_i^2,\dots,t_i^{n-1})$, the **Vandermonde matrix**. Uniqueness is easy: a nonzero polynomial of degree $n-1$ cannot vanish at $n$ points, so the nullspace is $\{\mathbf 0\}$. For a square matrix, uniqueness gives existence: **there is always exactly one interpolating polynomial**. For $t=0,1,2$ and values $1,3,7$: $p(t)=1+t+t^2$. See [[polynomial-interpolation]].

## Rank-one matrices

The simplest nonzero matrices have rank 1. Every row is a multiple of one row $\mathbf v^{\mathsf T}$, and the multipliers form a column $\mathbf u$:

$$
\mathbf A=\mathbf u\mathbf v^{\mathsf T},\qquad
\begin{bmatrix}1&2&3\\2&4&6\end{bmatrix}=\begin{bmatrix}1\\2\end{bmatrix}\begin{bmatrix}1&2&3\end{bmatrix}.
$$

Its column space is the line through $\mathbf u$ and its row space the line through $\mathbf v$. Every matrix of rank $r$ is a sum of $r$ rank-one matrices (for example, columns of $\mathbf L$ times rows of $\mathbf U$, from $\mathbf A=\mathbf L\mathbf U$ by the column-times-row rule of [[matrix-multiplication-and-matrix-algebra]]). Keeping only the largest few such pieces is the idea of low-rank approximation and of the singular value decomposition ([[polar-and-singular-value-decompositions]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Taking the column space basis from $\mathbf U$ or $\mathbf R$.** Use the pivot columns of $\mathbf A$. (The *row space* basis may be taken from $\mathbf R$.)
    - **Putting the subspaces in the wrong space.** $N(\mathbf A)$ and $C(\mathbf A^{\mathsf T})$ are in $\mathbb R^n$; $C(\mathbf A)$ and $N(\mathbf A^{\mathsf T})$ are in $\mathbb R^m$.
    - **Thinking $C(\mathbf A)=C(\mathbf A^{\mathsf T})$.** They have the same *dimension*, generally in different spaces.
    - **Forgetting the left nullspace.** It is exactly the set of solvability conditions on $\mathbf b$.
    - **Expecting a rectangular matrix to have a two-sided inverse.** At most one side, and only at full rank.
    - **Confusing "a" one-sided inverse with "the" inverse.** One-sided inverses are not unique.

## Where it leads

[[orthogonal-subspaces-and-complements]] proves that the row space and the nullspace are orthogonal complements in $\mathbb R^n$, and the column space and the left nullspace in $\mathbb R^m$ (Part II of the fundamental theorem). Graphs and electrical networks give the left nullspace a physical meaning, Kirchhoff's current law ([[graphs-and-networks]]). The one-sided inverses $(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$ and $\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$ reappear in [[least-squares-and-the-normal-equations]], and the singular value decomposition gives orthonormal bases for all four subspaces at once ([[pseudoinverse-and-the-svd-subspaces]]).

## Check yourself

1. Find bases and dimensions of the four subspaces of $\begin{bmatrix}1&2&0&1\\0&1&1&0\\1&2&0&1\end{bmatrix}$.
2. Same for $\begin{bmatrix}1&2\\2&4\\3&6\end{bmatrix}$. Write it as $\mathbf u\mathbf v^{\mathsf T}$.
3. A $3\times4$ matrix has rank 3. What are the dimensions of its four subspaces? Same for a $5\times3$ matrix of rank 3. Which of the two always has a solution of $\mathbf A\mathbf x=\mathbf b$, and which has at most one?
4. Why can no $3\times3$ matrix have its column space equal to its nullspace? Find a $2\times2$ matrix for which they are equal.
5. Write $\begin{bmatrix}1&-1\\1&-1\\1&-1\end{bmatrix}$ as $\mathbf u\mathbf v^{\mathsf T}$ and describe its four subspaces.
6. Find the polynomial of degree at most 2 through $(0,1)$, $(1,3)$, $(2,7)$, and say why it is unique.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf R=\begin{bmatrix}1&0&-2&1\\0&1&1&0\\0&0&0&0\end{bmatrix}$, rank 2, pivot columns 1 and 2. $C(\mathbf A)$: $(1,0,1)$, $(2,1,2)$ (dim 2). Row space: $(1,0,-2,1)$, $(0,1,1,0)$ (dim 2). Nullspace: $(2,-1,1,0)$, $(-1,0,0,1)$ (dim 2). Left nullspace: $(-1,0,1)$ (dim 1), since row 3 = row 1.
2. Rank 1. $C(\mathbf A)$: $(1,2,3)$; row space: $(1,2)$; nullspace: $(-2,1)$; left nullspace: $(-2,1,0)$ and $(-3,0,1)$ (dim $3-1=2$). $\mathbf A=(1,2,3)^{\mathsf T}(1,2)$.
3. $3\times4$, $r=3$: $\dim C=3$, $\dim N=1$, row space 3, left nullspace 0. Full row rank: always solvable (infinitely many solutions). $5\times3$, $r=3$: $3,0,3,2$. Full column rank: at most one solution.
4. $\dim C(\mathbf A)=r$ and $\dim N(\mathbf A)=3-r$ cannot be equal ($r=1.5$). For $2\times2$: $\begin{bmatrix}0&1\\0&0\end{bmatrix}$ has column space and nullspace both the multiples of $(1,0)$.
5. $\mathbf u=(1,1,1)$, $\mathbf v=(1,-1)$. Column space: line through $(1,1,1)$; row space: line through $(1,-1)$; nullspace: line through $(1,1)$; left nullspace: the plane $y_1+y_2+y_3=0$ in $\mathbb R^3$.
6. $p(t)=1+t+t^2$. The $3\times3$ Vandermonde matrix with $t=0,1,2$ has determinant 2, so it is invertible; equivalently, a nonzero quadratic cannot vanish at three points.

</details>

## Summary

- Four subspaces of an $m\times n$ matrix of rank $r$: $C(\mathbf A)\subset\mathbb R^m$ (dim $r$), $N(\mathbf A^{\mathsf T})\subset\mathbb R^m$ (dim $m-r$), $C(\mathbf A^{\mathsf T})\subset\mathbb R^n$ (dim $r$), $N(\mathbf A)\subset\mathbb R^n$ (dim $n-r$).
- Bases: pivot columns of $\mathbf A$; nonzero rows of $\mathbf R$; special solutions; last $m-r$ rows of $\mathbf E$ with $\mathbf E\mathbf A=\mathbf U$.
- Row rank = column rank; rank + nullity = $n$.
- $r=m$: solutions exist for every $\mathbf b$ (right inverse). $r=n$: at most one solution (left inverse). Square: both or neither.
- Rank one: $\mathbf A=\mathbf u\mathbf v^{\mathsf T}$; rank $r$ is a sum of $r$ such pieces.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.4, pp. 115-124 (the four subspaces and their dimensions, bases from elimination, row rank = column rank, the left nullspace from $\mathbf L^{-1}\mathbf P$, the Fundamental Theorem Part I, existence of inverses and the one-sided inverses $(\mathbf A^{\mathsf T}\mathbf A)^{-1}\mathbf A^{\mathsf T}$ and $\mathbf A^{\mathsf T}(\mathbf A\mathbf A^{\mathsf T})^{-1}$, the list of conditions for invertibility, the Vandermonde matrix, rank-one matrices); Problem 2.2.66 is the model for exercise 4.

The examples (the running $3\times4$ matrix, the rank-one $2\times2$ matrix and its figure, the $2\times3$ one-sided inverses, the interpolation values) are chosen for this note; the one-sided-inverse example has the same structure as Strang's Example 2 of Sec. 2.4 with different entries. All bases and dimensions were computed with exact arithmetic in `Claude outputs/part0_strang_batch3.py` (section D), which also draws the figure.
