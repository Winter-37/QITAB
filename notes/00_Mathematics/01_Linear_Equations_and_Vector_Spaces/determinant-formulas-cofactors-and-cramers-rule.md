---
id: determinant-formulas-cofactors-and-cramers-rule
title: Determinant formulas, cofactors and Cramer's rule
summary: Three formulas for det A. The pivot formula is ± the product of the pivots, and the pivots are ratios of leading principal minors. The big formula is a signed sum of n! products, one entry from each row and each column, with the sign of the permutation. Cofactor expansion along any row or column uses Cᵢⱼ = (−1)^(i+j) det Mᵢⱼ, and on a tridiagonal matrix it gives a recursion: det Kₙ = n + 1, and the Hückel polynomial of butadiene is x⁴ − 3x² + 1. Cofactors give A⁻¹ = Cᵀ/det A and Cramer's rule xⱼ = det Bⱼ/det A: exact formulas, but expensive. |det A| is the volume of a box, and the Jacobian determinant converts volume elements, r for polar and r² sin θ for spherical coordinates.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, determinant, big-formula, permutation, cofactor, laplace-expansion, adjugate, cramers-rule, volume, jacobian, leading-minors, huckel, strang]
prerequisites: [matrices-and-determinants]
related: [huckel-molecular-orbital-theory, band-matrices-and-the-second-difference-matrix, curvilinear-coordinates, integral-calculus, slater-determinants, symmetric-group-and-young-diagrams, positive-definite-matrices, eigenvalues-and-eigenvectors]
key: cofactor
order: 230
date: 2026-12-07
---

## Introduction

[[matrices-and-determinants]] defined the determinant by three rules and computed it by elimination, as $\pm$ the product of the pivots. That is how it should be computed. But a formula that shows how $\det\mathbf A$ depends on each entry $a_{ij}$ is worth having too. It explains why a determinant of orbitals is a sum over permutations, gives explicit expressions for $\mathbf A^{-1}$ and for the solution of $\mathbf A\mathbf x=\mathbf b$, and turns secular determinants of chain molecules into simple recursions.

**Why it matters in chemistry.** A Slater determinant written out is the big formula: a signed sum over all permutations of the electrons. The Hückel secular determinant of a conjugated chain is tridiagonal, and its cofactor expansion gives the orbital energies through a three-term recursion. The Jacobian $r^2\sin\theta$ in every atomic integral is a determinant.

**The familiar picture.** For a $2\times2$ matrix, $ad-bc$ has two terms: the product down the main diagonal minus the product down the other one. For $3\times3$, the schoolbook rule has six terms, three with $+$ and three with $-$. The general rule has $n!$ terms, one for each way of choosing one entry from every row and every column.

**How this note gets there.** It restates the pivot formula with leading minors, derives the big formula from the three rules, groups its terms into cofactors, applies cofactor recursion to tridiagonal matrices (including Hückel chains), builds $\mathbf A^{-1}$ and Cramer's rule from cofactors, and ends with volumes and Jacobians.

## Formula 1: pivots and leading minors

From $\mathbf P\mathbf A=\mathbf L\mathbf U$, $\det\mathbf A=\pm d_1d_2\cdots d_n$. When no row exchanges are needed, elimination on the upper-left $k\times k$ corner $\mathbf A_k$ is the start of elimination on $\mathbf A$, so $\det\mathbf A_k=d_1\cdots d_k$ and

$$
d_k=\frac{\det\mathbf A_k}{\det\mathbf A_{k-1}} .
$$

The numbers $\det\mathbf A_k$ are the **leading principal minors**. Elimination succeeds without row exchanges exactly when all of them are nonzero. For the second-difference matrix $\mathbf K_3$ ([[band-matrices-and-the-second-difference-matrix]]), the minors are $2,3,4$ and the pivots are $2,\tfrac32,\tfrac43$. All minors positive is one of the tests for a positive definite matrix ([[positive-definite-matrices]]).

## Formula 2: the big formula

Write each row as a combination of unit rows, $(a_{11},a_{12},a_{13})=a_{11}(1,0,0)+a_{12}(0,1,0)+a_{13}(0,0,1)$, and use linearity in every row (rule 3). The determinant splits into $n^n$ terms, each a product of one entry per row times the determinant of a matrix of unit rows. Most of these vanish: if two rows choose the same column, the unit-row matrix has two equal rows. What survives chooses **one entry from each row and each column**, i.e. a permutation $\sigma$ of the columns, and the unit-row matrix is a permutation matrix with $\det=\pm1$:

$$
\det\mathbf A=\sum_{\sigma}\operatorname{sgn}(\sigma)\,a_{1\sigma(1)}a_{2\sigma(2)}\cdots a_{n\sigma(n)} .
\label{big-formula}
$$

The sign $\operatorname{sgn}(\sigma)=\pm1$ is $+1$ if $\sigma$ is reached from $(1,2,\dots,n)$ by an even number of exchanges and $-1$ if odd. There are $n!$ terms.

For $n=3$, the six permutations of the columns and their signs are $(1,2,3)+$, $(2,3,1)+$, $(3,1,2)+$, $(1,3,2)-$, $(2,1,3)-$, $(3,2,1)-$:

$$
\det\mathbf A=a_{11}a_{22}a_{33}+a_{12}a_{23}a_{31}+a_{13}a_{21}a_{32}-a_{11}a_{23}a_{32}-a_{12}a_{21}a_{33}-a_{13}a_{22}a_{31}.
$$

!!! example "Six terms for a $3\times3$ matrix"

    $\mathbf A=\begin{bmatrix}2&1&1\\4&3&3\\8&7&9\end{bmatrix}$: the six terms are $54+24+28-42-36-24=4$, matching the product of pivots $2\cdot1\cdot2$.

**Slater determinants.** With $\phi_j(x_i)$ in row $i$, column $j$, the big formula is the familiar antisymmetrised product $\sum_\sigma\operatorname{sgn}(\sigma)\,\phi_{\sigma(1)}(x_1)\cdots\phi_{\sigma(n)}(x_n)$: every assignment of orbitals to electrons, with the sign of the permutation ([[slater-determinants]]; permutations and their parity are studied in [[symmetric-group-and-young-diagrams]]).

## Formula 3: cofactor expansion

Group the terms of the big formula by the entry they take from row 1. The terms containing $a_{1j}$ have the form $a_{1j}C_{1j}$, where $C_{1j}$ collects the remaining choices from rows $2,\dots,n$ and columns other than $j$. Those form the determinant of the **minor** $\mathbf M_{1j}$ (delete row 1 and column $j$), with a sign. In general:

$$
\det\mathbf A=a_{i1}C_{i1}+a_{i2}C_{i2}+\dots+a_{in}C_{in},\qquad C_{ij}=(-1)^{i+j}\det\mathbf M_{ij},
\label{cofactor}
$$

for any row $i$, and the same down any column (transpose rule). The signs form a checkerboard starting with $+$ in the top left. $C_{ij}$ is the **cofactor** of $a_{ij}$.

!!! example "Cofactors of the $3\times3$ example"

    For the same $\mathbf A$, the matrix of cofactors is
    $$
    \mathbf C=\begin{bmatrix}6&-12&4\\-2&10&-6\\0&-2&2\end{bmatrix}.
    $$
    For instance $C_{12}=-\det\begin{bmatrix}4&3\\8&9\end{bmatrix}=-(36-24)=-12$. Along row 1: $2\cdot6+1\cdot(-12)+1\cdot4=4$. Down column 1: $2\cdot6+4\cdot(-2)+8\cdot0=4$. Row 1 times the cofactors of row 2: $2(-2)+1\cdot10+1(-6)=0$. That is the expansion of a matrix whose rows 1 and 2 are equal.

Expansion is efficient when a row or column has many zeros. It is not an efficient general method: it reproduces all $n!$ terms.

**Tridiagonal matrices and recursions.** Expanding $\mathbf K_n$ (2 on the diagonal, $-1$ beside it) along row 1 gives $\det\mathbf K_n=2\det\mathbf K_{n-1}-\det\mathbf K_{n-2}$. With $\det\mathbf K_1=2$ and $\det\mathbf K_2=3$, this gives $\det\mathbf K_n=n+1$ (checked for $n=1,\dots,6$).

!!! example "Hückel chains by recursion"

    For a chain of $n$ carbon atoms, dividing the secular determinant $\det(\mathbf H-E\mathbf I)$ by $\beta^n$ gives a tridiagonal determinant $D_n(x)$, with $x=(\alpha-E)/\beta$ on the diagonal and 1 beside it. Cofactor expansion along the first row gives
    $$
    D_n=x\,D_{n-1}-D_{n-2},\qquad D_1=x,\ D_2=x^2-1 .
    $$
    So $D_3=x^3-2x$ (allyl: $x=0,\pm\sqrt2$) and $D_4=x^4-3x^2+1$ (butadiene). The roots of the butadiene polynomial are $x=\pm\tfrac{1+\sqrt5}2=\pm1.618$ and $\pm\tfrac{\sqrt5-1}2=\pm0.618$. Since $E=\alpha-x\beta$ and $\beta<0$, the orbital energies are $\alpha\pm1.618\beta$ and $\alpha\pm0.618\beta$ ([[huckel-molecular-orbital-theory]]).

## The inverse from cofactors

Collect the cofactors in $\mathbf C$. Then

$$
\mathbf A\,\mathbf C^{\mathsf T}=(\det\mathbf A)\,\mathbf I,\qquad\mathbf A^{-1}=\frac{\mathbf C^{\mathsf T}}{\det\mathbf A}.
\label{inverse-cofactors}
$$

Row $i$ of $\mathbf A$ times column $i$ of $\mathbf C^{\mathsf T}$ (the cofactors of row $i$) is the cofactor expansion, $\det\mathbf A$. Row $i$ times the cofactors of a different row $k$ is the expansion of a matrix in which row $k$ has been replaced by row $i$: two equal rows, so zero. $\mathbf C^{\mathsf T}$ is called the **adjugate** of $\mathbf A$. For $2\times2$ this gives $\mathbf A^{-1}=\frac1{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$.

For the example,

$$
\mathbf C^{\mathsf T}=\begin{bmatrix}6&-2&0\\-12&10&-2\\4&-6&2\end{bmatrix},\qquad
\mathbf A^{-1}=\frac14\mathbf C^{\mathsf T}=\begin{bmatrix}\tfrac32&-\tfrac12&0\\-3&\tfrac52&-\tfrac12\\1&-\tfrac32&\tfrac12\end{bmatrix}.
$$

The formula shows that every entry of $\mathbf A^{-1}$ is a polynomial in the entries of $\mathbf A$ divided by $\det\mathbf A$, which is why $\mathbf A^{-1}$ blows up as $\det\mathbf A\to0$.

## Cramer's rule

Solve $\mathbf A\mathbf x=\mathbf b$ with $\det\mathbf A\ne0$. Let $\mathbf B_j$ be $\mathbf A$ with column $j$ replaced by $\mathbf b$. Then

$$
x_j=\frac{\det\mathbf B_j}{\det\mathbf A}.
\label{cramer}
$$

**Proof.** Replace column $j$ of the identity by $\mathbf x$. That matrix has determinant $x_j$ (expand along row $j$, or note it is triangular after reordering). Multiplying it by $\mathbf A$ gives exactly $\mathbf B_j$, since its column $j$ becomes $\mathbf A\mathbf x=\mathbf b$ and the other columns stay columns of $\mathbf A$. The product rule gives $\det\mathbf A\cdot x_j=\det\mathbf B_j$.

!!! example "Cramer's rule for a $3\times3$ system"

    $$
    \begin{bmatrix}2&1&1\\1&3&2\\1&0&0\end{bmatrix}\mathbf x=\begin{bmatrix}4\\5\\6\end{bmatrix}:\quad
    \det\mathbf A=-1,\quad\det\mathbf B_1=-6,\ \det\mathbf B_2=-15,\ \det\mathbf B_3=23,
    $$
    so $\mathbf x=(6,15,-23)$. Check the first equation: $12+15-23=4$. For $2\times2$, $3x_1+x_2=5$, $2x_1+4x_2=10$ gives $x_1=\frac{20-10}{10}=1$, $x_2=\frac{30-10}{10}=2$.

Cramer's rule needs $n+1$ determinants of size $n$, far more work than one elimination, so it is a theoretical tool. It shows that the solution depends smoothly on $\mathbf b$ and $\mathbf A$ while $\det\mathbf A\ne0$, and for $2\times2$ and $3\times3$ symbolic problems it gives closed forms.

**Cost of the formulas.**

| $n$ | terms in the big formula, $n!$ | elimination, about $n^3/3$ |
|---|---|---|
| 3 | 6 | 9 |
| 5 | 120 | 42 |
| 10 | $3.6\times10^6$ | 333 |
| 20 | $2.4\times10^{18}$ | 2 667 |

## Volumes and Jacobians

$|\det\mathbf A|$ is the volume of the box whose edges are the rows of $\mathbf A$ ([[matrices-and-determinants]]). For the edges $(1,0,0)$, $(1,2,0)$, $(1,1,3)$ the matrix is triangular and the volume is $1\cdot2\cdot3=6$. A triangle with vertices $(0,0)$, $(2,2)$, $(-1,3)$ has half the area of the parallelogram on its two edges: $\tfrac12|2\cdot3-2\cdot(-1)|=4$.

![The box (parallelepiped) with edges (1, 0, 0), (1, 2, 0) and (1, 1, 3) drawn from the origin. Its volume is the absolute value of the determinant of the matrix with these rows, 1 · 2 · 3 = 6.](determinant-volume-box.png)

**Jacobians.** A change of variables $(u,v,w)\mapsto(x,y,z)$ maps a small box $du\,dv\,dw$ to a small parallelepiped. Its edges are the columns of the matrix of partial derivatives, so its volume is $|J|\,du\,dv\,dw$ with $J=\det\bigl(\partial(x,y,z)/\partial(u,v,w)\bigr)$:

$$
\text{polar: }\det\begin{bmatrix}\cos\theta&-r\sin\theta\\\sin\theta&r\cos\theta\end{bmatrix}=r,\qquad
\text{spherical: }\det\frac{\partial(x,y,z)}{\partial(r,\theta,\phi)}=r^2\sin\theta ,
$$

which is why $dV=r^2\sin\theta\,dr\,d\theta\,d\phi$ appears in every atomic integral ([[curvilinear-coordinates]], [[integral-calculus]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Forgetting the checkerboard sign** $(-1)^{i+j}$ of a cofactor.
    - **Forgetting the transpose in $\mathbf A^{-1}=\mathbf C^{\mathsf T}/\det\mathbf A$.** The cofactors of row $i$ go into column $i$ of the inverse.
    - **Extending the "diagonal rule" (Sarrus) beyond $3\times3$.** For $4\times4$ there are 24 terms, not 8.
    - **Using Cramer's rule or the big formula for large systems.** Use elimination.
    - **Dropping the absolute value of a Jacobian.** Volumes are $|J|$; the sign of $J$ only records orientation.

## Where it leads

The characteristic polynomial $\det(\mathbf A-\lambda\mathbf I)$, expanded by these formulas, gives eigenvalues, with trace and determinant as the sum and product of the eigenvalues ([[eigenvalues-and-eigenvectors]]). Leading minors return as a test for positive definiteness ([[positive-definite-matrices]]). Matrix elements between Slater determinants are evaluated with the permutation structure of the big formula ([[slater-determinants]]).

## Check yourself

1. Find the determinant, all nine cofactors and the inverse of $\begin{bmatrix}1&2&3\\0&4&5\\0&0&6\end{bmatrix}$.
2. Use the cofactor formula to invert $\mathbf K_3=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$.
3. Solve $2x+5y=1$, $x+4y=2$ by Cramer's rule.
4. In a $5\times5$ determinant, does the product $a_{15}a_{24}a_{33}a_{42}a_{51}$ (the reverse diagonal) come with $+$ or $-$? And for $4\times4$?
5. Derive $D_3=x^3-2x$ for the allyl chain by expanding along the first row, and find the Hückel energies.
6. Find the area of the parallelogram with edges $(3,1)$ and $(1,2)$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\det=1\cdot4\cdot6=24$. Cofactors: $\begin{bmatrix}24&0&0\\-12&6&0\\-2&-5&4\end{bmatrix}$. Inverse $=\mathbf C^{\mathsf T}/24=\begin{bmatrix}1&-\tfrac12&-\tfrac1{12}\\0&\tfrac14&-\tfrac5{24}\\0&0&\tfrac16\end{bmatrix}$.
2. $\det\mathbf K_3=4$ and $\mathbf K_3^{-1}=\tfrac14\begin{bmatrix}3&2&1\\2&4&2\\1&2&3\end{bmatrix}$.
3. $\det\mathbf A=8-5=3$; $x=\frac{4-10}3=-2$, $y=\frac{4-1}3=1$.
4. The reverse order $(5,4,3,2,1)$ needs two exchanges (1↔5, 2↔4): even, so $+$. For $4\times4$, $(4,3,2,1)$ also needs two exchanges: $+$.
5. $D_3=x\begin{vmatrix}x&1\\1&x\end{vmatrix}-1\cdot\begin{vmatrix}1&1\\0&x\end{vmatrix}=x(x^2-1)-x=x^3-2x$. Roots $x=0,\pm\sqrt2$: $E=\alpha$ and $\alpha\pm\sqrt2\beta$.
6. $|3\cdot2-1\cdot1|=5$.

</details>

## Summary

- Pivot formula: $\det\mathbf A=\pm d_1\cdots d_n$; $d_k=\det\mathbf A_k/\det\mathbf A_{k-1}$.
- Big formula: $\det\mathbf A=\sum_\sigma\operatorname{sgn}(\sigma)\prod_ia_{i\sigma(i)}$, $n!$ terms.
- Cofactors: $\det\mathbf A=\sum_ja_{ij}C_{ij}$, $C_{ij}=(-1)^{i+j}\det\mathbf M_{ij}$; tridiagonal matrices give three-term recursions.
- $\mathbf A^{-1}=\mathbf C^{\mathsf T}/\det\mathbf A$; Cramer: $x_j=\det\mathbf B_j/\det\mathbf A$; both exact, neither efficient.
- $|\det|$ = volume; Jacobians $r$ (polar) and $r^2\sin\theta$ (spherical).

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 4.3, pp. 236-246 (the pivot formula, the big formula from linearity and permutations, cofactor expansion, tridiagonal recursions), and Sec. 4.4, pp. 247-257 (the inverse from cofactors, Cramer's rule and its proof, volumes of boxes and the Jacobian, the formula for pivots from leading minors); Problems 4.3.10, 4.4.1, 4.4.2 and 4.4.13 are the models for exercises 4, 1, 2 and 3.

The examples, the Hückel-chain recursion and the cost table are this note's own. All numbers come from `Claude outputs/part0_strang_batch6.py` (section B), which also draws the figure.
