---
id: band-matrices-and-the-second-difference-matrix
title: Band matrices, the second-difference matrix, and ill-conditioning
summary: Replacing −u'' = f on [0,1] (u(0) = u(1) = 0) by second differences at n grid points gives Ku = h²f with K the tridiagonal, symmetric matrix with 2 on the diagonal and −1 beside it. The second difference is exact for cubics and has error (h²/12)u'''' in general, so the discrete solution converges like h². Elimination on K never leaves the band: the pivots are (j+1)/j, the multipliers −j/(j+1), K = LDLᵀ with bidiagonal L, det K = n+1, and the cost drops from n³/3 to about 2n operations (w²n for half-bandwidth w). K⁻¹ is completely full, so band systems are solved, never inverted. Finally, ill-conditioning (a nearly singular problem, such as the Hilbert matrix) is distinguished from instability (a bad algorithm): pivoting cures the second, nothing cures the first.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, band-matrix, tridiagonal-matrix, second-difference, finite-differences, boundary-value-problem, ldlt, thomas-algorithm, sparsity, fill-in, green-function, ill-conditioning, hilbert-matrix, condition-number, strang]
prerequisites: [inverses-and-transposes, lu-factorization-and-row-exchanges]
related: [finite-difference-derivatives, grid-hamiltonians-finite-difference-and-dvr, basis-orthogonalization, matrix-norms-and-condition-number, floating-point-and-numerical-error, positive-definite-matrices, finite-element-method, taylor-and-maclaurin-expansions]
key: kmatrix
order: 70
date: 2026-12-07
---

## Introduction

The matrices met so far were small and full of nonzero numbers. The matrices met in real calculations are large, often with thousands or millions of rows, and they are almost always **structured**: most of their entries are zero, and the nonzero ones sit in a pattern. Elimination should exploit that pattern, and with the right pattern the cost of solving falls from $n^3/3$ to a small multiple of $n$.

**Where such matrices come from.** A differential equation asks for a function $u(x)$ at every point. A computer can only keep finitely many numbers, so the function is replaced by its values $u_1,\dots,u_n$ on a grid of points, and derivatives are replaced by **differences** of neighbouring values. Because each difference involves only nearby points, each equation involves only a few neighbouring unknowns, and the matrix is nonzero only near its diagonal: a **band matrix**. The simplest and most important example is the second derivative, which gives a **tridiagonal** matrix with $2$ on the diagonal and $-1$ beside it. The same matrix, times $1/(2h^2)$, is the finite-difference kinetic-energy operator $-\tfrac12\,d^2/dx^2$ used to solve the Schrödinger equation on a grid ([[grid-hamiltonians-finite-difference-and-dvr]]).

**Three lessons.** Elimination on a band matrix stays inside the band, so it is cheap. The inverse of a band matrix is completely full, so it should never be formed. And some matrices are so close to singular that *no* algorithm can solve them accurately: this **ill-conditioning** is a property of the problem, unlike the tiny-pivot failure of [[lu-factorization-and-row-exchanges]], which was a property of the algorithm.

**How this note gets there.** It sets up the boundary-value problem, derives the second difference and its error from Taylor series, builds the matrix $\mathbf K$, eliminates it by hand to find its pivots and determinant, counts the operations for band matrices, solves two examples and measures the $h^2$ convergence, shows that $\mathbf K^{-1}$ is full, and ends with ill-conditioning and the Hilbert matrix, mistakes, exercises and a summary.

## The problem: a two-point boundary-value problem

Find a function $u(x)$ on $0\le x\le1$ with

$$
-\frac{d^2u}{dx^2}=f(x),\qquad u(0)=0,\quad u(1)=0 .
\label{bvp}
$$

The source $f$ is given. Physically, $u$ could be the steady temperature in a rod whose ends are held at 0 and which is heated along its length at rate $f(x)$, or the sag of a string under a load $f$. Without the boundary conditions any straight line $C+Dx$ could be added to a solution (its second derivative is zero); the two conditions fix $C$ and $D$. For $f=1$ the solution is $u=x(1-x)/2$: indeed $u''=-1$ and $u(0)=u(1)=0$.

## The second difference

Choose $n$ interior grid points $x_j=jh$, $j=1,\dots,n$, spaced by $h=1/(n+1)$, so that $x_0=0$ and $x_{n+1}=1$ are the ends. The second derivative is approximated by the **second difference**

$$
\frac{d^2u}{dx^2}(x)\approx\frac{u(x+h)-2u(x)+u(x-h)}{h^2}.
\label{seconddiff}
$$

**How accurate is it?** Expand both neighbours in Taylor series about $x$ ([[taylor-and-maclaurin-expansions]]):

$$
u(x\pm h)=u\pm hu'+\frac{h^2}{2}u''\pm\frac{h^3}{6}u'''+\frac{h^4}{24}u''''\pm\cdots
$$

Adding the two series, the odd powers cancel:

$$
u(x+h)-2u(x)+u(x-h)=h^2u''+\frac{h^4}{12}u''''+\cdots,
$$

so the second difference equals $u''+\tfrac{h^2}{12}u''''+\dots$. The error is proportional to $h^2$: halving the step cuts the error by four. And if $u$ is a polynomial of degree 3 or less, $u''''=0$ and the second difference is **exact**.

!!! example "Checking the error formula"

    At $x=0.3$ with $h=0.1$: for $u=x^2$ the second difference is exactly $2=u''$. For $u=\sin x$ it is $-0.295274$, while $u''=-\sin0.3=-0.295520$; the difference $2.462\times10^{-4}$ matches $\tfrac{h^2}{12}u''''=\tfrac{0.01}{12}\sin0.3=2.463\times10^{-4}$.

## The matrix K

Replace $-u''=f$ at each grid point by its difference version, writing $u_j$ for the approximation to $u(x_j)$ and multiplying through by $h^2$:

$$
-u_{j-1}+2u_j-u_{j+1}=h^2f(x_j),\qquad j=1,\dots,n,
$$

with $u_0=u_{n+1}=0$ from the boundary conditions (so those terms simply drop out of the first and last equations). For $n=5$ ($h=1/6$) the $n$ equations are $\mathbf K\mathbf u=h^2\mathbf f$ with

$$
\mathbf K=\begin{bmatrix}2&-1&&&\\-1&2&-1&&\\&-1&2&-1&\\&&-1&2&-1\\&&&-1&2\end{bmatrix}
\label{kmatrix}
$$

(blank entries are zero). Three properties stand out:

1. **Tridiagonal.** Every nonzero entry is on the main diagonal or next to it. A row has at most three nonzeros, whatever $n$ is.
2. **Symmetric.** $\mathbf K^{\mathsf T}=\mathbf K$, reflecting the symmetry of $d^2/dx^2$. (A first derivative, approximated by $u_{j+1}-u_{j-1}$, would give an antisymmetric matrix.)
3. **Positive pivots.** As shown next, every pivot is positive, so no row exchanges are ever needed. Such symmetric matrices are **positive definite** ([[positive-definite-matrices]]).

## Elimination on K: pivots, multipliers and determinant

Eliminate the first column: only row 2 has a nonzero below the pivot 2. The multiplier is $\ell_{21}=-1/2$, and row 2 becomes $(0,\;2-\tfrac12,\;-1,0,0)=(0,\tfrac32,-1,0,0)$. One division and one multiply–subtract did all the work, and row 2 still has the same short pattern. The same happens at every stage.

**The pattern.** Suppose the $j$-th pivot is $d_j$. The next row starts as $(\dots,-1,2,-1,\dots)$; the multiplier is $\ell_{j+1,j}=-1/d_j$, and the next pivot is

$$
d_{j+1}=2-\frac{1}{d_j}.
$$

Starting from $d_1=2=\tfrac21$: $d_2=2-\tfrac12=\tfrac32$, $d_3=2-\tfrac23=\tfrac43$, and in general, if $d_j=\tfrac{j+1}{j}$ then $d_{j+1}=2-\tfrac{j}{j+1}=\tfrac{j+2}{j+1}$. By induction,

$$
d_j=\frac{j+1}{j},\qquad \ell_{j+1,j}=-\frac{j}{j+1},\qquad \det\mathbf K_n=d_1d_2\cdots d_n=\frac21\cdot\frac32\cdots\frac{n+1}{n}=n+1 .
$$

For $n=5$ the pivots are $2,\tfrac32,\tfrac43,\tfrac54,\tfrac65$ and $\det\mathbf K_5=6$. The pivots are all positive and approach 1 as $n$ grows.

**The factors.** Since $\mathbf K$ is symmetric, $\mathbf K=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ ([[inverses-and-transposes]]), with $\mathbf D=\mathrm{diag}(d_1,\dots,d_n)$ and

$$
\mathbf L=\begin{bmatrix}1&&&&\\-\tfrac12&1&&&\\&-\tfrac23&1&&\\&&-\tfrac34&1&\\&&&-\tfrac45&1\end{bmatrix}.
$$

$\mathbf L$ is **bidiagonal**: the factors keep the band of $\mathbf K$. Together, $\mathbf L$, $\mathbf D$ and $\mathbf L^{\mathsf T}$ hold about $2n$ numbers, the same information as the $3n-2$ nonzeros of $\mathbf K$.

## Band matrices and the cost of elimination

A matrix has **half-bandwidth** $w$ if $a_{ij}=0$ whenever $|i-j|\ge w$: $w=1$ is diagonal, $w=2$ tridiagonal, $w=n$ full. **Elimination never creates nonzeros outside the band** (no "fill-in" outside it): at each stage the pivot row has nonzeros only in the next $w-1$ columns, and it is subtracted only from the $w-1$ rows below that have a nonzero in the pivot column. So $\mathbf L$ and $\mathbf U$ have the same band as $\mathbf A$.

**Counting.** Each stage costs at most $(w-1)$ rows times ($1$ division $+$ $(w-1)$ multiply–subtracts), that is $w(w-1)$ operations, and there are about $n$ stages. Counting exactly (the last stages are shorter, because the band runs into the corner):

$$
\text{operations for } \mathbf L\mathbf U=\tfrac13w(w-1)(3n-2w+1)\approx w^2n .
\label{bandcount}
$$

For a full matrix ($w=n$) this is $(n^3-n)/3$ again; for a tridiagonal matrix ($w=2$) it is $2(n-1)$. Solving with the factors then costs $n-1$ operations forward and $2n-1$ backward. For $n=10^6$ unknowns, a tridiagonal factorization takes about $2\times10^6$ operations instead of $3.3\times10^{17}$: the difference between a millisecond and about a year. The tridiagonal version of elimination is often called the **Thomas algorithm**; SciPy provides it as `scipy.linalg.solve_banded`.

![Nonzero patterns for n = 8: K is tridiagonal (22 nonzeros), its factor L is bidiagonal (15 nonzeros), and the inverse of K is completely full (64 nonzeros).](band-matrix-patterns.png)

## Solving the discrete problem

!!! example "$f=1$: the discrete solution is exact"

    For $n=4$ ($h=\tfrac15$), $\mathbf K\mathbf u=h^2(1,1,1,1)$ gives
    $$
    \mathbf u=(0.08,\;0.12,\;0.12,\;0.08),
    $$
    which equals $x_j(1-x_j)/2$ at $x_j=0.2,0.4,0.6,0.8$ exactly. The reason: the true solution is a quadratic, for which the second difference is exact, so the true values satisfy the discrete equations, and since $\mathbf K$ is invertible they are *the* solution. The same holds for $n=9$ (left panel of the figure).

!!! example "$f=\pi^2\sin\pi x$: the error falls like $h^2$"

    The exact solution is $u=\sin\pi x$. The largest error $\max_j|u_j-\sin\pi x_j|$ is

    | $n$ | $h$ | max error | ratio to previous |
    |---:|---:|---:|---:|
    | 4 | 1/5 | $3.19\times10^{-2}$ | |
    | 9 | 1/10 | $8.27\times10^{-3}$ | 3.86 |
    | 19 | 1/20 | $2.06\times10^{-3}$ | 4.02 |
    | 39 | 1/40 | $5.14\times10^{-4}$ | 4.00 |
    | 79 | 1/80 | $1.29\times10^{-4}$ | 4.00 |

    Halving $h$ divides the error by 4, as the Taylor analysis predicts; the error is close to $\tfrac{\pi^2}{12}h^2$ (right panel). With `solve_banded` and $n=2000$ the error is $2.1\times10^{-7}$.

![Left: for f = 1 the discrete solutions with n = 4 and n = 9 lie exactly on x(1−x)/2. Right: for f = π² sin πx the largest error falls like h², close to (π²/12)h².](second-difference-solutions.png)

## The inverse of K is full

The inverse of a band matrix is in general **dense**. For $n=4$,

$$
\mathbf K_4^{-1}=\frac15\begin{bmatrix}4&3&2&1\\3&6&4&2\\2&4&6&3\\1&2&3&4\end{bmatrix},
\qquad
(\mathbf K_n^{-1})_{ij}=\frac{\min(i,j)\,\bigl(n+1-\max(i,j)\bigr)}{n+1}.
$$

Every entry is nonzero. Physically this is right: heating the rod at one point warms *every* point, so each $u_i$ depends on every $f_j$. (The formula is the discrete version of the Green's function of $-d^2/dx^2$, $G(x,y)=\min(x,y)\bigl(1-\max(x,y)\bigr)$.) Multiplying $\mathbf K^{-1}\mathbf f$ costs $n^2$ operations, against about $5n$ for factoring $\mathbf K$ and solving, and storing $\mathbf K^{-1}$ needs $n^2$ numbers instead of about $3n$. **Band systems are solved, never inverted.**

## Ill-conditioning: when no algorithm can help

The tiny-pivot example of [[lu-factorization-and-row-exchanges]] failed because of a **bad algorithm**; exchanging rows fixed it. A different failure belongs to the problem itself. Consider

$$
\mathbf A=\begin{bmatrix}1&1\\1&1.001\end{bmatrix}.
$$

Its two columns are almost parallel: $\mathbf A$ is nearly singular. With $\mathbf b=(2,2)$ the solution is $\mathbf x=(2,0)$; with $\mathbf b=(2,2.001)$, a change in the fourth digit of one entry, the solution is $\mathbf x=(1,1)$. A tiny change in the data moved the answer completely. This happens in exact arithmetic, so no method can avoid it: the computed solution inherits whatever uncertainty the data has, amplified. Such a matrix is **ill-conditioned**. The amplification factor is measured by the **condition number** $\kappa(\mathbf A)$, about 4000 here ([[matrix-norms-and-condition-number]]); as a rule of thumb, about $\log_{10}\kappa$ significant digits are lost.

**The Hilbert matrix** is the classic example. Its entries are $H_{ij}=1/(i+j-1)$:

$$
\mathbf H_3=\begin{bmatrix}1&\tfrac12&\tfrac13\\\tfrac12&\tfrac13&\tfrac14\\\tfrac13&\tfrac14&\tfrac15\end{bmatrix},\qquad
\mathbf H_3^{-1}=\begin{bmatrix}9&-36&30\\-36&192&-180\\30&-180&180\end{bmatrix}.
$$

$H_{ij}=\int_0^1x^{i-1}x^{j-1}\,dx$ is the Gram matrix of the functions $1,x,x^2,\dots$ on $[0,1]$, and these functions look more and more alike as the power grows (all rise steeply near $x=1$). Solving $\mathbf H_n\mathbf x=\mathbf b$ with $\mathbf b$ chosen so that the exact answer is $\mathbf x=(1,\dots,1)$, in double precision with partial pivoting:

| $n$ | $\kappa(\mathbf H_n)$ | largest error in $\mathbf x$ |
|---:|---:|---:|
| 4 | $1.6\times10^{4}$ | $5\times10^{-14}$ |
| 8 | $1.5\times10^{10}$ | $1.3\times10^{-7}$ |
| 12 | $1.6\times10^{16}$ | $0.28$ |

At $n=12$ essentially no correct digit is left, although the algorithm is the best available. The same thing happens in quantum chemistry when a basis set contains functions that are nearly linear combinations of each other (diffuse functions on neighbouring atoms): the overlap matrix becomes ill-conditioned and must be treated by removing the near-dependencies ([[basis-orthogonalization]]).

**Summary of the distinction:**

| | cause | cure |
|---|---|---|
| **instability** | the algorithm (e.g. a tiny pivot) | a better algorithm (partial pivoting) |
| **ill-conditioning** | the problem (nearly dependent columns) | reformulate the problem; more precise data |

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Storing a band matrix as a full array and calling a dense solver.** Correct, but wasteful by a factor of order $n^2/w^2$.
    - **Inverting a sparse matrix.** The inverse is full; solve instead.
    - **Forgetting the boundary values.** Nonzero $u_0$ or $u_{n+1}$ must be moved to the right-hand side of the first or last equation.
    - **Confusing $h$ and $n$.** With $n$ interior points, $h=1/(n+1)$, not $1/n$.
    - **Blaming the algorithm for ill-conditioning.** If $\kappa(\mathbf A)\approx10^{16}$, double precision cannot give a meaningful answer, whatever the solver.
    - **Reading a small determinant as near-singularity.** $\det(0.1\,\mathbf I_{20})=10^{-20}$, yet that matrix is perfectly conditioned. The condition number, not the determinant, measures closeness to singularity.

## Where it leads

The pattern of this note, a differential operator replaced by a sparse matrix, is the basis of grid methods for the Schrödinger equation ([[grid-hamiltonians-finite-difference-and-dvr]]) and of the finite-difference formulas of [[finite-difference-derivatives]]. A different discretization, with trial functions instead of grid values, gives the finite element method, which leads to the same matrix $\mathbf K$ by a variational route ([[finite-element-method]]). The positive pivots of $\mathbf K$ are the first example of a positive definite matrix ([[positive-definite-matrices]]), and its eigenvalues $2-2\cos\bigl(k\pi/(n+1)\bigr)$ are worked out in the eigenvalue chapter. Condition numbers are made precise in [[matrix-norms-and-condition-number]].

## Check yourself

1. Find the pivots of $\mathbf K_4$, write $\mathbf K_4=\mathbf L\mathbf D\mathbf L^{\mathsf T}$, and compute $\det\mathbf K_4$.
2. Change the first entry of $\mathbf K_4$ from 2 to 1 (this corresponds to the boundary condition $u'(0)=0$). Find the pivots, $\mathbf L$, the determinant and the inverse.
3. Solve $-u''=6x$, $u(0)=u(1)=0$ exactly, then solve the discrete problem with $n=3$. Compare at the grid points and explain what you see.
4. How many operations does elimination need for a tridiagonal matrix with $n=10^6$? For a full one?
5. Why is $\mathbf H_3$ symmetric? Use $\mathbf H_3^{-1}$ to explain why small errors in $\mathbf b$ are amplified when solving $\mathbf H_3\mathbf x=\mathbf b$.
6. For $\mathbf A=\begin{bmatrix}1&1\\1&1.001\end{bmatrix}$, would partial pivoting change the computed answers in the example? Why not?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Pivots $2,\tfrac32,\tfrac43,\tfrac54$; $\mathbf L$ has $-\tfrac12,-\tfrac23,-\tfrac34$ below the diagonal and $\mathbf D=\mathrm{diag}(2,\tfrac32,\tfrac43,\tfrac54)$; $\det\mathbf K_4=5$.
2. Now $d_1=1$, $\ell_{21}=-1$, $d_2=2-1=1$, and every pivot is 1, every multiplier $-1$: $\mathbf L$ has $-1$ below the diagonal and $\mathbf D=\mathbf I$, $\det=1$. The inverse is $\begin{bmatrix}4&3&2&1\\3&3&2&1\\2&2&2&1\\1&1&1&1\end{bmatrix}$.
3. Integrating twice, $u=x-x^3$ (check: $-u''=6x$, $u(0)=u(1)=0$). With $h=\tfrac14$ the discrete solution is $(0.234375,\;0.375,\;0.328125)$, exactly $x-x^3$ at $x=0.25,0.5,0.75$. The second difference is exact for polynomials up to degree 3 (the error term contains $u''''=0$), so the exact values solve the discrete equations.
4. Tridiagonal: $2(n-1)=1\,999\,998$ for the factorization. Full: $(n^3-n)/3\approx3.3\times10^{17}$.
5. $H_{ij}=1/(i+j-1)$ depends only on $i+j$. Since $\mathbf x=\mathbf H_3^{-1}\mathbf b$, an error $\delta\mathbf b$ produces the error $\mathbf H_3^{-1}\delta\mathbf b$ in $\mathbf x$, and the entries of $\mathbf H_3^{-1}$ (up to 192) are large: an error of $10^{-3}$ in one component of $\mathbf b$ can change $\mathbf x$ by about $0.2$.
6. No. The first pivot (1) is already the largest in its column, so partial pivoting does nothing, and in any case the two exact solutions really are $(2,0)$ and $(1,1)$: the sensitivity is in the problem, not in the algorithm.

</details>

## Summary

- $-u''=f$ with second differences gives $\mathbf K\mathbf u=h^2\mathbf f$, $\mathbf K=\mathrm{tridiag}(-1,2,-1)$; the discretization error is $\tfrac{h^2}{12}u''''$, zero for cubics.
- Pivots of $\mathbf K_n$: $(j+1)/j$; multipliers $-j/(j+1)$; $\mathbf K=\mathbf L\mathbf D\mathbf L^{\mathsf T}$ with bidiagonal $\mathbf L$; $\det\mathbf K_n=n+1$.
- Elimination stays inside the band: about $w^2n$ operations, $2(n-1)$ for tridiagonal.
- $\mathbf K^{-1}$ is full (a discrete Green's function): solve, do not invert.
- Instability comes from the algorithm and is cured by pivoting; ill-conditioning comes from the problem and is measured by the condition number (Hilbert matrix: $\kappa\approx10^{16}$ at $n=12$).

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.7, pp. 66-71 (the boundary-value problem, forward, backward, centred and second differences, the tridiagonal matrix and its three properties, elimination on it, its pivots and $\mathbf L\mathbf D\mathbf L^{\mathsf T}$ factors, band matrices and the operation count $\tfrac13w(w-1)(3n-2w+1)$, the full inverse, roundoff error, the ill-conditioned versus the well-conditioned $2\times2$ example); Problems 1.7.7-1.7.9 and 7.2.21-7.2.23 (the Hilbert matrix). Exercises 1-2 follow Strang's Problems 1.7.1-1.7.2, and exercise 5 his Problem 1.7.8.

The Taylor-series error analysis, the induction for the pivots, the exact-for-cubics argument and the closed form of $\mathbf K_n^{-1}$ are written for this note; the $2\times2$ ill-conditioned matrix uses $1.001$ instead of Strang's $1.0001$, and the Hilbert-matrix table and the link to basis-set near-dependence are additions. Every number, including the operation counts (counted in code and compared with Strang's formula) and both figures, comes from `Claude outputs/part0_strang_batch2.py` (section C and "figures").
