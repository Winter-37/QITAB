---
id: lu-factorization-and-row-exchanges
title: LU factorization, LDU, and row exchanges (PA = LU)
summary: Gaussian elimination without row exchanges factors a square matrix as A = LU. U is the upper triangular matrix at the end of elimination, with the pivots on its diagonal; L is lower triangular with 1s on the diagonal and the multipliers l_ij below it. Each row of A is its row of U plus the multiples l_ij of earlier rows of U. With L and U stored, Ax = b is two triangular solves (Lc = b forward, Ux = c backward) at n² operations per right side. Dividing out the pivots gives the unique A = LDU. When a zero (or tiny) pivot needs a row exchange, the exchanges can be collected into a permutation matrix P with PA = LU; choosing the largest available pivot (partial pivoting) keeps rounding errors under control.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, lu-factorization, ldu, triangular-matrix, permutation-matrix, row-exchange, partial-pivoting, forward-substitution, back-substitution, roundoff, lapack, strang]
prerequisites: [matrix-multiplication-and-matrix-algebra, gaussian-elimination]
related: [inverses-and-transposes, band-matrices-and-the-second-difference-matrix, cholesky-and-generalized-eigenproblem, floating-point-and-numerical-error, matrices-and-determinants, matrix-norms-and-condition-number]
key: lu
order: 50
date: 2026-12-07
---

## Introduction

[[gaussian-elimination|Gaussian elimination]] turns $\mathbf A\mathbf x=\mathbf b$ into an upper triangular system. Done once for one right-hand side, it is just a way of solving equations. But elimination does something more lasting: it *decomposes the matrix*. This note shows that the whole of elimination is recorded in two triangular matrices, $\mathbf A=\mathbf L\mathbf U$, and that this factorization is the form in which every library actually stores and reuses a solved linear system.

**Why it matters in practice.** In quantum chemistry the same matrix often meets many right-hand sides: the coupled-perturbed equations have one right side for each field component or each nuclear coordinate, and an inverse-iteration eigensolver solves with the same shifted matrix again and again. Elimination costs about $n^3/3$ operations; with the factors kept, each further right side costs only $n^2$. For $n=1000$ that is the difference between a third of a billion operations and a million.

**The familiar picture.** Elimination subtracts multiples of rows. Undoing it *adds* those multiples back. The matrix that does the undoing turns out to be remarkably simple: it is lower triangular, and its entries below the diagonal are exactly the multipliers $\ell_{ij}$ that elimination used, each sitting in the position where it created a zero. That matrix is $\mathbf L$.

**Row exchanges.** Sometimes a pivot is zero and two rows must be exchanged. All the exchanges can be imagined as done *before* elimination starts, by a **permutation matrix** $\mathbf P$, so that $\mathbf P\mathbf A=\mathbf L\mathbf U$ always exists for an invertible matrix. On a computer, rows are exchanged even when the pivot is merely small, because a tiny pivot can destroy the accuracy of the answer.

**How this note gets there.** It inverts the elimination matrices, assembles $\mathbf L$ on a $3\times3$ example and proves $\mathbf A=\mathbf L\mathbf U$ in general by a row-by-row argument. It then shows how $\mathbf L$ and $\mathbf U$ solve $\mathbf A\mathbf x=\mathbf b$, splits off the pivots as $\mathbf A=\mathbf L\mathbf D\mathbf U$, introduces permutation matrices and $\mathbf P\mathbf A=\mathbf L\mathbf U$, and ends with partial pivoting, mistakes, exercises and a summary.

## Undoing one elimination step

In [[matrix-multiplication-and-matrix-algebra]] elimination on

$$
\mathbf A=\begin{bmatrix}2&1&1\\6&2&1\\-2&2&1\end{bmatrix}
$$

used three elimination matrices, with multipliers $\ell_{21}=3$, $\ell_{31}=-1$, $\ell_{32}=-3$:

$$
\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}\mathbf A=\mathbf U=\begin{bmatrix}2&1&1\\0&-1&-2\\0&0&-4\end{bmatrix}.
$$

$\mathbf E_{21}$ subtracts 3 times row 1 from row 2. The step that undoes it **adds** 3 times row 1 to row 2. Its matrix has $+3$ where $\mathbf E_{21}$ has $-3$:

$$
\mathbf E_{21}^{-1}=\begin{bmatrix}1&0&0\\3&1&0\\0&0&1\end{bmatrix},\qquad
\mathbf E_{21}^{-1}\mathbf E_{21}=\begin{bmatrix}1&0&0\\3&1&0\\0&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\-3&1&0\\0&0&1\end{bmatrix}=\mathbf I .
$$

The general rule: **the inverse of an elimination matrix is the same matrix with the sign of its off-diagonal entry reversed.** (Inverse matrices in general are the subject of [[inverses-and-transposes]]; here only this simple case is needed.)

## Undoing all of elimination: the matrix L

To go from $\mathbf U$ back to $\mathbf A$, undo the steps in the **reverse order**: the last step done is the first undone, just as the last sock put on is the first taken off. Multiplying $\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}\mathbf A=\mathbf U$ on the left by $\mathbf E_{32}^{-1}$, then by $\mathbf E_{31}^{-1}$, then by $\mathbf E_{21}^{-1}$ gives

$$
\mathbf A=\mathbf E_{21}^{-1}\mathbf E_{31}^{-1}\mathbf E_{32}^{-1}\mathbf U .
$$

Now multiply the three inverses:

$$
\mathbf E_{21}^{-1}\mathbf E_{31}^{-1}\mathbf E_{32}^{-1}
=\begin{bmatrix}1&0&0\\3&1&0\\0&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\\-1&0&1\end{bmatrix}\begin{bmatrix}1&0&0\\0&1&0\\0&-3&1\end{bmatrix}
=\begin{bmatrix}1&0&0\\3&1&0\\-1&-3&1\end{bmatrix}=\mathbf L .
$$

Every multiplier lands in its own position, untouched: $\ell_{21}=3$ in row 2, column 1; $\ell_{31}=-1$ in row 3, column 1; $\ell_{32}=-3$ in row 3, column 2. Compare the product in the *forward* order, $\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}$, which had the mixed entry $-8$: in that order row 2 has already been changed when it is used, and the numbers interfere. In the reverse order they do not. Check the factorization by multiplying:

$$
\mathbf L\mathbf U=\begin{bmatrix}1&0&0\\3&1&0\\-1&-3&1\end{bmatrix}\begin{bmatrix}2&1&1\\0&-1&-2\\0&0&-4\end{bmatrix}
=\begin{bmatrix}2&1&1\\6&3-1&3-2\\-2&-1+3&-1+6-4\end{bmatrix}=\begin{bmatrix}2&1&1\\6&2&1\\-2&2&1\end{bmatrix}=\mathbf A.
$$

## The factorization A = LU in general

**Theorem (no row exchanges).** If elimination on a square matrix $\mathbf A$ meets no zero pivot, then

$$
\mathbf A=\mathbf L\mathbf U ,
\label{lu}
$$

where $\mathbf U$ is the upper triangular matrix produced by elimination, with the pivots on its diagonal, and $\mathbf L$ is lower triangular with 1s on its diagonal and the multiplier $\ell_{ij}$ (the multiple of pivot row $j$ subtracted from row $i$) in position $(i,j)$ below the diagonal.

**Proof, one row at a time.** Follow row $i$ of $\mathbf A$ through elimination. At stage $j$ (for each $j<i$) it has $\ell_{ij}$ times the pivot row $j$ subtracted from it. The pivot row $j$ at that moment is already *final*: rows above the current stage are never changed again, so pivot row $j$ is exactly row $j$ of $\mathbf U$. After all its stages, row $i$ has become row $i$ of $\mathbf U$. So

$$
(\text{row } i \text{ of } \mathbf U)=(\text{row } i\text{ of }\mathbf A)-\sum_{j<i}\ell_{ij}\,(\text{row } j \text{ of }\mathbf U),
$$

that is,

$$
\text{row } i \text{ of } \mathbf A=\sum_{j<i}\ell_{ij}\,(\text{row } j\text{ of }\mathbf U)+1\cdot(\text{row } i\text{ of }\mathbf U).
$$

By the row rule of matrix multiplication, the right side is row $i$ of $\mathbf L\mathbf U$, where row $i$ of $\mathbf L$ is $(\ell_{i1},\dots,\ell_{i,i-1},1,0,\dots,0)$. This holds for every $i$, so $\mathbf A=\mathbf L\mathbf U$. $\square$

For the example, row 3: $-1(2,1,1)-3(0,-1,-2)+1(0,0,-4)=(-2,\,-1+3,\,-1+6-4)=(-2,2,1)$, which is row 3 of $\mathbf A$.

**The reading.** Elimination goes from $\mathbf A$ to $\mathbf U$ by subtracting multiples of rows; $\mathbf L$ goes back by adding them. $\mathbf L$ is a complete record of elimination: a program that stores the multipliers as it goes (in the zeros it creates below the diagonal, so no extra memory is needed) has factored the matrix.

**Two special cases.** If $\mathbf A$ is already upper triangular, no elimination happens: $\mathbf L=\mathbf I$, $\mathbf U=\mathbf A$. If $\mathbf A$ is lower triangular with 1s on the diagonal, elimination turns it into the identity: $\mathbf U=\mathbf I$ and $\mathbf L=\mathbf A$. For example
$\begin{bmatrix}1&0&0\\2&1&0\\-1&3&1\end{bmatrix}$ has multipliers 2, −1, 3, exactly its own entries.

## Solving Ax = b with the factors

Since $\mathbf A=\mathbf L\mathbf U$, the system $\mathbf L(\mathbf U\mathbf x)=\mathbf b$ splits into two triangular systems:

$$
\text{first}\quad\mathbf L\mathbf c=\mathbf b\quad(\text{forward substitution}),\qquad
\text{then}\quad\mathbf U\mathbf x=\mathbf c\quad(\text{back substitution}).
\label{twosolves}
$$

Forward substitution finds $c_1$ first, then $c_2$, and so on; it repeats exactly what elimination did to $\mathbf b$. Back substitution is the one from [[gaussian-elimination]].

!!! example "Two right-hand sides with one factorization"

    *$\mathbf b=(3,9,1)$.* Forward: $c_1=3$; $\;3c_1+c_2=9\Rightarrow c_2=0$; $\;-c_1-3c_2+c_3=1\Rightarrow c_3=1+3=4$. Back: $-4x_3=4\Rightarrow x_3=-1$; $\;-x_2-2x_3=0\Rightarrow x_2=2$; $\;2x_1+x_2+x_3=3\Rightarrow x_1=1$. So $\mathbf x=(1,2,-1)$, as in the elimination note.

    *$\mathbf b=(1,5,3)$, same $\mathbf L$ and $\mathbf U$.* Forward: $c_1=1$; $c_2=5-3=2$; $c_3=3+1+6=10$. Back: $x_3=10/(-4)=-\tfrac52$; $\;-x_2+5=2\Rightarrow x_2=3$; $\;2x_1+3-\tfrac52=1\Rightarrow x_1=\tfrac14$. Check: $2\cdot\tfrac14+3-\tfrac52=1$, $\;6\cdot\tfrac14+6-\tfrac52=5$, $\;-2\cdot\tfrac14+6-\tfrac52=3$.

**Factor once, solve many times.** This is how numerical libraries are organized. LAPACK's `dgetrf` computes the factors (about $n^3/3$ multiply–subtracts) and `dgetrs` does the two triangular solves (about $n^2$ per right side); `numpy.linalg.solve` calls both, and `scipy.linalg.lu_factor` / `lu_solve` expose them separately so that the factors can be reused. Triangular solves need nothing but the factors: $\mathbf A$ itself can be discarded.

## Splitting off the pivots: A = LDU

$\mathbf L$ has 1s on its diagonal but $\mathbf U$ has the pivots there. To treat the two sides evenly, divide each row of $\mathbf U$ by its pivot and collect the pivots in a diagonal matrix $\mathbf D$:

$$
\mathbf U=\mathbf D\,\mathbf U' ,\qquad \mathbf A=\mathbf L\mathbf D\mathbf U' ,
$$

where $\mathbf U'$ is upper triangular with 1s on the diagonal. (The prime is usually dropped: in $\mathbf L\mathbf D\mathbf U$ it is understood that $\mathbf U$ has unit diagonal.) For the example,

$$
\begin{bmatrix}2&1&1\\0&-1&-2\\0&0&-4\end{bmatrix}
=\begin{bmatrix}2&0&0\\0&-1&0\\0&0&-4\end{bmatrix}\begin{bmatrix}1&\tfrac12&\tfrac12\\0&1&2\\0&0&1\end{bmatrix},
$$

so $\mathbf A=\mathbf L\mathbf D\mathbf U$ with $\mathbf D=\mathrm{diag}(2,-1,-4)$.

**Uniqueness.** If $\mathbf A$ is invertible, there is only one way to write $\mathbf A=\mathbf L\mathbf D\mathbf U$ with $\mathbf L$ unit lower triangular, $\mathbf D$ diagonal and $\mathbf U$ unit upper triangular. Whatever order of operations a program uses (row by row, column by column, the "Crout" arrangement, in blocks), it must arrive at the same $\mathbf L$, $\mathbf D$ and $\mathbf U$. The proof uses inverses of triangular matrices and is given in [[inverses-and-transposes]]. For symmetric matrices the uniqueness forces $\mathbf U=\mathbf L^{\mathsf T}$, giving $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$, also shown there.

## Row exchanges and permutation matrices

A zero in a pivot position needs a row exchange. The simplest example:

$$
\begin{bmatrix}0&2\\3&4\end{bmatrix}
$$

has no first pivot. No multiple of row 1 can remove the 3 below it, so $\mathbf A=\mathbf L\mathbf U$ is impossible. Exchanging the rows gives $\begin{bmatrix}3&4\\0&2\end{bmatrix}$, already upper triangular.

**Permutation matrices.** Exchanging rows $i$ and $j$ is multiplication on the left by $\mathbf P_{ij}$, the identity matrix with rows $i$ and $j$ exchanged. More generally, a **permutation matrix** is the identity with its rows in any order: it has exactly one 1 in every row and every column, and zeros elsewhere. Facts that follow:

- There are $n!$ permutation matrices of size $n$ (the first row has $n$ choices for the position of its 1, the second $n-1$, and so on): 2 of size 2, 6 of size 3, 24 of size 4.
- The product of two permutation matrices is a permutation matrix (the rows of $\mathbf I$ reordered twice). The order matters: $\mathbf P_{21}\mathbf P_{32}\ne\mathbf P_{32}\mathbf P_{21}$ in general.
- A permutation matrix is undone by its transpose, $\mathbf P^{\mathsf T}\mathbf P=\mathbf I$ ([[inverses-and-transposes]]). An exchange of two rows is its own inverse: $\mathbf P_{ij}\mathbf P_{ij}=\mathbf I$.

**PA = LU.** If elimination needs exchanges, imagine doing all of them first, putting the rows in the order elimination will end up wanting. That reordered matrix $\mathbf P\mathbf A$ needs no exchanges, so it factors:

$$
\mathbf P\mathbf A=\mathbf L\mathbf U .
\label{palu}
$$

**Theorem.** A square matrix $\mathbf A$ is invertible exactly when some permutation $\mathbf P$ makes $\mathbf P\mathbf A=\mathbf L\mathbf U$ with $n$ nonzero pivots. Then $\mathbf A\mathbf x=\mathbf b$ has exactly one solution, found from $\mathbf L\mathbf c=\mathbf P\mathbf b$ and $\mathbf U\mathbf x=\mathbf c$. In the singular case no $\mathbf P$ gives a full set of pivots.

!!! example "A row exchange in a $3\times3$ factorization"

    In [[gaussian-elimination]] the matrix
    $$
    \mathbf A=\begin{bmatrix}1&2&1\\2&4&3\\3&7&2\end{bmatrix}
    $$
    produced a zero in the second pivot position after stage 1 (rows 2 and 3 became $(0,0,1)$ and $(0,1,-1)$). Exchanging rows 2 and 3 *in advance*:
    $$
    \mathbf P_{23}\mathbf A=\begin{bmatrix}1&2&1\\3&7&2\\2&4&3\end{bmatrix}
    =\begin{bmatrix}1&0&0\\3&1&0\\2&0&1\end{bmatrix}\begin{bmatrix}1&2&1\\0&1&-1\\0&0&1\end{bmatrix}=\mathbf L\mathbf U .
    $$
    Elimination on the original order had multipliers $\ell_{21}=2$ and $\ell_{31}=3$. After the exchange the rows have traded places, and so have the multipliers: in $\mathbf L$ the 3 is in row 2 and the 2 in row 3. A program that exchanges rows in the middle of elimination must exchange the already-stored multipliers too.

**Software conventions differ.** `scipy.linalg.lu` returns $\mathbf P$, $\mathbf L$, $\mathbf U$ with $\mathbf A=\mathbf P\mathbf L\mathbf U$ (its $\mathbf P$ is the transpose of the one in Eq. [[#palu]]), and it chooses its own exchanges by the rule of the next section, so its factors for this matrix differ from the hand calculation (it starts with the row $(3,7,2)$ as first pivot row).

## Row exchanges for accuracy: partial pivoting

In exact arithmetic any nonzero pivot will do. On a computer every number carries only a fixed number of digits, and a **tiny pivot** is dangerous. Consider

$$
\begin{aligned}10^{-4}u+v&=1,\\ u+v&=2,\end{aligned}
$$

whose exact solution is $u=10000/9999\approx1.0001$ and $v=9998/9999\approx0.9999$: both are very close to 1, and nothing about the problem is delicate.

*Without an exchange, keeping three significant digits.* The multiplier is $\ell=1/10^{-4}=10000$. The second row becomes $(1-10000)v=2-10000$, which rounds to $-10000\,v=-10000$, so $v=1$ (fine). Back substitution: $10^{-4}u=1-v=0$, so $u=0$. **Completely wrong.** The information in the original entries "1" of row 2 was swamped by the huge multiple of row 1 and rounded away.

*With an exchange.* Put $u+v=2$ first. The multiplier is now $10^{-4}$, the second row becomes $(1-10^{-4})v=1-2\cdot10^{-4}$, which rounds to $v=1$, and then $u=2-1=1$. Correct to three digits.

The same failure happens in ordinary double precision (about 16 digits) when the pivot is $10^{-17}$: without the exchange the computed $u$ is 0. The rule used in practice is **partial pivoting**: at each stage, look down the pivot column and exchange rows so that the entry of **largest absolute value** becomes the pivot. Then every multiplier satisfies $|\ell_{ij}|\le1$, and no row is ever added to another with a huge weight. Partial pivoting is what `numpy.linalg.solve` and LAPACK do by default. (Exchanging columns as well, "complete pivoting", is safer still but rarely worth the cost.)

A different kind of trouble cannot be cured by any pivoting: when the *problem itself* is nearly singular, tiny changes in the data change the exact answer a lot. That is ill-conditioning, treated in [[band-matrices-and-the-second-difference-matrix]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Putting $-\ell_{ij}$ into $\mathbf L$.** The elimination matrix $\mathbf E_{ij}$ contains $-\ell_{ij}$; $\mathbf L$ contains $+\ell_{ij}$. $\mathbf L$ undoes elimination.
    - **Multiplying the inverses in the wrong order.** $\mathbf L=\mathbf E_{21}^{-1}\mathbf E_{31}^{-1}\mathbf E_{32}^{-1}$ (reverse order); only in this order do the multipliers sit unmixed.
    - **Expecting $\mathbf A=\mathbf L\mathbf U$ to exist for every invertible matrix.** It may need a row exchange: $\mathbf P\mathbf A=\mathbf L\mathbf U$.
    - **Forgetting to permute $\mathbf b$.** With $\mathbf P\mathbf A=\mathbf L\mathbf U$, solve $\mathbf L\mathbf c=\mathbf P\mathbf b$.
    - **Mixing conventions.** Some libraries return $\mathbf A=\mathbf P\mathbf L\mathbf U$, others $\mathbf P\mathbf A=\mathbf L\mathbf U$, others a pivot index vector; check the documentation.
    - **Accepting any nonzero pivot in floating point.** A tiny pivot can wipe out the answer; exchange rows for the largest pivot.

## Where it leads

The factors give the inverse ([[inverses-and-transposes]]) and the determinant, $\det\mathbf A=\pm d_1d_2\cdots d_n$ ([[matrices-and-determinants]]). For symmetric matrices the factorization becomes $\mathbf A=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ and, when all pivots are positive, the Cholesky form $\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ used to orthogonalize atomic-orbital bases ([[cholesky-and-generalized-eigenproblem]]). Band matrices keep their band in $\mathbf L$ and $\mathbf U$, which makes them cheap ([[band-matrices-and-the-second-difference-matrix]]). For singular and rectangular matrices, the same elimination produces the echelon form of [[solving-ax-0-and-ax-b]]. How errors in the data propagate to the solution is measured by the condition number ([[matrix-norms-and-condition-number]]).

## Check yourself

1. Factor $\begin{bmatrix}1&2\\3&8\end{bmatrix}$ and $\begin{bmatrix}2&4\\3&5\end{bmatrix}$ as $\mathbf L\mathbf U$.
2. Factor $\begin{bmatrix}1&1&1\\1&2&2\\1&2&3\end{bmatrix}$ as $\mathbf L\mathbf U$. What do you notice about $\mathbf L$ and $\mathbf U$?
3. Find $\mathbf L$, $\mathbf D$, $\mathbf U$ for $\begin{bmatrix}2&1&0\\1&2&1\\0&1&2\end{bmatrix}$.
4. Which permutation $\mathbf P$ makes $\mathbf P\mathbf A=\mathbf L\mathbf U$ possible for $\mathbf A=\begin{bmatrix}0&1&1\\1&2&1\\2&7&9\end{bmatrix}$? Find the factors.
5. With the factors of the worked example, solve $\mathbf A\mathbf x=(0,2,4)$ by forward and back substitution.
6. How many $3\times3$ permutation matrices are there? Find two that do not commute.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\ell_{21}=3$: $\begin{bmatrix}1&2\\3&8\end{bmatrix}=\begin{bmatrix}1&0\\3&1\end{bmatrix}\begin{bmatrix}1&2\\0&2\end{bmatrix}$. $\;\ell_{21}=3/2$: $\begin{bmatrix}2&4\\3&5\end{bmatrix}=\begin{bmatrix}1&0\\3/2&1\end{bmatrix}\begin{bmatrix}2&4\\0&-1\end{bmatrix}$.
2. All multipliers are 1: $\mathbf L=\begin{bmatrix}1&0&0\\1&1&0\\1&1&1\end{bmatrix}$, $\mathbf U=\begin{bmatrix}1&1&1\\0&1&1\\0&0&1\end{bmatrix}$. Here $\mathbf U=\mathbf L^{\mathsf T}$: the matrix is symmetric and all pivots are 1.
3. $\ell_{21}=\tfrac12$, then row 2 is $(0,\tfrac32,1)$ and $\ell_{32}=1/\tfrac32=\tfrac23$, giving row 3 $(0,0,\tfrac43)$. $\mathbf L=\begin{bmatrix}1&0&0\\\tfrac12&1&0\\0&\tfrac23&1\end{bmatrix}$, $\mathbf D=\mathrm{diag}(2,\tfrac32,\tfrac43)$, $\mathbf U=\mathbf L^{\mathsf T}$.
4. Exchange rows 1 and 2: $\mathbf P\mathbf A=\begin{bmatrix}1&2&1\\0&1&1\\2&7&9\end{bmatrix}=\begin{bmatrix}1&0&0\\0&1&0\\2&3&1\end{bmatrix}\begin{bmatrix}1&2&1\\0&1&1\\0&0&4\end{bmatrix}$.
5. Forward: $c_1=0$, $c_2=2-0=2$, $c_3=4+0+6=10$. Back: $x_3=-\tfrac52$, $-x_2+5=2\Rightarrow x_2=3$, $2x_1+3-\tfrac52=0\Rightarrow x_1=-\tfrac14$. Check row 2: $6(-\tfrac14)+2\cdot3-\tfrac52=2$.
6. $3!=6$. For example $\mathbf P_{21}\mathbf P_{32}=\begin{bmatrix}0&0&1\\1&0&0\\0&1&0\end{bmatrix}$ while $\mathbf P_{32}\mathbf P_{21}=\begin{bmatrix}0&1&0\\0&0&1\\1&0&0\end{bmatrix}$.

</details>

## Summary

- Without row exchanges, $\mathbf A=\mathbf L\mathbf U$: $\mathbf U$ is the result of elimination (pivots on its diagonal), $\mathbf L$ is unit lower triangular holding the multipliers $\ell_{ij}$.
- Each row of $\mathbf A$ is its row of $\mathbf U$ plus $\ell_{ij}$ times earlier rows of $\mathbf U$.
- Solve $\mathbf A\mathbf x=\mathbf b$ as $\mathbf L\mathbf c=\mathbf b$, then $\mathbf U\mathbf x=\mathbf c$: $n^2$ operations per right side after an $n^3/3$ factorization.
- $\mathbf A=\mathbf L\mathbf D\mathbf U$ with $\mathbf D$ the pivots is unique.
- With row exchanges, $\mathbf P\mathbf A=\mathbf L\mathbf U$; invertible exactly when a full set of nonzero pivots is found.
- In floating point, choose the largest available pivot (partial pivoting).

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.5, pp. 36-43 (inverses of elementary matrices, $\mathbf A=\mathbf L\mathbf U$, one system as two triangular systems, $\mathbf L\mathbf D\mathbf U$ and its uniqueness, row exchanges, permutation matrices, $\mathbf P\mathbf A=\mathbf L\mathbf U$); Sec. 1.7, pp. 69-71 (roundoff error, a small pivot, partial pivoting). Exercises 1-2 are modelled on Strang's Examples 1 and 3 of Sec. 1.5.

The worked example continues the one of [[gaussian-elimination]]; the tiny-pivot system uses Strang's entry $10^{-4}$ but is worked here independently, with three-digit rounding simulated in code. The row-by-row proof of $\mathbf A=\mathbf L\mathbf U$ is written for this note (Strang proves it by applying elimination to both sides of $\mathbf A=\mathbf L\mathbf U$). The LAPACK and SciPy routine names and conventions were checked against SciPy's `scipy.linalg.lu`. All numbers, including the three-digit and double-precision tiny-pivot runs, come from `Claude outputs/part0_strang_batch2.py` (section A).
