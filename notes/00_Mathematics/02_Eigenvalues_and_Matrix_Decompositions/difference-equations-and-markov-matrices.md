---
id: difference-equations-and-markov-matrices
title: Difference equations, Fibonacci numbers and Markov matrices
summary: A difference equation u(k+1) = Au(k) is solved by u(k) = Aᵏu(0) = Σ cᵢλᵢᵏxᵢ, so the eigenvalues decide everything. All |λ| < 1 means stable, |λ| ≤ 1 neutral, any |λ| > 1 unstable. Fibonacci numbers come from the matrix [1 1; 1 0], whose eigenvalue φ = (1 + √5)/2 gives Fₖ = (φᵏ − ψᵏ)/√5. A Markov matrix has non-negative entries and columns summing to 1. It always has λ = 1, its steady state is that eigenvector, and every other component decays. A two-state isomerization model converges to the equilibrium ratio, with the gap shrinking like 0.7ᵏ. The Perron–Frobenius theorem and the series (I − A)⁻¹ = I + A + A² + … complete the picture.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, difference-equation, recurrence, fibonacci, golden-ratio, markov-matrix, steady-state, stability, perron-frobenius, chemical-equilibrium, strang]
prerequisites: [diagonalization-and-powers-of-a-matrix]
related: [eigenvalues-and-eigenvectors, linear-systems-of-odes-and-the-matrix-exponential, functions-of-matrices, bisection-and-inverse-iteration]
key: difference-solution
order: 30
date: 2026-12-11
---

## Introduction

Many processes move in steps: a population counted once a year, money compounded monthly, molecules that hop between two conformations in each time interval. If each step is linear, $\mathbf u_{k+1}=\mathbf A\mathbf u_k$, then after $k$ steps $\mathbf u_k=\mathbf A^k\mathbf u_0$, and [[diagonalization-and-powers-of-a-matrix]] already says how to compute $\mathbf A^k$. This note uses that to answer the practical questions: does the process settle, grow, or oscillate, and where does it end up?

**Why it matters in chemistry.** Discrete-time kinetic models (Markov state models of conformational dynamics), the convergence of iterative methods (SCF, Jacobi iteration), and the power method for the largest eigenvalue are all $\mathbf u_{k+1}=\mathbf A\mathbf u_k$. Whether an SCF iteration converges is a statement about eigenvalues being smaller than 1 in magnitude.

**The familiar picture.** Compound interest at 5 % multiplies by 1.05 each year and grows without bound; a drug cleared at 30 % per hour multiplies by 0.7 and decays to zero. With several coupled quantities, each eigenvector behaves like one of these simple accounts, with its own factor $\lambda$.

**How this note gets there.** It writes the general solution, classifies stability by $|\lambda|$, solves the Fibonacci recurrence, treats Markov matrices with a chemical example, states Perron–Frobenius, and ends with the geometric series $(\mathbf I-\mathbf A)^{-1}$.

## The solution $\mathbf u_k=\mathbf A^k\mathbf u_0$

If $\mathbf A$ has independent eigenvectors $\mathbf x_i$ with eigenvalues $\lambda_i$, expand the start as $\mathbf u_0=c_1\mathbf x_1+\dots+c_n\mathbf x_n$ ($\mathbf c=\mathbf S^{-1}\mathbf u_0$). Each component evolves on its own:

$$
\mathbf u_k=\mathbf A^k\mathbf u_0=c_1\lambda_1^k\mathbf x_1+c_2\lambda_2^k\mathbf x_2+\dots+c_n\lambda_n^k\mathbf x_n .
\label{difference-solution}
$$

**Stability.** The size of $\lambda_i^k$ is $|\lambda_i|^k$, so:

- **stable**, $\mathbf u_k\to\mathbf 0$ for every start: all $|\lambda_i|<1$;
- **neutrally stable**, bounded but not decaying: all $|\lambda_i|\le1$, some $|\lambda_i|=1$ (and enough eigenvectors);
- **unstable**, growing for some start: some $|\lambda_i|>1$.

For large $k$ the eigenvalue of largest magnitude dominates, and $\mathbf u_k$ lines up with its eigenvector (unless $\mathbf u_0$ has no component along it).

## Fibonacci numbers

$F_0=0$, $F_1=1$, $F_{k+2}=F_{k+1}+F_k$ gives $0,1,1,2,3,5,8,\dots$. One second-order recurrence becomes a first-order system for $\mathbf u_k=(F_{k+1},F_k)$:

$$
\mathbf u_{k+1}=\begin{bmatrix}1&1\\1&0\end{bmatrix}\mathbf u_k,\qquad\det\begin{bmatrix}1-\lambda&1\\1&-\lambda\end{bmatrix}=\lambda^2-\lambda-1=0,
$$

$$
\lambda_1=\varphi=\frac{1+\sqrt5}2\approx1.618,\qquad\lambda_2=\psi=\frac{1-\sqrt5}2\approx-0.618 .
$$

The eigenvectors are $(\lambda,1)$, and $\mathbf u_0=(1,0)=\frac1{\varphi-\psi}\bigl[(\varphi,1)-(\psi,1)\bigr]$ with $\varphi-\psi=\sqrt5$. Reading off the second component of $\mathbf u_k$:

$$
F_k=\frac{\varphi^k-\psi^k}{\sqrt5}\qquad(\text{Binet's formula}).
$$

Since $|\psi|<1$, the second term dies away: $F_k$ is the integer nearest $\varphi^k/\sqrt5$. So $F_{10}=55$ and $F_{100}=354\,224\,848\,179\,261\,915\,075$, which agrees with $\varphi^{100}/\sqrt5$ to all 21 digits. The ratio $F_{k+1}/F_k\to\varphi$ (already $1.6180339887$ at $k=20$). The Lucas numbers ($L_0=2$, $L_1=1$, same rule) are $L_k=\varphi^k+\psi^k$, for instance $L_{10}=123$.

## Markov matrices

A **Markov matrix** has non-negative entries and **each column adds to 1**. Entry $a_{ij}$ is the probability (or fraction) that moves from state $j$ to state $i$ in one step, so each column distributes all of state $j$ somewhere and nothing is lost: if the components of $\mathbf u_0$ add to 1, so do those of every $\mathbf u_k$.

**Every Markov matrix has $\lambda=1$.** Columns adding to 1 means $\mathbf A^{\mathsf T}(1,\dots,1)=(1,\dots,1)$, so 1 is an eigenvalue of $\mathbf A^{\mathsf T}$, hence of $\mathbf A$. No eigenvalue has $|\lambda|>1$. The eigenvector for $\lambda=1$, scaled to sum 1, is the **steady state** $\mathbf u_\infty$: $\mathbf A\mathbf u_\infty=\mathbf u_\infty$.

!!! example "An isomerization in steps"

    Molecules interconvert between forms A and B. In each time step, 10 % of A turns into B and 20 % of B turns into A:
    $$
    \begin{bmatrix}a_{k+1}\\b_{k+1}\end{bmatrix}=\begin{bmatrix}0.9&0.2\\0.1&0.8\end{bmatrix}\begin{bmatrix}a_k\\b_k\end{bmatrix}.
    $$
    Trace $1.7$, determinant $0.70$: eigenvalues $\lambda_1=1$ with $(2,1)$ and $\lambda_2=0.7$ with $(1,-1)$. Starting from pure A, $(1,0)=\tfrac13(2,1)+\tfrac13(1,-1)$, so
    $$
    \mathbf u_k=\tfrac13(2,1)+\tfrac13(0.7)^k(1,-1).
    $$
    The fractions approach the steady state $(\tfrac23,\tfrac13)$, and the departure from it shrinks by the factor $0.7$ per step: $\mathbf u_{10}=(0.6761,\,0.3239)$, $\mathbf u_{20}=(0.66693,\,0.33307)$. The equilibrium ratio $b_\infty/a_\infty=\tfrac12$ equals the ratio of the step probabilities $0.1/0.2$: in the steady state the flow A→B ($0.1\,a$) balances the flow B→A ($0.2\,b$), which is the equilibrium constant of the forward and backward rates.

![Fractions of A (blue circles) and B (orange squares) over 20 steps of the Markov chain, starting from pure A. Both approach the dashed steady-state values 2/3 and 1/3, with the gap shrinking by a factor 0.7 each step.](markov-convergence.png)

The second eigenvalue sets the **relaxation time**: the gap falls by $e$ after $k=1/|\ln0.7|\approx2.8$ steps. In a Markov state model of a protein or a reaction, the slow eigenvalues near 1 identify the slow conformational changes, and their eigenvectors show which states exchange.

**More states.** For the three-state matrix with columns $(0.8,0.1,0.1)$, $(0.1,0.8,0.1)$, $(0.1,0.2,0.7)$, the steady state is $(\tfrac13,\tfrac5{12},\tfrac14)\approx(0.333,0.417,0.250)$, and the other eigenvalues ($0.7$ and $0.6$) are below 1.

**Perron–Frobenius.** If all entries of $\mathbf A$ are positive (or some power of $\mathbf A$ is), its largest eigenvalue is real, positive and simple, every other $|\lambda|$ is strictly smaller, and its eigenvector can be chosen with all components positive. For a positive Markov matrix that eigenvalue is 1, so every starting distribution converges to the same unique steady state.

## Consumption matrices and $(\mathbf I-\mathbf A)^{-1}$

If every $|\lambda_i|<1$, the geometric series converges:

$$
(\mathbf I-\mathbf A)^{-1}=\mathbf I+\mathbf A+\mathbf A^2+\mathbf A^3+\cdots
$$

(multiply the right side by $\mathbf I-\mathbf A$: everything telescopes to $\mathbf I$). In Leontief's economic model, $\mathbf A$ is the consumption matrix (inputs needed per unit of output), and $(\mathbf I-\mathbf A)^{-1}$ is non-negative exactly when the production is "productive", $|\lambda_{\max}|<1$. For $\mathbf A=\begin{bmatrix}0.2&0.3\\0.4&0.1\end{bmatrix}$ ($\lambda=0.5,-0.2$), $(\mathbf I-\mathbf A)^{-1}=\tfrac1{0.6}\begin{bmatrix}0.9&0.3\\0.4&0.8\end{bmatrix}$, and 21 terms of the series reproduce it to $10^{-6}$. The same series, called the Neumann series, underlies the convergence of Jacobi-type iterations for $\mathbf A\mathbf x=\mathbf b$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Using rows instead of columns.** In $\mathbf u_{k+1}=\mathbf A\mathbf u_k$ the *columns* of a Markov matrix add to 1 (some books use row vectors and rows adding to 1).
    - **Judging stability by the entries.** It is the eigenvalues that decide; a matrix with small entries can still have $|\lambda|>1$ for large $n$.
    - **Forgetting that complex eigenvalues oscillate.** $|\lambda|$ sets growth or decay; the angle of $\lambda$ sets a rotation per step.
    - **Assuming every Markov chain has a unique steady state.** A chain that splits into separate pieces (reducible) has several.

## Where it leads

Continuous time replaces $\lambda^k$ by $e^{\lambda t}$ and the matrix power by the exponential ([[linear-systems-of-odes-and-the-matrix-exponential]], [[functions-of-matrices]]). The dominance of the largest eigenvalue is the power method for computing it; applied to $(\mathbf A-\sigma\mathbf I)^{-1}$ it becomes inverse iteration ([[bisection-and-inverse-iteration]]).

## Check yourself

1. Show that every third Fibonacci number ($F_0,F_3,F_6,\dots$) is even.
2. Find the Lucas number $L_{10}$ from $L_k=\varphi^k+\psi^k$ and check it with the recurrence $2,1,3,4,7,\dots$.
3. "Gibonacci" numbers satisfy $G_{k+2}=\tfrac12(G_{k+1}+G_k)$ with $G_0=0$, $G_1=1$. Find the eigenvalues and the limit of $G_k$.
4. For the isomerization example, how many steps until the fraction of A is within 1 % (0.01) of its final value, starting from pure A?
5. For which $\alpha$ is $v_{k+1}=\alpha(v_k+w_k)$, $w_{k+1}=\alpha(v_k+w_k)$ stable?
6. Show that if $\mathbf A$ is a Markov matrix, the components of $\mathbf A\mathbf x$ add to the same total as those of $\mathbf x$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Modulo 2 the sequence is $0,1,1,0,1,1,0,\dots$, repeating with period 3, so $F_{3j}$ is even.
2. $L_{10}=\varphi^{10}+\psi^{10}=123$; the recurrence gives $2,1,3,4,7,11,18,29,47,76,123$.
3. Matrix $\begin{bmatrix}\tfrac12&\tfrac12\\1&0\end{bmatrix}$, eigenvalues $1$ and $-\tfrac12$. The $\lambda=1$ component survives; the limit is $\tfrac23$ (the weighted average $\tfrac13G_0+\tfrac23G_1$ is invariant).
4. $a_k-\tfrac23=\tfrac13(0.7)^k<0.01$ needs $(0.7)^k<0.03$, so $k\ge10$ ($a_{10}-\tfrac23=0.0094$).
5. The matrix $\alpha\begin{bmatrix}1&1\\1&1\end{bmatrix}$ has eigenvalues $2\alpha$ and 0: stable for $|\alpha|<\tfrac12$.
6. $\sum_i(\mathbf A\mathbf x)_i=\sum_j\bigl(\sum_ia_{ij}\bigr)x_j=\sum_jx_j$.

</details>

## Summary

- $\mathbf u_k=\mathbf A^k\mathbf u_0=\sum c_i\lambda_i^k\mathbf x_i$: stable if all $|\lambda|<1$, unstable if any $|\lambda|>1$.
- Fibonacci: $\lambda=\varphi,\psi$, $F_k=(\varphi^k-\psi^k)/\sqrt5$.
- Markov: columns sum to 1, $\lambda=1$ always, steady state = its eigenvector; the second-largest $|\lambda|$ sets the relaxation rate.
- Perron–Frobenius: positive matrices have a unique largest positive eigenvalue with a positive eigenvector.
- $(\mathbf I-\mathbf A)^{-1}=\sum\mathbf A^k$ when all $|\lambda|<1$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.3, pp. 283-295 (difference equations and powers, Fibonacci numbers, Markov matrices and steady states, stability, the Perron–Frobenius theorem, consumption matrices and $(\mathbf I-\mathbf A)^{-1}$); Problems 5.3.1, 5.3.4, 5.3.7, 5.3.15 and 5.3.17 are the models for exercises 1, 3, 2, 6 and 5.

The isomerization model, the three-state chain and the consumption matrix are this note's own (illustrative numbers). All numbers come from `Claude outputs/part0_strang_ch2.py` (section C), which also draws the figure.
