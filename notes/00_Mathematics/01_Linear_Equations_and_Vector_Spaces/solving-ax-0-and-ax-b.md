---
id: solving-ax-0-and-ax-b
title: Solving Ax = 0 and Ax = b - echelon form, rank, special solutions and the complete solution
summary: For any m×n matrix, elimination (moving on to the next column whenever a column has no pivot) produces an echelon matrix U and then the reduced row echelon form R, with pivots equal to 1 and zeros above and below them. The number of pivots is the rank r. Columns with pivots give pivot variables; the other n − r are free. Setting one free variable to 1 and the others to 0 gives a special solution of Ax = 0; the n − r special solutions span the nullspace. Ax = b is solvable exactly when the last m − r entries of the transformed right side vanish; then x = x_p + x_n, one particular solution (free variables 0) plus any nullspace vector. The rank decides everything: r = n means at most one solution, r = m means at least one, r = m = n means exactly one.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, echelon-form, reduced-row-echelon-form, rref, rank, pivot-variables, free-variables, special-solutions, nullspace-matrix, particular-solution, complete-solution, solvability, strang]
prerequisites: [vector-spaces-and-subspaces, gaussian-elimination, lu-factorization-and-row-exchanges]
related: [linear-independence-basis-and-dimension, four-fundamental-subspaces, least-squares-and-the-normal-equations, first-order-differential-equations, second-order-linear-differential-equations]
key: complete
order: 90
date: 2026-12-07
---

## Introduction

[[gaussian-elimination|Elimination]] was developed for square systems with one solution. In practice many systems are not like that. A fit of a few parameters to many data points has more equations than unknowns; a molecular geometry described by redundant internal coordinates has more unknowns than independent equations; the linear-response equations of a basis set with near-dependent functions are singular or nearly so. This note extends elimination to **every** matrix and finds **all** solutions.

**The familiar picture.** Two equations, $y+z=2$ and $2y+2z=4$, are really one equation: the second is twice the first. Every point of the line $y+z=2$ is a solution: for example $(1,1)$, $(2,0)$ or $(0,2)$. All of them are obtained from one of them by adding a multiple of $(-1,1)$, which solves the homogeneous version $y+z=0$. If instead the right side were $(2,5)$, the two equations would contradict each other and there would be no solution at all.

**The general result.** Elimination, continued past columns without pivots, brings any matrix to a staircase form. The number of pivots is the **rank** $r$, the true number of independent equations. The unknowns split into $r$ **pivot variables**, determined by the equations, and $n-r$ **free variables**, which can be chosen at will. Then:

- the nullspace is spanned by $n-r$ **special solutions**, one for each free variable;
- $\mathbf A\mathbf x=\mathbf b$ is solvable exactly when $\mathbf b$ satisfies $m-r$ conditions;
- every solution is **one particular solution plus a nullspace vector**: $\mathbf x=\mathbf x_p+\mathbf x_n$.

**How this note gets there.** It works one $3\times4$ example from beginning to end: elimination to echelon form $\mathbf U$, then to reduced form $\mathbf R$, pivot and free variables, special solutions, the solvability condition, a particular solution and the complete solution. It then states the general rules, classifies all systems by their rank, and ends with mistakes, exercises and a summary.

## The running example

$$
\mathbf A=\begin{bmatrix}1&2&1&1\\2&4&3&4\\3&6&4&5\end{bmatrix},
\qquad m=3\ \text{equations},\quad n=4\ \text{unknowns } x_1,x_2,x_3,x_4 .
$$

## Step 1: echelon form U

Eliminate below the first pivot (the 1 in the corner): row 2 minus 2 × row 1, row 3 minus 3 × row 1:

$$
\begin{bmatrix}1&2&1&1\\0&0&1&2\\0&0&1&2\end{bmatrix}.
$$

Now the second column has zeros in and below the pivot position, and no row exchange can help. In Chapter 1 this would have meant "singular, stop". For a general matrix we **move on to the next column**. Column 3 has a nonzero entry, 1, in row 2: that is the second pivot. Row 3 minus row 2 gives

$$
\mathbf U=\begin{bmatrix}\boxed{1}&2&1&1\\0&0&\boxed{1}&2\\0&0&0&0\end{bmatrix}.
$$

$\mathbf U$ is in **echelon form** (from the French for "staircase"):

1. the first nonzero entry of each nonzero row is a **pivot**;
2. each pivot is to the right of the pivot in the row above;
3. below each pivot is a column of zeros, and zero rows come last.

Here the pivots sit in columns 1 and 3. As before $\mathbf A=\mathbf L\mathbf U$, with the multipliers $2,3,1$ in $\mathbf L=\begin{bmatrix}1&0&0\\2&1&0\\3&1&1\end{bmatrix}$ (and $\mathbf P\mathbf A=\mathbf L\mathbf U$ if exchanges are needed): **every** $m\times n$ matrix has such a factorization, with $\mathbf L$ square $m\times m$ and $\mathbf U$ the same shape as $\mathbf A$.

## Step 2: the reduced row echelon form R

Go further: divide each pivot row by its pivot (here both are already 1), then use each pivot to clear the entries **above** it. Row 1 minus row 2:

$$
\mathbf R=\begin{bmatrix}1&2&0&-1\\0&0&1&2\\0&0&0&0\end{bmatrix}.
$$

This is the **reduced row echelon form** of $\mathbf A$, `rref(A)` in MATLAB or `sympy.Matrix.rref()`: pivots equal to 1, with zeros above and below them. The pivot columns of $\mathbf R$ contain an identity matrix. For a square invertible matrix, $\mathbf R=\mathbf I$.

**Why $\mathbf R$ is allowed.** Every row operation is reversible, so $\mathbf A\mathbf x=\mathbf 0$, $\mathbf U\mathbf x=\mathbf 0$ and $\mathbf R\mathbf x=\mathbf 0$ have exactly the same solutions.

## Step 3: pivot variables, free variables, special solutions

$\mathbf R\mathbf x=\mathbf 0$ says

$$
\begin{aligned}
x_1+2x_2\phantom{{}+x_3}-x_4&=0,\\
x_3+2x_4&=0 .
\end{aligned}
$$

The unknowns in the **pivot columns** (1 and 3), $x_1$ and $x_3$, are the **pivot variables**. The others, $x_2$ and $x_4$, are **free variables**: give them any values, and the equations determine the pivot variables,

$$
x_1=-2x_2+x_4,\qquad x_3=-2x_4 .
$$

**Special solutions.** Set one free variable to 1 and the other to 0:

- $x_2=1,\ x_4=0$: $\;x_1=-2$, $x_3=0$, giving $\mathbf s_1=(-2,1,0,0)$;
- $x_2=0,\ x_4=1$: $\;x_1=1$, $x_3=-2$, giving $\mathbf s_2=(1,0,-2,1)$.

Check: $\mathbf A\mathbf s_2=(1+0-2+1,\;2+0-6+4,\;3+0-8+5)=(0,0,0)$. Every solution of $\mathbf A\mathbf x=\mathbf 0$ is a combination

$$
\mathbf x_n=x_2\,\mathbf s_1+x_4\,\mathbf s_2 ,
\label{nullspace}
$$

so the nullspace is the plane in $\mathbb R^4$ spanned by $\mathbf s_1$ and $\mathbf s_2$. Each special solution records a dependence among the columns: $\mathbf s_1$ says column 2 is twice column 1, and $\mathbf s_2$ says column 4 equals $-$column 1 $+\,2\,$column 3.

**A shortcut.** In each special solution the pivot variables are the entries of the corresponding free column of $\mathbf R$ with their **signs reversed**: column 2 of $\mathbf R$ is $(2,0)$, giving $x_1=-2$, $x_3=0$; column 4 is $(-1,2)$, giving $x_1=1$, $x_3=-2$. Collecting the special solutions as columns gives the **nullspace matrix**

$$
\mathbf N=\begin{bmatrix}-2&1\\1&0\\0&-2\\0&1\end{bmatrix},\qquad \mathbf A\mathbf N=\mathbf 0 .
$$

**More unknowns than equations.** If $n>m$, at most $m$ columns can hold pivots, so at least $n-m$ variables are free, and $\mathbf A\mathbf x=\mathbf 0$ has a nonzero solution. A single equation $x+2y+3z=0$ in three unknowns has a two-dimensional plane of solutions.

## Step 4: when does Ax = b have a solution?

Apply the same elimination steps to a general right side $\mathbf b=(b_1,b_2,b_3)$:

$$
\left[\begin{array}{rrrr|c}1&2&1&1&b_1\\2&4&3&4&b_2\\3&6&4&5&b_3\end{array}\right]
\to
\left[\begin{array}{rrrr|c}1&2&1&1&b_1\\0&0&1&2&b_2-2b_1\\0&0&0&0&b_3-b_2-b_1\end{array}\right].
$$

The last equation reads $0=b_3-b_1-b_2$. So:

$$
\mathbf A\mathbf x=\mathbf b\ \text{ is solvable }\iff\ b_3=b_1+b_2 .
$$

This is the column space described by an equation: the columns of $\mathbf A$ all have third entry equal to the sum of the first two, so every combination does too. Row 3 of $\mathbf A$ is row 1 + row 2, and the same combination of the right sides must agree. For $\mathbf b=(2,5,7)$: $7=2+5$, solvable. For $\mathbf b=(1,1,1)$: $1\ne2$, no solution.

## Step 5: the complete solution

Take $\mathbf b=(2,5,7)$. Elimination turns it into $\mathbf c=(2,\;5-4,\;7-6-1)=(2,1,0)$, and the step from $\mathbf U$ to $\mathbf R$ (row 1 minus row 2) into $\mathbf d=(1,1,0)$:

$$
\mathbf R\mathbf x=\mathbf d:\qquad x_1+2x_2-x_4=1,\qquad x_3+2x_4=1 .
$$

**A particular solution.** Set the free variables to zero: $x_2=x_4=0$. Then $x_1=1$ and $x_3=1$, read off directly from $\mathbf d$:

$$
\mathbf x_p=(1,0,1,0),\qquad \mathbf A\mathbf x_p=(1+1,\;2+3,\;3+4)=(2,5,7).
$$

**The complete solution** adds the whole nullspace:

$$
\mathbf x=\mathbf x_p+\mathbf x_n=\begin{bmatrix}1\\0\\1\\0\end{bmatrix}+x_2\begin{bmatrix}-2\\1\\0\\0\end{bmatrix}+x_4\begin{bmatrix}1\\0\\-2\\1\end{bmatrix}.
\label{complete}
$$

**Why this is everything.** If $\mathbf x_p$ is one solution and $\mathbf x$ is any other, then $\mathbf A(\mathbf x-\mathbf x_p)=\mathbf b-\mathbf b=\mathbf 0$, so $\mathbf x-\mathbf x_p$ is in the nullspace. Conversely $\mathbf A(\mathbf x_p+\mathbf x_n)=\mathbf b+\mathbf 0=\mathbf b$. For example $x_2=2$, $x_4=-1$ gives $\mathbf x=(-4,2,3,-1)$, and indeed $\mathbf A\mathbf x=(2,5,7)$.

**Geometry.** The solutions form a plane in $\mathbb R^4$ **parallel** to the nullspace, shifted away from the origin by $\mathbf x_p$. It is not a subspace (it misses $\mathbf 0$). The figure shows the same structure for the small system $y+z=2$, $2y+2z=4$: the solutions fill a line parallel to the nullspace line $y+z=0$. Any point of it can serve as the particular solution, for example $(1,1)$ or $(2,0)$; the set of all solutions is the same.

![For y + z = 2, 2y + 2z = 4 the nullspace is the line y + z = 0 through the origin, and the solutions fill the parallel line y + z = 2. Any particular solution, such as (1,1) or (2,0), plus multiples of (−1,1) gives all of them.](complete-solution-lines.png)

The same structure holds for linear differential equations: the general solution of $y''+y=1$ is the particular solution $y_p=1$ plus the general solution $c_1\cos x+c_2\sin x$ of the homogeneous equation ([[second-order-linear-differential-equations]]).

## The rank and the general rules

**Definition.** The **rank** $r$ of a matrix is the number of pivots found by elimination, i.e. the number of nonzero rows of $\mathbf U$ or $\mathbf R$. In the example, $r=2$: the three equations contain only two independent pieces of information. (A definition that does not depend on elimination, "the number of independent rows" or "the number of independent columns", comes in [[linear-independence-basis-and-dimension]] and [[four-fundamental-subspaces]].)

For an $m\times n$ matrix of rank $r$:

1. There are $r$ pivot variables and $n-r$ free variables; $N(\mathbf A)$ is spanned by the $n-r$ special solutions.
2. The last $m-r$ rows of $\mathbf U$ and $\mathbf R$ are zero, so $\mathbf A\mathbf x=\mathbf b$ needs $m-r$ conditions on $\mathbf b$ (the last $m-r$ entries of $\mathbf c$ or $\mathbf d$ must be zero).
3. When those conditions hold, $\mathbf x_p$ has free variables $0$ and pivot variables equal to the first $r$ entries of $\mathbf d$, and the complete solution is $\mathbf x_p+\mathbf x_n$.

## Four kinds of systems

Since there are at most one pivot per row and one per column, $r\le m$ and $r\le n$. The relation of $r$ to $m$ and $n$ decides the number of solutions:

| rank | shape of $\mathbf R$ | solutions of $\mathbf A\mathbf x=\mathbf b$ | example |
|---|---|---|---|
| $r=m=n$ | $\mathbf I$ | exactly 1 | any invertible matrix |
| $r=n<m$ | $\begin{bmatrix}\mathbf I\\\mathbf 0\end{bmatrix}$ | 0 or 1 | tall, independent columns |
| $r=m<n$ | $\begin{bmatrix}\mathbf I&\mathbf F\end{bmatrix}$ (columns may be interleaved) | infinitely many, for every $\mathbf b$ | wide, independent rows |
| $r<m,\ r<n$ | $\begin{bmatrix}\mathbf I&\mathbf F\\\mathbf 0&\mathbf 0\end{bmatrix}$ | 0 or infinitely many | the running example |

!!! example "The two middle cases"

    *Full column rank, $r=n<m$.* $\mathbf A=\begin{bmatrix}1&1\\1&2\\1&3\end{bmatrix}$ (fitting a straight line $C+Dt$ through three points $t=1,2,3$). Elimination gives $\mathbf U=\begin{bmatrix}1&1\\0&1\\0&0\end{bmatrix}$; no free variables, so at most one solution, and the condition $b_1-2b_2+b_3=0$. For $\mathbf b=(1,2,3)$ the points lie on a line and $\mathbf x=(0,1)$; for $\mathbf b=(1,1,2)$ there is no exact solution, which is the starting point of [[least-squares-and-the-normal-equations|least squares]].

    *Full row rank, $r=m<n$.* $\mathbf A=\begin{bmatrix}1&1&1\\1&2&3\end{bmatrix}$ has $\mathbf R=\begin{bmatrix}1&0&-1\\0&1&2\end{bmatrix}$; no condition on $\mathbf b$, one free variable. For $\mathbf b=(3,6)$: $\mathbf x=(0,3,0)+x_3(1,-2,1)$, a line of solutions.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Stopping elimination at a column without a pivot.** Move on to the next column; the staircase can skip columns.
    - **Choosing the free variables wrongly.** Free variables belong to the columns *without* pivots, determined after elimination, not to the "last" unknowns.
    - **Forgetting the sign flip** when reading special solutions from $\mathbf R$.
    - **Reading pivot columns from $\mathbf R$ but taking the column space from $\mathbf R$.** $C(\mathbf R)\ne C(\mathbf A)$; use the pivot columns *of $\mathbf A$* (see [[four-fundamental-subspaces]]).
    - **Writing the complete solution as a subspace.** $\mathbf x_p+N(\mathbf A)$ is a shifted copy; it contains $\mathbf 0$ only if $\mathbf b=\mathbf 0$.
    - **Thinking more unknowns than equations guarantees a solution.** It guarantees a nonzero solution of $\mathbf A\mathbf x=\mathbf 0$; $\mathbf A\mathbf x=\mathbf b$ can still be inconsistent (as in the running example with $\mathbf b=(1,1,1)$).

## Where it leads

The pivot columns, the nonzero rows of $\mathbf R$, the special solutions and the zero rows of $\mathbf U$ are bases for the four fundamental subspaces, whose dimensions are $r$, $r$, $n-r$ and $m-r$ ([[four-fundamental-subspaces]]). Independence and dimension are defined in [[linear-independence-basis-and-dimension]]. Systems with $r=n<m$ and no exact solution are solved in the least-squares sense in [[least-squares-and-the-normal-equations]].

## Check yourself

1. Find $\mathbf R$ and the special solutions of $\mathbf A=\begin{bmatrix}1&2&2&4\\3&8&6&16\end{bmatrix}$.
2. For $\mathbf A=\begin{bmatrix}1&3&1&2\\2&6&4&8\\0&0&2&4\end{bmatrix}$, find the rank, the condition on $\mathbf b$ for solvability, and the complete solution when $\mathbf b=(1,3,1)$.
3. Describe all solutions of the single equation $x+2y+3z=6$ as $\mathbf x_p+\mathbf x_n$.
4. What is $\mathbf R$ for an invertible $3\times3$ matrix? For a $4\times3$ matrix with independent columns?
5. A $5\times7$ matrix has rank 5. How many free variables are there? Is $\mathbf A\mathbf x=\mathbf b$ always solvable?
6. In the running example, is $\mathbf x=(0,1,0,1)$ a solution of $\mathbf A\mathbf x=(2,5,7)$? Use Eq. [[#complete]].

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Row 2 minus 3 × row 1 gives $(0,2,0,4)$; divide by 2 and clear above: $\mathbf R=\begin{bmatrix}1&0&2&0\\0&1&0&2\end{bmatrix}$. Free $x_3,x_4$; special solutions $(-2,0,1,0)$ and $(0,-2,0,1)$.
2. Elimination on $[\mathbf A\mid\mathbf b]$ gives rows $(1,3,1,2\mid b_1)$, $(0,0,2,4\mid b_2-2b_1)$, $(0,0,0,0\mid b_3-b_2+2b_1)$. Rank 2; solvable iff $2b_1-b_2+b_3=0$. For $(1,3,1)$: $2-3+1=0$. $\mathbf R=\begin{bmatrix}1&3&0&0\\0&0&1&2\\0&0&0&0\end{bmatrix}$, $\mathbf d=(\tfrac12,\tfrac12,0)$, so $\mathbf x=(\tfrac12,0,\tfrac12,0)+x_2(-3,1,0,0)+x_4(0,0,-2,1)$.
3. $\mathbf x_p=(6,0,0)$; special solutions $(-2,1,0)$ and $(-3,0,1)$; $\mathbf x=(6,0,0)+y(-2,1,0)+z(-3,0,1)$, a plane.
4. $\mathbf I_3$. For $4\times3$ with three pivots: $\begin{bmatrix}\mathbf I_3\\\mathbf 0\end{bmatrix}$ (three rows of the identity on top of a zero row).
5. $7-5=2$ free variables. Yes: $r=m$ means no zero rows in $\mathbf U$, so there is no condition on $\mathbf b$, and there are infinitely many solutions.
6. $\mathbf x-\mathbf x_p=(-1,1,-1,1)$ would have to be $x_2\mathbf s_1+x_4\mathbf s_2=(-2x_2+x_4,\,x_2,\,-2x_4,\,x_4)$: $x_2=1$, $x_4=1$ gives $(-1,1,-2,1)\ne(-1,1,-1,1)$. So no. (Directly: $\mathbf A(0,1,0,1)=(3,8,11)$.)

</details>

## Summary

- Any matrix reduces to echelon form $\mathbf U$ and reduced form $\mathbf R$ (pivots 1, zeros above and below); $\mathbf P\mathbf A=\mathbf L\mathbf U$ for every $m\times n$ matrix.
- Rank $r$ = number of pivots; pivot variables $r$, free variables $n-r$.
- Special solutions (one free variable 1, others 0) span $N(\mathbf A)$; read them from the free columns of $\mathbf R$ with signs reversed.
- $\mathbf A\mathbf x=\mathbf b$ is solvable iff the $m-r$ zero rows give $0=0$; then $\mathbf x=\mathbf x_p+\mathbf x_n$.
- $r=n$: at most one solution. $r=m$: at least one. $r=m=n$: exactly one.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.2, pp. 86-95 (the complete solution $\mathbf x_p+\mathbf x_n$, echelon form $\mathbf U$ and reduced form $\mathbf R$, $\mathbf P\mathbf A=\mathbf L\mathbf U$ for rectangular matrices, pivot and free variables, special solutions and the nullspace matrix, more unknowns than equations, solvability conditions, the rank); Problems 2.2.1-2.2.20 are the models for the exercises.

The running $3\times4$ example and the two rank examples are chosen for this note (Strang's running example has different entries but the same pivot pattern); the four-case table follows the classification at the end of Sec. 2.2 and the beginning of Sec. 2.4. All results were checked with exact arithmetic in `Claude outputs/part0_strang_batch3.py` (section B), which also draws the figure.
