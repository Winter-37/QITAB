---
id: eigenvalues-and-eigenvectors
title: Eigenvalues and eigenvectors
summary: An eigenvector of a square matrix A is a nonzero x with Ax = λx; A only stretches it, by the eigenvalue λ. The eigenvalues are the roots of the characteristic equation det(A − λI) = 0, and each eigenvector solves (A − λI)x = 0. The sum of the eigenvalues is the trace and their product is the determinant. Triangular matrices show their eigenvalues on the diagonal. A projection has eigenvalues 1 and 0, a reflection 1 and −1, and a rotation the complex pair e^{±iθ}. Shifts, powers and inverses move eigenvalues predictably (λ + c, λᵏ, 1/λ), but sums and products of matrices do not. Some matrices are defective, with too few eigenvectors.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, eigenvalues, eigenvectors, characteristic-polynomial, trace, determinant, complex-eigenvalues, defective-matrix, strang]
prerequisites: [matrices-and-determinants, four-fundamental-subspaces, linear-transformations]
related: [diagonalization-and-powers-of-a-matrix, matrix-eigenvalue-problem, difference-equations-and-markov-matrices, similarity-and-the-jordan-form, huckel-molecular-orbital-theory, complex-numbers, determinant-formulas-cofactors-and-cramers-rule]
key: char-eq
order: 10
date: 2026-12-11
---

## Introduction

Chapter 1 solved $\mathbf A\mathbf x=\mathbf b$, a problem that is the same at every moment. Many problems instead evolve: a population changes from year to year, a vibration oscillates in time, an electron state develops under its Hamiltonian. Each step multiplies by the same matrix, and the question becomes what **repeated multiplication** by $\mathbf A$ does. The answer is controlled by a few special directions.

**The problem.** For most vectors $\mathbf x$, the vector $\mathbf A\mathbf x$ points in a new direction. For a few, it does not: $\mathbf A\mathbf x$ is a multiple of $\mathbf x$. Along those directions, applying $\mathbf A$ a hundred times just multiplies by the same number a hundred times. Find those directions, and the behaviour of $\mathbf A$ is understood.

**Why it matters in chemistry.** The energy levels of a molecule are the eigenvalues of its Hamiltonian matrix and the states are its eigenvectors ([[matrix-eigenvalue-problem]]). The normal modes of a vibrating molecule, the rates of a kinetic scheme, and the orbital energies of Hückel theory are eigenvalue problems too.

**The familiar picture.** Push a door: it turns about its hinges, and the hinge line itself does not move, a direction left unchanged. Stretch a sheet of rubber along one axis: arrows along that axis and across it keep their directions and change only their lengths.

**The result.** $\mathbf x\ne\mathbf 0$ is an **eigenvector** with **eigenvalue** $\lambda$ when $\mathbf A\mathbf x=\lambda\mathbf x$. The eigenvalues are the roots of $\det(\mathbf A-\lambda\mathbf I)=0$; their sum is the trace and their product the determinant.

**How this note gets there.** It finds the eigenvalues of a $2\times2$ matrix by hand, states the general procedure, works through projections, reflections and rotations (complex eigenvalues), proves the trace and determinant rules, lists what happens to eigenvalues under shifts, powers and inverses, and shows the defective case.

## The equation $\mathbf A\mathbf x=\lambda\mathbf x$

Rewrite $\mathbf A\mathbf x=\lambda\mathbf x$ as

$$
(\mathbf A-\lambda\mathbf I)\,\mathbf x=\mathbf 0 .
$$

A nonzero solution $\mathbf x$ exists exactly when $\mathbf A-\lambda\mathbf I$ is singular ([[four-fundamental-subspaces]]), i.e. when its determinant is zero ([[matrices-and-determinants]]):

$$
\det(\mathbf A-\lambda\mathbf I)=0 .
\label{char-eq}
$$

This is the **characteristic equation**. For an $n\times n$ matrix, $\det(\mathbf A-\lambda\mathbf I)$ is a polynomial of degree $n$ in $\lambda$, so there are $n$ eigenvalues counted with multiplicity (some possibly complex or repeated). The procedure:

1. compute $\det(\mathbf A-\lambda\mathbf I)$;
2. find its $n$ roots, the eigenvalues;
3. for each $\lambda$, solve $(\mathbf A-\lambda\mathbf I)\mathbf x=\mathbf 0$: the eigenvectors are the nullspace of $\mathbf A-\lambda\mathbf I$ (any nonzero multiple of an eigenvector is again one).

!!! example "A $2\times2$ matrix by hand"

    $$
    \mathbf A=\begin{bmatrix}4&1\\2&3\end{bmatrix},\qquad
    \det(\mathbf A-\lambda\mathbf I)=\begin{vmatrix}4-\lambda&1\\2&3-\lambda\end{vmatrix}=\lambda^2-7\lambda+10=(\lambda-5)(\lambda-2).
    $$
    $\lambda_1=5$: $\mathbf A-5\mathbf I=\begin{bmatrix}-1&1\\2&-2\end{bmatrix}$, nullspace spanned by $\mathbf x_1=(1,1)$. Check: $\mathbf A(1,1)=(5,5)$.

    $\lambda_2=2$: $\mathbf A-2\mathbf I=\begin{bmatrix}2&1\\2&1\end{bmatrix}$, nullspace spanned by $\mathbf x_2=(1,-2)$. Check: $\mathbf A(1,-2)=(2,-4)$.

    Other vectors change direction: $\mathbf A(1,0)=(4,2)$.

![The matrix A = [4 1; 2 3] applied to 24 unit vectors: each grey arrow goes from a point x on the unit circle to Ax. Only along the line through (1, 1) (blue, stretched by 5) and the line through (1, −2) (red, stretched by 2) do x and Ax point the same way.](eigenvectors-of-a-2x2.png)

For a $2\times2$ matrix $\begin{bmatrix}a&b\\c&d\end{bmatrix}$ the characteristic polynomial is always

$$
\lambda^2-(a+d)\lambda+(ad-bc)=\lambda^2-(\operatorname{tr}\mathbf A)\lambda+\det\mathbf A .
$$

## Trace and determinant

In general, $\det(\mathbf A-\lambda\mathbf I)=(\lambda_1-\lambda)(\lambda_2-\lambda)\cdots(\lambda_n-\lambda)$. Setting $\lambda=0$ gives

$$
\lambda_1\lambda_2\cdots\lambda_n=\det\mathbf A .
$$

The coefficient of $(-\lambda)^{n-1}$ is $\lambda_1+\dots+\lambda_n$ on the right. On the left, only the product of the diagonal entries $(a_{11}-\lambda)\cdots(a_{nn}-\lambda)$ contributes to that power (every other term of the big formula misses at least two diagonal entries, [[determinant-formulas-cofactors-and-cramers-rule]]), giving $a_{11}+\dots+a_{nn}$:

$$
\lambda_1+\lambda_2+\dots+\lambda_n=\operatorname{tr}\mathbf A .
$$

For the example, $5+2=7=4+3$ and $5\cdot2=10=12-2$. These two checks catch most arithmetic slips. A zero eigenvalue means $\det\mathbf A=0$: **$\mathbf A$ is singular exactly when 0 is an eigenvalue**, and the eigenvectors for $\lambda=0$ form the nullspace.

**Triangular matrices.** For a triangular $\mathbf A$, $\mathbf A-\lambda\mathbf I$ is triangular too, and its determinant is the product of its diagonal entries $(a_{ii}-\lambda)$. **The eigenvalues are the diagonal entries.** For $\begin{bmatrix}1&4&5\\0&\tfrac34&6\\0&0&\tfrac12\end{bmatrix}$ they are $1,\tfrac34,\tfrac12$. (Elimination does *not* preserve eigenvalues, so the pivots of a general matrix are not its eigenvalues.)

!!! example "A $3\times3$ example: the second-difference matrix"

    $\mathbf K_3=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$ has $\det(\mathbf K_3-\lambda\mathbf I)=-\lambda^3+6\lambda^2-10\lambda+4$, with roots
    $$
    \lambda=2-\sqrt2,\ 2,\ 2+\sqrt2,\qquad\mathbf x=(1,\sqrt2,1),\ (1,0,-1),\ (1,-\sqrt2,1).
    $$
    Trace check: $6$. Determinant check: $(4-2)\cdot2=4$. The eigenvectors are samples of $\sin$ curves with one, two and three half-waves, the discrete versions of the particle-in-a-box states ([[band-matrices-and-the-second-difference-matrix]]).

## Projections, reflections and rotations

The geometric transformations of [[linear-transformations]] show the possibilities.

- **Projection** onto the line $y=x$, $\mathbf P=\tfrac12\begin{bmatrix}1&1\\1&1\end{bmatrix}$: vectors on the line are kept, $\lambda=1$ for $(1,1)$; vectors across it are killed, $\lambda=0$ for $(1,-1)$.
- **Reflection** in the same line, $\begin{bmatrix}0&1\\1&0\end{bmatrix}$: $\lambda=1$ for $(1,1)$ and $\lambda=-1$ for $(1,-1)$, which is reversed.
- **Rotation** by $90^\circ$, $\mathbf Q=\begin{bmatrix}0&-1\\1&0\end{bmatrix}$: no real vector keeps its direction. The characteristic equation $\lambda^2+1=0$ gives $\lambda=\pm i$, with complex eigenvectors $(1,-i)$ for $i$ and $(1,i)$ for $-i$. A rotation by $\theta$ has $\lambda=e^{\pm i\theta}=\cos\theta\pm i\sin\theta$.

Complex eigenvalues are therefore normal, even for real matrices. For real matrices they come in conjugate pairs ([[complex-numbers]]). The eigenvalues of a rotation have $|\lambda|=1$: lengths are unchanged.

## What happens to eigenvalues

If $\mathbf A\mathbf x=\lambda\mathbf x$, then the same $\mathbf x$ is an eigenvector of

- $\mathbf A+c\mathbf I$, with eigenvalue $\lambda+c$ (a **shift**);
- $\mathbf A^2$, with $\lambda^2$, and $\mathbf A^k$ with $\lambda^k$ (apply $\mathbf A$ again: $\mathbf A^2\mathbf x=\lambda\mathbf A\mathbf x=\lambda^2\mathbf x$);
- $\mathbf A^{-1}$, with $1/\lambda$ (multiply $\mathbf A\mathbf x=\lambda\mathbf x$ by $\mathbf A^{-1}/\lambda$);
- $c\mathbf A$, with $c\lambda$.

For the example, $\mathbf A+3\mathbf I$ has eigenvalues $8,5$; $\mathbf A^2$ has $25,4$; $\mathbf A^{-1}$ has $\tfrac15,\tfrac12$. Also $\mathbf A^{\mathsf T}$ has the same eigenvalues as $\mathbf A$ (same determinant of $\mathbf A-\lambda\mathbf I$), but generally different eigenvectors.

**Not for sums and products.** The eigenvalues of $\mathbf A+\mathbf B$ and $\mathbf A\mathbf B$ are generally *not* sums or products of eigenvalues, because $\mathbf A$ and $\mathbf B$ usually have different eigenvectors. With $\mathbf A=\begin{bmatrix}1&0\\1&0\end{bmatrix}$ (eigenvalues 1, 0) and $\mathbf B=\begin{bmatrix}0&1\\0&0\end{bmatrix}$ (0, 0), $\mathbf A\mathbf B=\begin{bmatrix}0&1\\0&1\end{bmatrix}$ has eigenvalues 1, 0 (not $0\cdot0$), and $\mathbf A+\mathbf B$ has $\tfrac12(1\pm\sqrt5)$. When $\mathbf A$ and $\mathbf B$ share all eigenvectors (they commute, [[diagonalization-and-powers-of-a-matrix]]), the simple rules do hold.

## Too few eigenvectors

$\mathbf A=\begin{bmatrix}3&1\\0&3\end{bmatrix}$ has the double eigenvalue $\lambda=3$, but $\mathbf A-3\mathbf I=\begin{bmatrix}0&1\\0&0\end{bmatrix}$ has rank 1, so its nullspace is only the line through $(1,0)$. There is **one** independent eigenvector instead of two. Such matrices are called **defective**; they cannot be diagonalized, and the best that can be done is the Jordan form ([[similarity-and-the-jordan-form]]). A repeated eigenvalue does not *always* mean too few eigenvectors: $3\mathbf I$ has every vector as an eigenvector.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Taking the pivots as eigenvalues.** Elimination changes eigenvalues; only for triangular matrices are they on the diagonal.
    - **Accepting $\mathbf x=\mathbf 0$.** Eigenvectors are nonzero by definition (zero satisfies $\mathbf A\mathbf 0=\lambda\mathbf 0$ for every $\lambda$).
    - **Adding eigenvalues of $\mathbf A$ and $\mathbf B$ to get those of $\mathbf A+\mathbf B$.** Only valid when they share eigenvectors.
    - **Expecting real eigenvalues for every real matrix.** Rotations give complex ones.
    - **Assuming $n$ independent eigenvectors.** Defective matrices have fewer.
    - **Forgetting the trace and determinant checks.** They take seconds.

## Where it leads

With $n$ independent eigenvectors, $\mathbf A$ is diagonalized and its powers are easy ([[diagonalization-and-powers-of-a-matrix]]), which solves difference equations and Markov chains ([[difference-equations-and-markov-matrices]]). For Hermitian matrices, the case of quantum mechanics, the eigenvalues are real and the eigenvectors orthonormal ([[matrix-eigenvalue-problem]]). The Hückel energies of [[huckel-molecular-orbital-theory]] are eigenvalues of the adjacency matrix.

## Check yourself

1. Find the eigenvalues and eigenvectors of $\begin{bmatrix}1&2\\2&4\end{bmatrix}$. Why is one eigenvalue zero?
2. Find the eigenvalues of the $3\times3$ matrix of all ones, and of the $4\times4$ matrix of all ones minus $\mathbf I$.
3. Choose the second row of $\begin{bmatrix}0&1\\ \ast&\ast\end{bmatrix}$ so that the eigenvalues are 4 and 7.
4. Show that a rotation by $\theta$ has eigenvalues $\cos\theta\pm i\sin\theta$.
5. If $\mathbf A$ has eigenvalues $1,2,4$, what are the eigenvalues of $\mathbf A^2$, $\mathbf A^{-1}$ and $\mathbf A+\mathbf I$? What are $\operatorname{tr}\mathbf A^2$ and $\det\mathbf A^{-1}$?
6. A Markov matrix has non-negative entries and columns adding to 1. Show that $\lambda=1$ is always an eigenvalue. (Hint: look at $\mathbf A^{\mathsf T}(1,\dots,1)$.)

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Trace 5, determinant 0: $\lambda=0$ with $(-2,1)$ and $\lambda=5$ with $(1,2)$. The matrix is singular (rank 1), so 0 is an eigenvalue.
2. Ones $3\times3$: rank 1 gives $\lambda=0,0$ and the trace gives the third, $3$. Ones $4\times4$ minus $\mathbf I$: eigenvalues $4-1=3$ and $0-1=-1$ (three times); $\det=-3$.
3. Trace 11 and determinant 28: $\begin{bmatrix}0&1\\-28&11\end{bmatrix}$.
4. $\det\begin{bmatrix}\cos\theta-\lambda&-\sin\theta\\\sin\theta&\cos\theta-\lambda\end{bmatrix}=\lambda^2-2\lambda\cos\theta+1=0$, so $\lambda=\cos\theta\pm\sqrt{\cos^2\theta-1}=\cos\theta\pm i\sin\theta$.
5. $\mathbf A^2$: $1,4,16$; $\mathbf A^{-1}$: $1,\tfrac12,\tfrac14$; $\mathbf A+\mathbf I$: $2,3,5$. $\operatorname{tr}\mathbf A^2=21$, $\det\mathbf A^{-1}=\tfrac18$.
6. Column sums 1 mean $\mathbf A^{\mathsf T}(1,\dots,1)=(1,\dots,1)$, so 1 is an eigenvalue of $\mathbf A^{\mathsf T}$, hence of $\mathbf A$.

</details>

## Summary

- $\mathbf A\mathbf x=\lambda\mathbf x$, $\mathbf x\ne\mathbf 0$; eigenvalues from $\det(\mathbf A-\lambda\mathbf I)=0$, eigenvectors from $N(\mathbf A-\lambda\mathbf I)$.
- $\sum\lambda_i=\operatorname{tr}\mathbf A$, $\prod\lambda_i=\det\mathbf A$; singular $\iff\lambda=0$ occurs.
- Triangular: eigenvalues on the diagonal. Projection: 1, 0. Reflection: 1, −1. Rotation: $e^{\pm i\theta}$.
- $\mathbf A+c\mathbf I$, $\mathbf A^k$, $\mathbf A^{-1}$ keep the eigenvectors and move the eigenvalues to $\lambda+c$, $\lambda^k$, $1/\lambda$; sums and products of different matrices do not.
- Defective matrices have fewer than $n$ independent eigenvectors.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.1, pp. 260-272 (the eigenvalue equation, the characteristic polynomial and the three-step procedure, trace and determinant, triangular matrices, projections, reflections and rotations, complex eigenvalues, eigenvalues of $\mathbf A+\mathbf B$ and $\mathbf A\mathbf B$); Problems 5.1.14, 5.1.16, 5.1.26, 5.1.30 and 5.1.32 are the models for exercises 2-4 and 6.

The examples, figure and the particle-in-a-box remark are this note's own. All numbers come from `Claude outputs/part0_strang_ch2.py` (section A), which also draws the figure.
