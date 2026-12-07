---
id: geometry-of-linear-equations
title: The geometry of linear equations - row picture and column picture
summary: A system of n linear equations in n unknowns can be read two ways. In the row picture each equation is a line, plane or hyperplane, and the solution is the point where they all meet. In the column picture the system asks which linear combination of the columns of the coefficient matrix produces the right-hand side b. The system has exactly one solution in the nonsingular case; in the singular case the rows fail to meet in one point and the columns lie in a lower-dimensional space, so there is either no solution or infinitely many.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, linear-equations, row-picture, column-picture, linear-combination, singular-system, hyperplane, strang]
prerequisites: [vectors-dot-products-and-lengths]
related: [gaussian-elimination, matrix-multiplication-and-matrix-algebra, solving-ax-0-and-ax-b, four-fundamental-subspaces, matrices-and-determinants]
key: columnform
order: 20
date: 2026-12-07
---

## Introduction

Solving linear equations is the central problem of linear algebra, and it is everywhere in quantum chemistry: the coefficients of a Hartree–Fock orbital, the response of the orbitals to an electric field, the step of a geometry optimizer and the amplitudes of a coupled-cluster calculation are all found by solving linear equations, sometimes millions of them at once. Before learning *how* to solve them (Gaussian elimination, the next note), it pays to see *what* is being solved.

**The familiar picture.** In school, two equations in two unknowns such as $x-2y=1$ and $3x+2y=11$ are solved by drawing two straight lines and reading off where they cross. That is the **row picture**: each equation (each row of the system) is a line, and the solution is the intersection point.

**The second picture.** The same two equations can be read as a single statement about vectors: "some number $x$ times the vector $(1,3)$, plus some number $y$ times the vector $(-2,2)$, equals the vector $(1,11)$". The vectors $(1,3)$ and $(-2,2)$ are the **columns** of coefficients, and the question becomes which **linear combination** of the columns produces the right-hand side. That is the **column picture**. It looks less familiar, but it is the more powerful view, because it extends without change to 10 or 10 000 unknowns and it leads directly to the ideas of column space, rank and independence.

**When things go wrong.** Most systems have exactly one solution. The interesting cases are the **singular** ones, with no solution or infinitely many. Both pictures show why: in the row picture the lines or planes fail to meet in a single point, and in the column picture the columns all lie in a smaller space (a line, a plane) than the full space, so most right-hand sides cannot be reached.

**How this note gets there.** It sets up the notation, works a $2\times2$ system in both pictures, then a $3\times3$ system, describes what happens in $n$ dimensions, and analyses the singular cases with a $2\times2$ and a $3\times3$ example. It ends with common mistakes, exercises and a summary.

## Setting up: the system and its matrix

A **linear equation** in the unknowns $x_1,\dots,x_n$ has the form $a_1x_1+a_2x_2+\dots+a_nx_n=b$: each unknown appears only to the first power and multiplied by a fixed number, never squared or multiplied by another unknown. A **system** of $m$ such equations is

$$
\begin{aligned}
a_{11}x_1+a_{12}x_2+\dots+a_{1n}x_n&=b_1\\
a_{21}x_1+a_{22}x_2+\dots+a_{2n}x_n&=b_2\\
&\ \,\vdots\\
a_{m1}x_1+a_{m2}x_2+\dots+a_{mn}x_n&=b_m .
\end{aligned}
$$

The number $a_{ij}$ is the coefficient in **equation (row) $i$** of **unknown $j$**: first index row, second index column. Arranged as a table, the coefficients form the **coefficient matrix** $\mathbf A$, an $m\times n$ array ($m$ rows, $n$ columns); the unknowns form a vector $\mathbf x$ with $n$ components and the right-hand sides a vector $\mathbf b$ with $m$ components. The whole system is written compactly as

$$
\mathbf A\mathbf x=\mathbf b .
$$

How "$\mathbf A$ times $\mathbf x$" is computed is exactly what the two pictures describe; [[matrix-multiplication-and-matrix-algebra]] makes it formal. In this note $m=n$: as many equations as unknowns, a **square** system.

## Two equations, two unknowns

Take

$$
\begin{aligned}
x-2y&=1,\\
3x+2y&=11,
\end{aligned}
\qquad
\mathbf A=\begin{bmatrix}1&-2\\3&2\end{bmatrix},\quad
\mathbf x=\begin{bmatrix}x\\y\end{bmatrix},\quad
\mathbf b=\begin{bmatrix}1\\11\end{bmatrix}.
$$

**Solving it once by hand.** Adding the two equations eliminates $y$: $4x=12$, so $x=3$. The first equation then gives $3-2y=1$, so $y=1$. Check in the second: $3\cdot3+2\cdot1=11$. The solution is $(x,y)=(3,1)$.

**Row picture.** The equation $x-2y=1$ is satisfied by the points of a straight line: for instance $(1,0)$, $(3,1)$ and $(5,2)$. The equation $3x+2y=11$ is another line, through $(1,4)$, $(3,1)$ and $(5,-2)$. A point satisfies both equations only if it lies on both lines, so the solution is their crossing point $(3,1)$ (left panel of the figure).

**Column picture.** Read the equations column by column instead. The coefficients of $x$ form the first column $(1,3)$ and those of $y$ the second column $(-2,2)$. The system says

$$
x\begin{bmatrix}1\\3\end{bmatrix}+y\begin{bmatrix}-2\\2\end{bmatrix}=\begin{bmatrix}1\\11\end{bmatrix}.
\label{columnform}
$$

The top components give the first equation and the bottom components the second, so this is the same system. Now the unknowns are the *coefficients of a linear combination*: we look for the multiples of the two column vectors that add up to $\mathbf b$. With $x=3$ and $y=1$: $3(1,3)+1(-2,2)=(3-2,\;9+2)=(1,11)$. The right panel draws the column vectors, three times the first, then the second added at its tip, arriving at $\mathbf b$.

![Left: the row picture, two lines crossing at (3,1). Right: the column picture, 3 times column 1 plus 1 times column 2 equals b = (1,11).](row-and-column-pictures.png)

Both pictures give the same answer, as they must: they are two readings of the same numbers. The row picture is about the **rows** of $\mathbf A$ (one equation at a time); the column picture is about the **columns** of $\mathbf A$ (one unknown at a time).

## Three equations, three unknowns

Take

$$
\begin{aligned}
x+y+z&=6,\\
x+2y+3z&=14,\\
2x+3y+5z&=23,
\end{aligned}
\qquad
\mathbf A=\begin{bmatrix}1&1&1\\1&2&3\\2&3&5\end{bmatrix},\quad
\mathbf b=\begin{bmatrix}6\\14\\23\end{bmatrix}.
$$

**Row picture.** Each equation now describes a **plane** in three-dimensional space. The plane $x+y+z=6$ passes through $(6,0,0)$, $(0,6,0)$ and $(0,0,6)$. Two planes that are not parallel meet in a **line**. The third plane cuts that line in a **point**, which lies on all three planes and is therefore the solution. Here it is $(x,y,z)=(1,2,3)$: check $1+2+3=6$, $1+4+9=14$, $2+6+15=23$.

Changing a right-hand side moves the plane parallel to itself: $x+y+z=0$ passes through the origin, $x+y+z=6$ is the same plane shifted outwards.

**Column picture.** Read by columns, the system is

$$
x\begin{bmatrix}1\\1\\2\end{bmatrix}+y\begin{bmatrix}1\\2\\3\end{bmatrix}+z\begin{bmatrix}1\\3\\5\end{bmatrix}=\begin{bmatrix}6\\14\\23\end{bmatrix}.
$$

We need the combination of three vectors in $\mathbb R^3$ that produces $\mathbf b$. With $(x,y,z)=(1,2,3)$:

$$
1\begin{bmatrix}1\\1\\2\end{bmatrix}+2\begin{bmatrix}1\\2\\3\end{bmatrix}+3\begin{bmatrix}1\\3\\5\end{bmatrix}
=\begin{bmatrix}1+2+3\\1+4+9\\2+6+15\end{bmatrix}=\begin{bmatrix}6\\14\\23\end{bmatrix}.
$$

The arithmetic is identical to the row check; only the grouping differs. That is a general fact: **row picture and column picture always do the same multiplications, added in a different order.**

## $n$ equations in $n$ unknowns

Neither picture needs to be drawn to be used.

- **Row picture in $n$ dimensions.** One linear equation in $n$ unknowns describes a "flat" set of dimension $n-1$, called a **hyperplane** (a line when $n=2$, a plane when $n=3$). Each further equation, if it is genuinely new, cuts the dimension of the common set by one: $n-1$, then $n-2$, …, and after all $n$ equations a set of dimension zero, a single point. That point is the solution.
- **Column picture in $n$ dimensions.** The $n$ columns of $\mathbf A$ are vectors in $\mathbb R^n$, and $\mathbf A\mathbf x=\mathbf b$ asks for the combination $x_1(\text{column }1)+\dots+x_n(\text{column }n)=\mathbf b$. If the combinations of the columns fill all of $\mathbb R^n$, every $\mathbf b$ can be reached.

In the good case both statements hold, and the system has exactly one solution for every right-hand side. Such a matrix is called **nonsingular** (or **invertible**).

## The singular case

The way to understand the good case is to see how it can fail.

**Two unknowns.** Consider

$$
\begin{aligned}x+2y&=3\\ 2x+4y&=b_2\end{aligned}
\qquad\text{with}\qquad
\mathbf A=\begin{bmatrix}1&2\\2&4\end{bmatrix}.
$$

*Row picture.* The left side of the second equation is exactly twice the left side of the first. If $b_2=7$, the second line $2x+4y=7$ is parallel to the first (the same slope, shifted): parallel lines never meet, and there is **no solution**. If $b_2=6$, the second equation is twice the first and describes the *same* line: every point of that line is a solution, **infinitely many**.

*Column picture.* The columns $(1,2)$ and $(2,4)$ point in the same direction: the second is twice the first. All their combinations $x(1,2)+y(2,4)=(x+2y)(1,2)$ lie on one line through the origin. The right side $\mathbf b=(3,6)$ is on that line and can be reached in infinitely many ways (for example $x=3,y=0$ or $x=1,y=1$); $\mathbf b=(3,7)$ is off the line and cannot be reached at all.

![Left: the row picture of the singular system, with a parallel line (no solution) and a coincident line (infinitely many). Right: the column picture, where both columns lie on one line; b = (3,6) is on it, b = (3,7) is not.](singular-two-by-two.png)

**Three unknowns.** Consider

$$
\begin{aligned}
x+y+z&=1,\\
x+2y-z&=2,\\
2x+3y\phantom{{}+0z}&=b_3,
\end{aligned}
\qquad
\mathbf A=\begin{bmatrix}1&1&1\\1&2&-1\\2&3&0\end{bmatrix}.
$$

*Row picture.* The left side of the third equation is the sum of the first two: $(x+y+z)+(x+2y-z)=2x+3y$. If $b_3\ne1+2=3$, adding equations 1 and 2 and subtracting equation 3 gives the impossible $0=3-b_3\ne0$: **no solution**. Geometrically the three planes are not parallel, but each pair meets in a line and the three lines are parallel, like the three faces of a triangular prism. If $b_3=3$, the third equation adds nothing new, and the first two planes meet in a whole **line** of solutions.

For $b_3=3$ that line can be written down. Setting $z=0$ in the first two equations gives $x+y=1$ and $x+2y=2$, so $y=1$ and $x=0$: the point $(0,1,0)$ is one solution. The combination $3(\text{col }1)-2(\text{col }2)-1(\text{col }3)=(3-2-1,\;3-4+1,\;6-6-0)=(0,0,0)$, so adding any multiple of $(3,-2,-1)$ to a solution gives another solution:

$$
\mathbf x=\begin{bmatrix}0\\1\\0\end{bmatrix}+t\begin{bmatrix}3\\-2\\-1\end{bmatrix}\qquad(t\ \text{any number}).
$$

For $t=1$, $\mathbf x=(3,-1,-1)$: check $3-1-1=1$, $3-2+1=2$, $6-3+0=3$.

*Column picture.* The relation $3(\text{col }1)=2(\text{col }2)+(\text{col }3)$ says the first column lies in the plane spanned by the other two. All three columns lie in one **plane** through the origin, and their combinations fill only that plane, not all of $\mathbb R^3$. A right side in the plane, such as $(1,2,3)$, is reached in infinitely many ways; a right side off the plane, such as $(1,2,4)$, is not reached at all.

**The two pictures fail together.** In the example, the *rows* were dependent (row 3 = row 1 + row 2) and so were the *columns* ($3\,\text{col}_1-2\,\text{col}_2-\text{col}_3=\mathbf0$). That is not a coincidence. For a square matrix, the rows fail to give a single intersection point exactly when the columns fail to fill the whole space. Proving this, and counting how many independent rows and columns there are, is the subject of [[solving-ax-0-and-ax-b]] and [[four-fundamental-subspaces]]. The determinant gives a one-number test for the same property: $\det\mathbf A=0$ exactly in the singular case ([[matrices-and-determinants]]).

**Summary of the possibilities for a square system:**

| case | row picture | column picture | solutions |
|---|---|---|---|
| nonsingular | $n$ hyperplanes meet in one point | columns fill $\mathbb R^n$ | exactly one, for every $\mathbf b$ |
| singular, $\mathbf b$ reachable | hyperplanes share a line, plane, … | $\mathbf b$ lies in the smaller space of the columns | infinitely many |
| singular, $\mathbf b$ not reachable | hyperplanes have no common point | $\mathbf b$ lies outside that space | none |

A linear system never has exactly two (or any finite number above one) solutions: if $\mathbf x$ and $\mathbf y$ both solve it, so does every point $\mathbf x+t(\mathbf y-\mathbf x)$ on the line through them.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Mixing up the index order.** $a_{ij}$ is row $i$, column $j$. In the column picture, unknown $x_j$ multiplies **column** $j$.
    - **Thinking singular means "no solution".** A singular system has no solution for most right-hand sides but infinitely many for the right-hand sides that are reachable.
    - **Expecting parallel planes whenever there is no solution.** In three dimensions three planes can have no common point although no two of them are parallel (the prism configuration above).
    - **Treating a nonlinear equation as linear.** $xy=1$ or $x^2+y=2$ are not linear; neither picture applies.

## Where it leads

[[gaussian-elimination]] solves $\mathbf A\mathbf x=\mathbf b$ systematically and detects the singular case on the way. Matrix–vector multiplication by rows and by columns, the two pictures in algebraic form, is made precise in [[matrix-multiplication-and-matrix-algebra]]. The set of all combinations of the columns becomes the **column space**, and the set of solutions of $\mathbf A\mathbf x=\mathbf 0$ the **nullspace** ([[vector-spaces-and-subspaces]]). In the [[matrix-eigenvalue-problem]] a singular matrix is exactly what is wanted: the eigenvalue equation $(\mathbf A-\lambda\mathbf 1)\mathbf c=\mathbf 0$ has nonzero solutions only when $\mathbf A-\lambda\mathbf 1$ is singular.

## Check yourself

1. Solve $x+y=4$, $2x-2y=4$, and describe the row and column pictures.
2. Find $x$ and $y$ with $x(1,1)+y(1,-1)=(5,1)$. Which system of two equations is this?
3. For $u+v+w=6$, $u+2v+2w=11$, $2u+3v+3w=b_3$: for which $b_3$ are there infinitely many solutions? What happens otherwise? (Hint: compare row 3 with rows 1 and 2.)
4. In the singular $3\times3$ example of this note, show that $(6,-3,-2)$ is a solution when $b_3=3$ and find the value of $t$ it corresponds to.
5. Can a system of two linear equations in two unknowns have exactly two solutions? Explain with the row picture.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Adding twice the first equation to the second gives $4x=12$, so $x=3$ and $y=1$. Row picture: the lines $x+y=4$ and $2x-2y=4$ (i.e. $y=x-2$) cross at $(3,1)$. Column picture: $3(1,2)+1(1,-2)=(4,4)$.
2. $x+y=5$ and $x-y=1$, so $x=3$, $y=2$. Check: $3(1,1)+2(1,-1)=(5,1)$.
3. Row 3 of the left sides equals row 1 + row 2: $(1,1,1)+(1,2,2)=(2,3,3)$. So the system is consistent only if $b_3=6+11=17$, and then there are infinitely many solutions (a line). For any other $b_3$ there is no solution.
4. $(6,-3,-2)=(0,1,0)+2(3,-2,-1)$, so $t=2$. Check: $6-3-2=1$, $6-6+2=2$, $12-9=3$.
5. No. If two different points lie on both lines, the two lines share two points and are therefore the same line, which then gives infinitely many solutions.

</details>

## Summary

- $\mathbf A\mathbf x=\mathbf b$ collects $m$ linear equations; $a_{ij}$ is the coefficient of unknown $j$ in equation $i$.
- Row picture: each equation is a hyperplane; the solution is their common point.
- Column picture: $\mathbf b$ must be the combination $x_1(\text{col }1)+\dots+x_n(\text{col }n)$; the unknowns are the coefficients of that combination.
- Nonsingular: exactly one solution for every $\mathbf b$. Singular: the columns fill only a smaller space; there are infinitely many solutions if $\mathbf b$ is in it and none otherwise.
- Rows are dependent exactly when columns are (for square matrices).

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.1, pp. 1-4 (two equations, the singular cases of parallel and coincident lines); Sec. 1.2, pp. 4-10 (row picture, column picture, $n$ dimensions, the singular case with three planes and with three columns in a plane).

The examples are chosen for this note (Strang uses different numbers). The "triangular prism" description of three planes without a common point and the statement that rows and columns fail together follow Sec. 1.2; the proof is deferred to Ch. 2 there as here. All numbers and the two figures come from `Claude outputs/part0_strang_batch1.py` (section B and "figures").
