---
id: gaussian-elimination
title: Gaussian elimination - pivots, back substitution, breakdown and cost
summary: Gaussian elimination solves Ax = b by subtracting multiples of each equation from the equations below it until the system is upper triangular, then solving from the bottom up (back substitution). The numbers on the diagonal at each stage are the pivots; the multipliers are l_ij = (entry to be removed)/(pivot). A zero pivot is cured by a row exchange when the matrix is nonsingular; when no exchange helps, the matrix is singular and the system has no solution or infinitely many. For an n×n matrix the left side costs (n³ − n)/3 multiply–subtract operations, about n³/3, and each right side n².
status: in-progress
kind: algorithm
level: introductory
tags: [basics, linear-algebra, gaussian-elimination, pivot, multiplier, back-substitution, upper-triangular, row-exchange, singular-matrix, operation-count, augmented-matrix, strang]
prerequisites: [geometry-of-linear-equations]
related: [matrix-multiplication-and-matrix-algebra, lu-factorization-and-row-exchanges, inverses-and-transposes, band-matrices-and-the-second-difference-matrix, matrices-and-determinants, solving-ax-0-and-ax-b, floating-point-and-numerical-error, cholesky-and-generalized-eigenproblem]
key: opcount
order: 30
date: 2026-12-07
---

## Introduction

The [[geometry-of-linear-equations|previous note]] showed what solving $\mathbf A\mathbf x=\mathbf b$ means. This note shows how to do it. The method, **Gaussian elimination**, is the one taught in school for two equations ("subtract a multiple of one equation from the other to get rid of $x$"), organized so that it works for any number of equations. It is also, almost unchanged, what every scientific library does when it solves a dense linear system, computes a determinant or inverts a matrix: `numpy.linalg.solve` and LAPACK's `dgesv` are Gaussian elimination with a refinement (row exchanges for accuracy) treated in [[lu-factorization-and-row-exchanges]].

**The familiar picture.** For $x+2y=5$ and $3x+4y=11$, subtract 3 times the first equation from the second. The $x$ disappears and leaves $-2y=-4$, so $y=2$; then the first equation gives $x=5-4=1$. Two steps: **eliminate** an unknown, then **back-substitute**.

**The idea in general.** Use the first equation to remove the first unknown from every equation below it. Then use the (new) second equation to remove the second unknown from every equation below *it*, and so on. At the end the last equation contains only the last unknown, the one above it only the last two, and so on: the system has become **upper triangular**, and it is solved from the bottom up. The number that does the removing at each stage, the coefficient of the unknown being eliminated in the equation being used, is called a **pivot**.

**What can go wrong.** A pivot might be zero, and one cannot divide by zero. Sometimes exchanging two equations cures this; sometimes nothing does, and that is exactly the **singular** case of the previous note. Elimination therefore does more than compute: it *diagnoses* whether the system has one solution, none or infinitely many.

**How this note gets there.** It works a $3\times3$ example in full, first with equations and then in the compact augmented-matrix form, states the algorithm, shows the two kinds of breakdown with examples, counts the operations (why the cost grows like $n^3/3$), and ends with common mistakes, exercises and a summary.

## A complete example

Solve

$$
\begin{aligned}
2x+\phantom{2}y+z&=3,\\
6x+2y+z&=9,\\
-2x+2y+z&=1.
\end{aligned}
$$

**Stage 1: remove $x$ from equations 2 and 3.** The first pivot is the coefficient of $x$ in equation 1, namely **2**. To remove $6x$ from equation 2 we subtract $6/2=3$ times equation 1; to remove $-2x$ from equation 3 we subtract $(-2)/2=-1$ times equation 1, which is the same as adding equation 1. These ratios are the **multipliers**:

$$
\ell_{21}=\frac{6}{2}=3,\qquad \ell_{31}=\frac{-2}{2}=-1 .
$$

Equation 2 minus 3 × equation 1: $(6-6)x+(2-3)y+(1-3)z=9-9$, that is $-y-2z=0$.
Equation 3 minus $(-1)$ × equation 1: $(-2+2)x+(2+1)y+(1+1)z=1+3$, that is $3y+2z=4$.

$$
\begin{aligned}
2x+y+z&=3,\\
-y-2z&=0,\\
3y+2z&=4.
\end{aligned}
$$

**Stage 2: remove $y$ from equation 3.** Ignore equation 1 now; it has done its job. The second pivot is the coefficient of $y$ in the new equation 2, namely **−1**. The multiplier is $\ell_{32}=3/(-1)=-3$, so we subtract $-3$ times equation 2 from equation 3, i.e. add 3 times it: $(3-3)y+(2-6)z=4+0$, that is $-4z=4$.

$$
\begin{aligned}
2x+y+z&=3,\\
-y-2z&=0,\\
-4z&=4.
\end{aligned}
$$

This system is **upper triangular**: below the diagonal of coefficients everything is zero. The pivots are **2, −1, −4**.

**Back substitution.** Solve from the last equation up, substituting each value as soon as it is known:

- $-4z=4$ gives $z=-1$;
- $-y-2(-1)=0$ gives $-y+2=0$, so $y=2$;
- $2x+2+(-1)=3$ gives $2x=2$, so $x=1$.

**Check** in the original equations: $2+2-1=3$, $6+4-1=9$, $-2+4-1=1$. The solution is $(x,y,z)=(1,2,-1)$.

**Why the solution does not change.** Subtracting a multiple of one equation from another produces an equivalent system: any $(x,y,z)$ satisfying the old equations satisfies the new ones, and the step can be undone by adding the same multiple back. So the triangular system has exactly the same solutions as the original.

## The augmented matrix: elimination without the letters

Writing $x$, $y$, $z$ and $=$ at every step is wasteful. Keep only the numbers, with the right-hand side as an extra column after a bar, the **augmented matrix** $[\mathbf A\mid\mathbf b]$, and apply every operation to whole rows:

$$
\left[\begin{array}{rrr|r}2&1&1&3\\6&2&1&9\\-2&2&1&1\end{array}\right]
\;\xrightarrow[\;R_3-(-1)R_1\;]{R_2-3R_1}\;
\left[\begin{array}{rrr|r}2&1&1&3\\0&-1&-2&0\\0&3&2&4\end{array}\right]
$$

$$
\xrightarrow{\;R_3-(-3)R_2\;}\;
\left[\begin{array}{rrr|r}2&1&1&3\\0&-1&-2&0\\0&0&-4&4\end{array}\right].
$$

Here $R_i$ means "row $i$". Carrying $\mathbf b$ along as a column guarantees that whatever is done to the left side is also done to the right side. The final matrix is $[\mathbf U\mid\mathbf c]$, with $\mathbf U$ upper triangular, and back substitution solves $\mathbf U\mathbf x=\mathbf c$.

**A second right-hand side costs little.** Elimination on $\mathbf A$ does not depend on $\mathbf b$: the multipliers 3, −1, −3 are the same for every right side. For $\mathbf b=(4,10,6)$ apply them to $\mathbf b$ alone: $10-3\cdot4=-2$; $6+4=10$; $10+3(-2)=4$. Back substitution on $\mathbf U\mathbf x=(4,-2,4)$ gives $z=-1$, $-y+2=-2$ so $y=4$, and $2x+4-1=4$ so $x=\tfrac12$. Recording the multipliers so that new right sides can be handled cheaply is the idea behind the [[lu-factorization-and-row-exchanges|LU factorization]].

## The algorithm

For a square system with $n$ unknowns, assuming for now that no zero pivot appears:

**Forward elimination.** For each stage $k=1,2,\dots,n-1$:

1. The **pivot** is the current entry $a_{kk}$ (it must not be zero).
2. For each row $i$ below it ($i=k+1,\dots,n$), compute the **multiplier**
   $$
   \ell_{ik}=\frac{a_{ik}}{a_{kk}}=\frac{\text{entry to eliminate}}{\text{pivot}} .
   \label{multiplier}
   $$
3. Replace row $i$ by row $i$ minus $\ell_{ik}$ times row $k$ (right-hand side included). This puts a zero in position $(i,k)$.

After stage $n-1$ the matrix is upper triangular, $\mathbf U$, with the pivots $u_{11},\dots,u_{nn}$ on its diagonal.

**Back substitution.** For $i=n,n-1,\dots,1$:

$$
x_i=\frac{1}{u_{ii}}\Big(c_i-\sum_{j=i+1}^{n}u_{ij}x_j\Big).
\label{backsub}
$$

The sum uses only unknowns already found (those with larger index). Each step divides by a pivot, so all $n$ pivots must be nonzero.

**The rule to remember:** *multiplier = entry to eliminate divided by the pivot; subtract multiplier times pivot row.* Using "subtract" consistently (rather than sometimes adding) keeps the signs of the multipliers meaningful; they become the entries of $\mathbf L$ in $\mathbf A=\mathbf L\mathbf U$.

**A by-product: the determinant.** The determinant of $\mathbf A$ equals the product of the pivots (with a sign change for every row exchange). For the example, $2\cdot(-1)\cdot(-4)=8$, which is $\det\mathbf A$. This is how computers evaluate determinants; the reason is given in [[matrices-and-determinants]].

## When elimination breaks down

A zero in a pivot position stops the algorithm, because the multipliers would divide by zero. Note that the zero may not be visible in the original matrix: it can be *created* by an earlier stage. There are two possibilities.

**Curable: exchange rows.** Solve

$$
\begin{aligned}
x+2y+z&=4,\\
2x+4y+3z&=9,\\
3x+7y+2z&=12.
\end{aligned}
$$

$$
\left[\begin{array}{rrr|r}1&2&1&4\\2&4&3&9\\3&7&2&12\end{array}\right]
\;\to\;
\left[\begin{array}{rrr|r}1&2&1&4\\0&0&1&1\\0&1&-1&0\end{array}\right].
$$

After stage 1 the second pivot position holds 0 (the $y$ disappeared from equation 2 together with the $x$). But equation 3 below it has a nonzero $y$ coefficient. Exchanging rows 2 and 3 makes the system triangular at once:

$$
\left[\begin{array}{rrr|r}1&2&1&4\\0&1&-1&0\\0&0&1&1\end{array}\right],
\qquad z=1,\quad y-1=0\Rightarrow y=1,\quad x+2+1=4\Rightarrow x=1 .
$$

The pivots are 1, 1, 1 and the system is **nonsingular**: only the order of the equations was unlucky. A row exchange is harmless, since the order in which equations are written does not change their solutions.

**Incurable: the matrix is singular.** Now take

$$
\left[\begin{array}{rrr|r}1&2&1&b_1\\2&4&3&b_2\\3&6&4&b_3\end{array}\right]
\;\to\;
\left[\begin{array}{rrr|c}1&2&1&b_1\\0&0&1&b_2-2b_1\\0&0&1&b_3-3b_1\end{array}\right].
$$

The whole second column is zero below the first pivot, so no row exchange can bring a nonzero entry into the second pivot position. The two remaining equations both read $z=\dots$:

- for $\mathbf b=(1,3,4)$ they are $z=1$ and $z=1$: consistent, $z=1$, but then the first equation $x+2y=0$ cannot determine $x$ and $y$ separately. **Infinitely many** solutions, $(x,y,z)=(-2y,\,y,\,1)$ for any $y$.
- for $\mathbf b=(1,3,5)$ they are $z=1$ and $z=2$: contradictory, **no solution**.

There is no full set of three pivots. This is the singular case: column 2 is twice column 1, so the columns lie in a plane (the column picture of [[geometry-of-linear-equations]]), and $\det\mathbf A=0$.

**The rule.** A square system is nonsingular exactly when elimination, with row exchanges allowed, produces $n$ nonzero pivots; then it has exactly one solution. If at some stage the pivot position and every entry below it are zero, the matrix is singular. How to continue elimination in that case, and describe all solutions, is the subject of [[solving-ax-0-and-ax-b]].

!!! note "Small pivots"

    In exact arithmetic any nonzero pivot will do. On a computer a pivot that is *tiny* compared with the other entries produces huge multipliers and amplifies rounding errors. Practical codes therefore exchange rows even when it is not strictly necessary, choosing the largest available entry in the column as pivot (**partial pivoting**). See [[lu-factorization-and-row-exchanges]] and [[band-matrices-and-the-second-difference-matrix]].

## How much work does elimination take?

The cost matters because $n$ is often large: thousands of unknowns are routine, and the cost decides what can be computed. Count, as one **operation**, either one division (to find a multiplier) or one multiply–subtract (to update one entry: $a_{ij}\leftarrow a_{ij}-\ell_{ik}a_{kj}$).

**Left side.** At stage $k$, the rows still being changed and the columns still in play each number $m=n-k+1$ (the pivot row and column included). For each of the $m-1$ rows below the pivot, one division gives the multiplier and $m-1$ multiply–subtracts update the rest of the row. Stage $k$ therefore costs $(m-1)\cdot m=m^2-m$ operations. The stages run from $m=n$ down to $m=2$ (and $m=1$ contributes $1-1=0$), so

$$
\sum_{m=1}^{n}(m^2-m)=\frac{n(n+1)(2n+1)}{6}-\frac{n(n+1)}{2}=\frac{n^3-n}{3}\approx\frac{n^3}{3}.
\label{opcount}
$$

The two sums are the standard formulas for $1^2+2^2+\dots+n^2$ and $1+2+\dots+n$.

**Right side.** Forward elimination changes each entry of $\mathbf b$ below the pivot once per stage: $(n-1)+(n-2)+\dots+1=n(n-1)/2$ multiply–subtracts. Back substitution needs, for $x_i$, the $n-i$ multiply–subtracts of the sum in [[#backsub]] and one division: $1+2+\dots+n=n(n+1)/2$. Together

$$
\frac{n(n-1)}{2}+\frac{n(n+1)}{2}=n^2 .
$$

| $n$ | left side $(n^3-n)/3$ | each right side $n^2$ |
|---:|---:|---:|
| 2 | 2 | 4 |
| 3 | 8 | 9 |
| 10 | 330 | 100 |
| 100 | 333 300 | 10 000 |
| 1000 | 333 333 000 | 1 000 000 |

**What the table says.** For large $n$ the work on $\mathbf A$ dominates and grows like $n^3/3$: doubling $n$ multiplies it by 8. Once $\mathbf A$ has been eliminated, each additional right side costs only $n^2$, which is why one factorizes a matrix once and reuses it. Numerical-analysis texts usually count multiplications and additions separately ("flops"); the same count then reads $\tfrac23n^3$ to leading order.

**Faster in principle.** Methods that need fewer than $n^3$ operations do exist (the first, due to Strassen, needs a multiple of $n^{\log_27}\approx n^{2.81}$), but their large constants and awkward bookkeeping make plain elimination the method of choice in practice. Much larger savings come from structure: a matrix with nonzeros only near the diagonal ([[band-matrices-and-the-second-difference-matrix]]) costs only a multiple of $n$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Forgetting the right-hand side.** Every row operation acts on $\mathbf b$ too; the augmented matrix makes this automatic.
    - **Using the original row instead of the updated one.** At stage 2 the pivot row is the *new* row 2, after stage 1 changed it.
    - **Sign errors in the multiplier.** The multiplier is entry divided by pivot, and the operation is *subtract*. With $\ell=-1$, subtracting means adding.
    - **Dividing by a zero pivot, or stopping too early.** A zero pivot calls for a row exchange with a lower row; only if every entry below is also zero is the matrix singular.
    - **Exchanging columns casually.** Exchanging two columns reorders the unknowns; keep track of it or exchange rows only.
    - **Believing a small determinant means "nearly singular".** Scaling a matrix by $10^{-1}$ makes the $n\times n$ determinant $10^{-n}$ times smaller without changing anything essential; nearness to singularity is measured by the condition number, not the determinant.

## Where it leads

Each elimination step is multiplication by a simple matrix ([[matrix-multiplication-and-matrix-algebra]]), and recording the multipliers gives $\mathbf A=\mathbf L\mathbf U$ with row exchanges $\mathbf P\mathbf A=\mathbf L\mathbf U$ ([[lu-factorization-and-row-exchanges]]). Elimination continued upward computes the inverse ([[inverses-and-transposes]]). For symmetric positive definite matrices, such as overlap matrices in quantum chemistry, elimination takes the symmetric form called the Cholesky factorization ([[cholesky-and-generalized-eigenproblem]]). For rectangular or singular systems, elimination to echelon form reveals the rank and all solutions ([[solving-ax-0-and-ax-b]]).

## Check yourself

1. Solve $2x+3y=1$, $10x+9y=11$ by elimination. What are the multiplier and the two pivots?
2. Solve $u+v+w=6$, $u+2v+2w=11$, $2u+3v-4w=3$. List the pivots. Then solve again with right side $(7,10,3)$, reusing the multipliers.
3. For which numbers $a$ does elimination fail to produce three pivots for $\begin{bmatrix}a&2&3\\a&a&4\\a&a&a\end{bmatrix}$?
4. A matrix needs a row exchange at stage 2. After the exchange the pivots are 1, 1, 1. Is the matrix singular? What is $|\det\mathbf A|$?
5. Roughly how many operations does elimination need for $n=2000$? How much longer than $n=1000$?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\ell_{21}=10/2=5$. Row 2 minus 5 × row 1: $(9-15)y=11-5$, so $-6y=6$, $y=-1$; then $2x-3=1$, $x=2$. Pivots 2 and −6.
2. $\ell_{21}=1$, $\ell_{31}=2$: rows become $v+w=5$ and $v-6w=-9$. Then $\ell_{32}=1$: $-7w=-14$. Pivots 1, 1, −7. Back substitution: $w=2$, $v=3$, $u=1$. For $\mathbf b=(7,10,3)$: $10-7=3$, $3-14=-11$, then $-11-3=-14$; so $w=2$, $v=1$, $u=4$.
3. Stage 1 needs $a\ne0$. Subtracting row 1 from rows 2 and 3 gives $(0,a-2,1)$ and $(0,a-2,a-3)$, so stage 2 needs $a\ne2$. Then row 3 minus row 2 gives $(0,0,a-4)$, so stage 3 needs $a\ne4$. Elimination fails for $a=0,2,4$ (indeed $\det=a(a-2)(a-4)$).
4. No: three nonzero pivots after the exchange mean the matrix is nonsingular. $\det\mathbf A=-(1\cdot1\cdot1)=-1$ (one exchange flips the sign), so $|\det\mathbf A|=1$.
5. About $n^3/3\approx2.7\times10^9$ operations for $n=2000$, eight times the $3.3\times10^8$ for $n=1000$.

</details>

## Summary

- Elimination subtracts multiples $\ell_{ik}=a_{ik}/a_{kk}$ of the pivot row from the rows below, column by column, until the matrix is upper triangular.
- Back substitution solves the triangular system from the last unknown upward.
- Nonzero pivots (after possible row exchanges) for every column: one solution. A column with no available pivot: singular, with no solution or infinitely many.
- The product of the pivots is $\pm\det\mathbf A$.
- Cost: $(n^3-n)/3\approx n^3/3$ operations on $\mathbf A$, plus $n^2$ per right-hand side.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.1, pp. 1-3 (elimination versus determinants, the singular case); Sec. 1.3, pp. 13-16 (an example of Gaussian elimination, the augmented form, breakdown of elimination, the cost of elimination); Problems 1.3.1, 1.3.30 and 1.3.31 are the models for exercises 1-3.

The worked examples are chosen for this note. The operation count follows Strang's convention (a division or a multiply–subtract is one operation) and his result $(n^3-n)/3$ for the left side and $n^2$ for each right side; the derivation is written out here in full. The determinant as product of pivots is proved in Strang Sec. 4.2-4.3 and in [[matrices-and-determinants]]. Every number, including the operation counts (counted by a loop and compared with the formulas) and the flop count $\tfrac23n^3-\tfrac12n^2-\tfrac16n$, comes from `Claude outputs/part0_strang_batch1.py` (section C).
