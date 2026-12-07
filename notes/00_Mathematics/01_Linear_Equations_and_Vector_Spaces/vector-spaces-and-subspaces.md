---
id: vector-spaces-and-subspaces
title: Vector spaces and subspaces - the column space and the nullspace
summary: A vector space is any collection of objects that can be added and multiplied by numbers while obeying the eight familiar rules; Rⁿ, spaces of matrices and spaces of functions are examples. A subspace is a subset closed under addition and scalar multiplication, so it always contains the zero vector; in R³ the subspaces are the origin, lines and planes through the origin, and R³ itself. Every matrix has two subspaces attached to Ax = b: the column space C(A) of all combinations of the columns (the right-hand sides b that can be reached) and the nullspace N(A) of all solutions of Ax = 0. Ax = b is solvable exactly when b is in C(A).
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, vector-space, subspace, span, column-space, nullspace, function-space, closure, strang]
prerequisites: [matrix-multiplication-and-matrix-algebra, geometry-of-linear-equations]
related: [solving-ax-0-and-ax-b, linear-independence-basis-and-dimension, four-fundamental-subspaces, orthonormal-functions-and-operators, dirac-notation, second-order-linear-differential-equations]
key: subspace
order: 80
date: 2026-12-07
---

## Introduction

Chapter 1 so far has been about one question: given $\mathbf A$ and $\mathbf b$, find $\mathbf x$. For square invertible matrices the answer is always "exactly one $\mathbf x$", and elimination finds it. This note starts the second half of the story, which asks *for which* $\mathbf b$ a solution exists and *how many* solutions there are, for any matrix, square or rectangular, invertible or not. The answers are not lists of numbers but **spaces of vectors**.

**The familiar picture.** In three dimensions, the combinations $c\mathbf v+d\mathbf w$ of two vectors fill a plane through the origin ([[vectors-dot-products-and-lengths]]). That plane has a striking property: add two of its vectors, or stretch one, and you never leave the plane. It is a "space" in its own right, sitting inside the bigger space $\mathbb R^3$. A plane that does *not* pass through the origin lacks this property: doubling a vector on it lands off it.

**The general idea.** Anything that can be added and multiplied by numbers, following the usual rules, forms a **vector space**: columns of numbers, but also matrices, polynomials and functions. Quantum mechanics lives in such a space, whose vectors are wave functions. A **subspace** is a part of a vector space that is closed under the two operations. Two subspaces come with every matrix and organize everything about $\mathbf A\mathbf x=\mathbf b$:

- the **column space** $C(\mathbf A)$: all combinations of the columns, i.e. every $\mathbf b$ that $\mathbf A\mathbf x$ can produce;
- the **nullspace** $N(\mathbf A)$: all $\mathbf x$ with $\mathbf A\mathbf x=\mathbf 0$, i.e. the freedom left in a solution.

**How this note gets there.** It defines a vector space and gives examples beyond $\mathbb R^n$, defines subspaces with examples and non-examples, lists the subspaces of $\mathbb R^3$, introduces the span of a set of vectors, and then constructs the column space and the nullspace of a matrix, with a picture. It ends with function spaces, common mistakes, exercises and a summary.

## Vector spaces

A **real vector space** is a set $V$ of objects, called vectors, together with two operations, **addition** $\mathbf x+\mathbf y$ and **multiplication by a real number** $c\mathbf x$, such that both results are again in $V$ and the following eight rules hold for all $\mathbf x,\mathbf y,\mathbf z$ in $V$ and all numbers $c,d$:

| | rule |
|---|---|
| 1 | $\mathbf x+\mathbf y=\mathbf y+\mathbf x$ |
| 2 | $\mathbf x+(\mathbf y+\mathbf z)=(\mathbf x+\mathbf y)+\mathbf z$ |
| 3 | there is a unique **zero vector** with $\mathbf x+\mathbf 0=\mathbf x$ |
| 4 | for each $\mathbf x$ there is a unique $-\mathbf x$ with $\mathbf x+(-\mathbf x)=\mathbf 0$ |
| 5 | $1\mathbf x=\mathbf x$ |
| 6 | $(cd)\mathbf x=c(d\mathbf x)$ |
| 7 | $c(\mathbf x+\mathbf y)=c\mathbf x+c\mathbf y$ |
| 8 | $(c+d)\mathbf x=c\mathbf x+d\mathbf x$ |

These are exactly the rules that column vectors obey ([[vectors-dot-products-and-lengths]]). The point of listing them is that many other objects obey them too, and then every result proved from the rules alone applies to those objects as well. If complex numbers are allowed as multipliers, the space is a **complex vector space**; quantum mechanics uses those.

**Examples.**

1. $\mathbb R^n$, columns of $n$ real numbers. The standard example.
2. **All $m\times n$ matrices.** Two $2\times3$ matrices can be added and scaled entry by entry. This space is really $\mathbb R^6$ with the six numbers arranged in a rectangle.
3. **All polynomials of degree at most 3**, $p(t)=a_0+a_1t+a_2t^2+a_3t^3$. The sum of two such polynomials is another; so is a multiple. The zero vector is the zero polynomial.
4. **All functions $f(x)$ on an interval** $0\le x\le1$. $(f+g)(x)=f(x)+g(x)$ and $(cf)(x)=cf(x)$. This space is "infinite-dimensional": no finite list of functions combines to give all of them.
5. **Wave functions.** The square-integrable complex functions of quantum mechanics form a complex vector space; the superposition principle is precisely the statement that $c_1\psi_1+c_2\psi_2$ is again a possible state ([[orthonormal-functions-and-operators]], [[dirac-notation]]).

## Subspaces

**Definition.** A **subspace** of a vector space $V$ is a nonempty subset $S$ such that

$$
\text{(i) } \mathbf x,\mathbf y\in S\ \Rightarrow\ \mathbf x+\mathbf y\in S,\qquad
\text{(ii) } \mathbf x\in S,\ c\text{ any number}\ \Rightarrow\ c\mathbf x\in S .
\label{subspace}
$$

In words: **linear combinations of vectors in $S$ stay in $S$.** The eight rules then hold automatically, because they hold in the bigger space $V$.

**Every subspace contains the zero vector**: take any $\mathbf x$ in $S$ and use (ii) with $c=0$. This gives a quick test: a set that does not contain $\mathbf 0$ cannot be a subspace.

**Examples and non-examples in $\mathbb R^2$ and $\mathbb R^3$.**

- *A line through the origin*, all multiples $c\mathbf v$ of one vector $\mathbf v\ne\mathbf 0$. Sums of multiples are multiples, so it is a subspace.
- *A line not through the origin*, such as $y=x+1$. It does not contain $(0,0)$: not a subspace.
- *A plane through the origin*, such as $x-y+z=0$. If $\mathbf x$ and $\mathbf y$ both satisfy the equation, so do $\mathbf x+\mathbf y$ and $c\mathbf x$ (the left side is linear). A subspace.
- *The first quadrant* $x\ge0,\ y\ge0$. Closed under addition, but $-1\cdot(1,1)=(-1,-1)$ leaves it. Not a subspace.
- *The two coordinate axes together.* Closed under multiplication, but $(1,0)+(0,1)=(1,1)$ is on neither axis. Not a subspace: a union of two subspaces is generally not a subspace.

**All the subspaces of $\mathbb R^3$** are: the origin alone $\{\mathbf 0\}$ (the smallest subspace), lines through the origin, planes through the origin, and $\mathbb R^3$ itself (the largest). Why no others is a consequence of dimension ([[linear-independence-basis-and-dimension]]).

**Subspaces of matrix spaces.** Inside the space of all $3\times3$ matrices, the symmetric matrices form a subspace (the sum of two symmetric matrices is symmetric, and so is a multiple), and so do the lower triangular matrices and the diagonal matrices. The invertible matrices do **not**: $\mathbf I+(-\mathbf I)=\mathbf 0$ is not invertible.

## The span of a set of vectors

Given vectors $\mathbf v_1,\dots,\mathbf v_k$ in a space $V$, the set of all their linear combinations

$$
\operatorname{span}(\mathbf v_1,\dots,\mathbf v_k)=\{c_1\mathbf v_1+\dots+c_k\mathbf v_k:\ c_1,\dots,c_k\ \text{any numbers}\}
$$

is a subspace: a sum of two combinations is a combination, and so is a multiple. It is the **smallest** subspace containing the $\mathbf v$'s, since any subspace containing them must contain all their combinations. The vectors **span** this subspace. For example $\operatorname{span}\bigl((1,1,0),(2,0,1)\bigr)$ is a plane in $\mathbb R^3$, and $(3,1,1)=1\cdot(1,1,0)+1\cdot(2,0,1)$ lies in it.

## The column space of a matrix

**Definition.** The **column space** $C(\mathbf A)$ of an $m\times n$ matrix $\mathbf A$ is the span of its columns. It is a subspace of $\mathbb R^m$ (the columns have $m$ components).

By the column picture of matrix multiplication ([[matrix-multiplication-and-matrix-algebra]]), $\mathbf A\mathbf x=x_1(\text{col }1)+\dots+x_n(\text{col }n)$. So $C(\mathbf A)$ is exactly the set of all vectors $\mathbf A\mathbf x$, and:

$$
\mathbf A\mathbf x=\mathbf b\ \text{ has a solution }\iff\ \mathbf b\in C(\mathbf A).
\label{solvable}
$$

!!! example "A plane of reachable right-hand sides"

    $$
    \mathbf A=\begin{bmatrix}1&0\\1&1\\0&1\end{bmatrix},\qquad
    \mathbf A\mathbf x=x_1\begin{bmatrix}1\\1\\0\end{bmatrix}+x_2\begin{bmatrix}0\\1\\1\end{bmatrix}=\begin{bmatrix}x_1\\x_1+x_2\\x_2\end{bmatrix}.
    $$

    Three equations, two unknowns. Every $\mathbf A\mathbf x$ has its middle component equal to the sum of the other two, so $C(\mathbf A)$ is the **plane** $b_2=b_1+b_3$ in $\mathbb R^3$.

    - $\mathbf b=(2,3,1)$: $3=2+1$, so it is in the plane; $x_1=2$, $x_2=1$ solves the system.
    - $\mathbf b=(1,1,2)$: $1\ne1+2$, not in the plane; **no solution**.
    - $\mathbf b=\mathbf 0$ is always in $C(\mathbf A)$, with $\mathbf x=\mathbf 0$.

    With more equations than unknowns, most right-hand sides cannot be reached: here only a two-dimensional "thin" set of $\mathbf b$'s, inside the three-dimensional space of all possible $\mathbf b$'s.

![The column space of A is the plane y = x + z through the origin, spanned by the columns (1,1,0) and (0,1,1). The vector (2,3,1) lies in the plane; (1,1,2) does not, so Ax = (1,1,2) has no solution.](column-space-plane.png)

**Checking that $C(\mathbf A)$ is a subspace directly.** If $\mathbf b=\mathbf A\mathbf x$ and $\mathbf b'=\mathbf A\mathbf x'$, then $\mathbf b+\mathbf b'=\mathbf A(\mathbf x+\mathbf x')$ and $c\mathbf b=\mathbf A(c\mathbf x)$ are again of the form $\mathbf A(\text{something})$.

**Extreme cases.** The zero matrix has $C(\mathbf 0)=\{\mathbf 0\}$. An invertible $n\times n$ matrix has $C(\mathbf A)=\mathbb R^n$: every $\mathbf b$ is reached. Chapter 1 so far has lived entirely in that second case.

## The nullspace of a matrix

**Definition.** The **nullspace** $N(\mathbf A)$ of an $m\times n$ matrix is the set of all solutions of $\mathbf A\mathbf x=\mathbf 0$. It is a subspace of $\mathbb R^n$ (the vectors $\mathbf x$ have $n$ components).

**Why it is a subspace.** If $\mathbf A\mathbf x=\mathbf 0$ and $\mathbf A\mathbf x'=\mathbf 0$, then $\mathbf A(\mathbf x+\mathbf x')=\mathbf 0+\mathbf 0=\mathbf 0$ and $\mathbf A(c\mathbf x)=c\mathbf 0=\mathbf 0$. Note that this works **only** for the right-hand side zero: the solutions of $\mathbf A\mathbf x=\mathbf b$ with $\mathbf b\ne\mathbf 0$ never form a subspace, because $\mathbf x=\mathbf 0$ is not among them.

!!! example "A trivial nullspace and a line"

    For the matrix $\mathbf A$ above, $\mathbf A\mathbf x=\mathbf 0$ reads $x_1=0$, $x_1+x_2=0$, $x_2=0$, so $N(\mathbf A)=\{\mathbf 0\}$: the columns are independent and no combination of them except the trivial one gives zero.

    Now add a third column equal to the sum of the first two:
    $$
    \mathbf B=\begin{bmatrix}1&0&1\\1&1&2\\0&1&1\end{bmatrix}.
    $$
    The column space does not change ($C(\mathbf B)=C(\mathbf A)$, the same plane), because the new column was already in it. But now $(\text{col }1)+(\text{col }2)-(\text{col }3)=\mathbf 0$, so $\mathbf B(1,1,-1)=\mathbf 0$, and every multiple $c(1,1,-1)$ is in the nullspace. $N(\mathbf B)$ is the **line** through $(1,1,-1)$ in $\mathbb R^3$.

**What the nullspace means.** Each vector in $N(\mathbf A)$ is a recipe for combining the columns to get zero, i.e. a dependence among the columns. It also measures non-uniqueness: if $\mathbf A\mathbf x_p=\mathbf b$ and $\mathbf x_n\in N(\mathbf A)$, then $\mathbf A(\mathbf x_p+\mathbf x_n)=\mathbf b$ too. All solutions of $\mathbf A\mathbf x=\mathbf b$ are one particular solution plus the nullspace; [[solving-ax-0-and-ax-b]] computes both.

## Subspaces of functions

The same ideas apply to functions, and this is where they meet physics.

- The solutions of the linear homogeneous equation $y''+y=0$ form a subspace of the space of functions: if $y_1$ and $y_2$ solve it, so does $c_1y_1+c_2y_2$. For example $\cos x$, $\sin x$ and $3\cos x-2\sin x$ are all solutions. This is the "nullspace" of the operator $d^2/dx^2+1$, and it is why the general solution of a linear ODE is a combination of a few basic solutions ([[second-order-linear-differential-equations]]).
- The solutions of $y''+y=1$ do **not** form a subspace: $1+\cos x$ is a solution, but $2(1+\cos x)$ gives $y''+y=2$. As for matrices, an equation with a nonzero right side has solutions forming a shifted copy of the nullspace, not a subspace.
- In quantum chemistry, the **occupied orbital space** of a Hartree–Fock calculation is the span of the occupied orbitals, a subspace of the space spanned by the basis functions; the **virtual space** is another. Projecting onto these subspaces, and splitting a space into a fragment part and an environment part, is the language of orbital rotations and embedding.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Calling any line or plane a subspace.** It must pass through the origin.
    - **Forgetting to check closure under multiplication by negative numbers** (the quadrant example).
    - **Taking a union of subspaces.** Two lines through the origin together are not a subspace; their *span* (the plane containing both) is.
    - **Mixing up where the spaces live.** For an $m\times n$ matrix, $C(\mathbf A)\subset\mathbb R^m$ (outputs) but $N(\mathbf A)\subset\mathbb R^n$ (inputs).
    - **Thinking the solutions of $\mathbf A\mathbf x=\mathbf b$ form a subspace.** Only for $\mathbf b=\mathbf 0$.
    - **Thinking elimination keeps the column space.** Row operations change the columns, so $C(\mathbf U)\ne C(\mathbf A)$ in general; they keep the nullspace (and the row space). See [[four-fundamental-subspaces]].

## Where it leads

[[solving-ax-0-and-ax-b]] finds the nullspace and all solutions of $\mathbf A\mathbf x=\mathbf b$ by elimination, and defines the rank. [[linear-independence-basis-and-dimension]] makes "line", "plane" and "size of a subspace" precise. [[four-fundamental-subspaces]] adds the row space and the left nullspace and counts the dimensions of all four. Function spaces with an inner product are the Hilbert spaces of quantum mechanics ([[orthonormal-functions-and-operators]]).

## Check yourself

1. Which of these subsets of $\mathbb R^3$ are subspaces? (a) vectors with $b_1=0$; (b) vectors with $b_1=1$; (c) vectors with $b_2b_3=0$; (d) all combinations of $(1,1,0)$ and $(2,0,1)$; (e) vectors with $b_3-b_2+3b_1=0$.
2. Describe the column space and the nullspace of $\begin{bmatrix}1&-1\\0&0\end{bmatrix}$ and of $\begin{bmatrix}0&0&3\\1&2&3\end{bmatrix}$.
3. Is $(3,1,1)$ in the span of $(1,1,0)$ and $(2,0,1)$? Is $(1,1,1)$?
4. For $\mathbf A=\begin{bmatrix}1&0\\1&1\\0&1\end{bmatrix}$, which condition must $\mathbf b$ satisfy for $\mathbf A\mathbf x=\mathbf b$ to be solvable? Solve it for $\mathbf b=(1,2,1)$.
5. In the space of $3\times3$ matrices, what is the smallest subspace containing all symmetric and all lower triangular matrices? What is the largest subspace contained in both?
6. Do the polynomials $p$ of degree at most 3 with $p(1)=0$ form a subspace? Those with $p(1)=1$?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. (a) yes; (b) no, it misses $\mathbf 0$; (c) no, it is the union of two planes, and $(0,1,0)+(0,0,1)=(0,1,1)$ is not in it; (d) yes, a span; (e) yes, a plane through the origin.
2. First matrix: $C$ is the line of multiples of $(1,0)$ (both columns lie on it); $N$ is the line of multiples of $(1,1)$. Second matrix: the columns $(0,1)$ and $(3,3)$ are independent, so $C=\mathbb R^2$; $N$ is the line of multiples of $(-2,1,0)$, since $-2(\text{col }1)+(\text{col }2)=\mathbf 0$.
3. $c(1,1,0)+d(2,0,1)=(c+2d,\,c,\,d)$. For $(3,1,1)$: $c=1$, $d=1$, and $c+2d=3$ works, so yes. For $(1,1,1)$: $c=d=1$ gives $c+2d=3\ne1$, so no.
4. $b_2=b_1+b_3$. For $(1,2,1)$: $x_1=1$, $x_2=1$.
5. Every $3\times3$ matrix is a symmetric matrix plus a lower triangular one (put the part above the diagonal into the symmetric matrix), so the smallest subspace containing both is the whole space of $3\times3$ matrices. A matrix that is both symmetric and lower triangular is diagonal: the largest common subspace is the diagonal matrices.
6. $p(1)=0$: yes, since $(p+q)(1)=0$ and $(cp)(1)=0$. $p(1)=1$: no, the zero polynomial is not in it.

</details>

## Summary

- A vector space is a set closed under addition and scalar multiplication obeying eight rules: $\mathbb R^n$, matrices, polynomials, functions, wave functions.
- A subspace is closed under linear combinations; it always contains $\mathbf 0$. In $\mathbb R^3$: $\{\mathbf 0\}$, lines and planes through $\mathbf 0$, $\mathbb R^3$.
- The span of some vectors is the smallest subspace containing them.
- $C(\mathbf A)\subset\mathbb R^m$ = span of the columns = all $\mathbf A\mathbf x$; $\mathbf A\mathbf x=\mathbf b$ is solvable iff $\mathbf b\in C(\mathbf A)$.
- $N(\mathbf A)\subset\mathbb R^n$ = all solutions of $\mathbf A\mathbf x=\mathbf 0$ = all dependencies among the columns.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.1, pp. 77-82 (vector spaces and their eight rules, examples, subspaces, the column space and the condition for solvability, the nullspace); Problems 2.1.2-2.1.5 are the models for exercises 1, 2 and 5.

The examples (the plane $b_2=b_1+b_3$, the matrix $\mathbf B$, the function-space and quantum-chemistry illustrations) are written for this note. All numbers and the figure come from `Claude outputs/part0_strang_batch3.py` (section A and "figures").
