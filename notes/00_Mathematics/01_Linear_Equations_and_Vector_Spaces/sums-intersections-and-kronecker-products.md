---
id: sums-intersections-and-kronecker-products
title: Sums, intersections and Kronecker products of spaces
summary: The intersection V ∩ W of two subspaces is a subspace; the union is not, and its replacement is the sum V + W of all v + w. With bases of V and W in the columns of A and B, dim(V + W) = rank [A B], and V ∩ W corresponds to the nullspace of [A B], which proves dim(V + W) + dim(V ∩ W) = dim V + dim W. A direct sum (V ∩ W = {0}) splits every vector uniquely. The Cartesian product (dimension n + q) goes with block matrices; the tensor product (dimension nq) is spanned by products v ⊗ w, which are rank-one matrices vwᵀ. The Kronecker product A ⊗ B (blocks a_ij B) represents A and B acting on the two factors. It obeys (A⊗B)(C⊗D) = AC⊗BD, so its inverse is A⁻¹⊗B⁻¹. It builds the 2D Laplacian K⊗I + I⊗K, multi-qubit states and operators, and spin-orbital spaces.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, subspace, intersection, sum-of-subspaces, direct-sum, dimension-formula, cartesian-product, tensor-product, kronecker-product, block-matrix, vec, laplacian, qubits, strang]
prerequisites: [linear-independence-basis-and-dimension, four-fundamental-subspaces, matrix-multiplication-and-matrix-algebra]
related: [tensor-products-and-partial-trace, band-matrices-and-the-second-difference-matrix, multi-qubit-states-and-bell-states, qubit-ordering-conventions, spin-orbitals-and-antisymmetry, schmidt-decomposition-and-purification, direct-products-and-selection-rules, matrix-and-tensor-identities, eigenvalues-and-eigenvectors]
key: dimension-formula
order: 140
date: 2026-12-07
---

## Introduction

Up to now each subspace was studied on its own. Real problems often combine two: the states allowed by one condition and those allowed by another (their **intersection**), the space reached by two sets of vectors together (their **sum**), or a system made of two parts, such as two electrons, two qubits, or the $x$ and $y$ directions of a grid (a **product** of spaces).

**Why it matters.** The last of these is the mathematical home of composite quantum systems. Two qubits live in a 4-dimensional space built from two 2-dimensional ones; a spin-orbital is a spatial orbital combined with a spin function; a two-dimensional grid Hamiltonian is built from one-dimensional ones. The tool that builds all of them is the **Kronecker product** of matrices, and the fact that an entangled state is *not* a single product is the first sign that the product space is larger than the two factors side by side.

**The familiar picture.** In ordinary space, two planes through the origin meet in a line (their intersection) and together reach all of space (their sum): $2+2=3+1$. A chessboard is a product: 8 files times 8 ranks gives 64 squares, not $8+8=16$.

**How this note gets there.** It treats intersections and sums and proves the dimension formula, defines direct sums, compares the Cartesian product (dimensions add) with the tensor product (dimensions multiply), defines the Kronecker product with its algebra, and applies it to the two-dimensional Laplacian and to qubits.

## Intersection

**If $V$ and $W$ are subspaces of the same space, so is $V\cap W$**, the set of vectors in both. If $\mathbf x$ and $\mathbf y$ are in both, so are $\mathbf x+\mathbf y$ and $c\mathbf x$, because each of $V$ and $W$ is closed under these operations.

- Two different planes through the origin in $\mathbb R^3$ meet in a line.
- Upper triangular $\cap$ lower triangular matrices = diagonal matrices.
- **Intersection of nullspaces.** $\mathbf x$ is in $N(\mathbf A)\cap N(\mathbf B)$ when $\mathbf A\mathbf x=\mathbf 0$ and $\mathbf B\mathbf x=\mathbf 0$, i.e. when $\mathbf x$ is in the nullspace of the stacked matrix $\begin{bmatrix}\mathbf A\\\mathbf B\end{bmatrix}$. For $\mathbf A=[1\ 1\ 1]$ and $\mathbf B=[1\ {-1}\ 0]$, the intersection of the two planes is the line through $(1,1,-2)$.

## Sum

**The union is not a subspace.** The $x$ axis together with the $y$ axis contains $(1,0)$ and $(0,1)$ but not their sum $(1,1)$. The right way to combine two subspaces is:

**Definition.** The **sum** $V+W$ is the set of all $\mathbf v+\mathbf w$ with $\mathbf v\in V$, $\mathbf w\in W$. It is the smallest subspace containing both.

- The $x$ axis + the line $y=x$ = the whole plane: $(5,3)=(2,0)+(3,3)$.
- Upper triangular + lower triangular = all square matrices (in many ways, since the diagonal can be split freely).
- **Sum of column spaces.** If the columns of $\mathbf A$ span $V$ and the columns of $\mathbf B$ span $W$, then $V+W=C\bigl([\mathbf A\ \mathbf B]\bigr)$ and $\dim(V+W)=\operatorname{rank}[\mathbf A\ \mathbf B]$.

## The dimension formula

$$
\dim(V+W)+\dim(V\cap W)=\dim V+\dim W .
\label{dimension-formula}
$$

**Proof.** Put a basis of $V$ ($k$ vectors) in the columns of $\mathbf A$ and a basis of $W$ ($\ell$ vectors) in the columns of $\mathbf B$. The matrix $[\mathbf A\ \mathbf B]$ has $k+\ell$ columns, so

$$
\operatorname{rank}[\mathbf A\ \mathbf B]+\dim N\bigl([\mathbf A\ \mathbf B]\bigr)=k+\ell .
$$

The rank is $\dim(V+W)$. It remains to show that the nullspace has the dimension of $V\cap W$. A null vector $(\mathbf x_1,\mathbf x_2)$ satisfies $\mathbf A\mathbf x_1=-\mathbf B\mathbf x_2$: the vector $\mathbf y=\mathbf A\mathbf x_1$ is in $V$ and in $W$. Conversely every $\mathbf y$ in $V\cap W$ is $\mathbf A\mathbf x_1=\mathbf B\mathbf x_2'$ for some $\mathbf x_1,\mathbf x_2'$, giving the null vector $(\mathbf x_1,-\mathbf x_2')$. Different null vectors give different $\mathbf y$: if $\mathbf A\mathbf x_1=\mathbf 0$ then $\mathbf x_1=\mathbf 0$ (the columns of $\mathbf A$ are independent), and then $\mathbf B\mathbf x_2=\mathbf 0$ forces $\mathbf x_2=\mathbf 0$. So the correspondence is one-to-one and linear, and the dimensions agree. $\square$

!!! example "Two planes in $\mathbb R^3$"

    $V$: the plane $z=x+y$, spanned by $(1,0,1)$, $(0,1,1)$. $W$: the plane $x=y$, spanned by $(1,1,0)$, $(0,0,1)$.
    $$
    [\mathbf A\ \mathbf B]=\begin{bmatrix}1&0&1&0\\0&1&1&0\\1&1&0&1\end{bmatrix}
    $$
    has rank 3, so $V+W=\mathbb R^3$. Its nullspace is spanned by $(-1,-1,1,2)$: $\mathbf A(-1,-1)=(-1,-1,-2)=-\mathbf B(1,2)$. So $V\cap W$ is the line through $(1,1,2)$ (check: $2=1+1$ and $1=1$). Dimension formula: $3+1=2+2$.

**Direct sum.** When $V\cap W=\{\mathbf 0\}$, the sum is called a **direct sum**, $V\oplus W$, and every vector in it splits **uniquely** as $\mathbf v+\mathbf w$: if $\mathbf v+\mathbf w=\mathbf v'+\mathbf w'$, then $\mathbf v-\mathbf v'=\mathbf w'-\mathbf w$ lies in both spaces, hence is $\mathbf 0$. Then $\dim(V\oplus W)=\dim V+\dim W$. Example: the row space and the nullspace of any $m\times n$ matrix, $r+(n-r)=n$ ([[orthogonal-subspaces-and-complements]] shows that they are even perpendicular).

## Cartesian product and tensor product

Two ways to build a new space from $V$ (dimension $n$) and $W$ (dimension $q$):

**Cartesian product $V\times W$: dimensions add.** Its vectors are pairs $(\mathbf v,\mathbf w)$, added and scaled one component at a time. $\mathbb R^2\times\mathbb R^3$ is just $\mathbb R^5$ with the first two and last three components grouped. Matrices on it are **block matrices** $\begin{bmatrix}\mathbf A&\mathbf B\\\mathbf C&\mathbf D\end{bmatrix}$ ([[matrix-multiplication-and-matrix-algebra]]). Dimension $n+q$.

**Tensor product $V\otimes W$: dimensions multiply.** It is spanned by products $\mathbf v\otimes\mathbf w$. For column vectors, $\mathbf v\otimes\mathbf w$ can be pictured as the rank-one matrix $\mathbf v\mathbf w^{\mathsf T}$, or as the long vector obtained by stacking its rows, i.e. by stacking $v_1\mathbf w,\ v_2\mathbf w,\dots$:

$$
(1,2)\otimes(3,-1,2):\qquad
\mathbf v\mathbf w^{\mathsf T}=\begin{bmatrix}3&-1&2\\6&-2&4\end{bmatrix}
\quad\longleftrightarrow\quad
(3,-1,2,\ 6,-2,4).
$$

If $\mathbf v_i$ is a basis of $V$ and $\mathbf w_j$ a basis of $W$, the $nq$ products $\mathbf v_i\otimes\mathbf w_j$ are a basis of $V\otimes W$: for $\mathbb R^2\otimes\mathbb R^3$, the six $2\times3$ matrices with a single 1. Dimension $nq$.

**Not every vector is a product.** Products correspond to **rank-one** matrices ([[four-fundamental-subspaces]]). The vector $(1,0,0,1)$ of $\mathbb R^2\otimes\mathbb R^2$ is the matrix $\begin{bmatrix}1&0\\0&1\end{bmatrix}$ of rank 2, so it is a sum of two products, $\mathbf e_1\otimes\mathbf e_1+\mathbf e_2\otimes\mathbf e_2$, and no single product equals it. In quantum mechanics such a state is **entangled** (normalised, it is a Bell state: [[multi-qubit-states-and-bell-states]]); the rank of this matrix is the Schmidt rank ([[schmidt-decomposition-and-purification]]).

## The Kronecker product of matrices

If $\mathbf A$ ($m\times n$) acts on $V$ and $\mathbf B$ ($p\times q$) acts on $W$, the natural action on products is $\mathbf v\otimes\mathbf w\mapsto\mathbf A\mathbf v\otimes\mathbf B\mathbf w$. Its matrix is the **Kronecker product**, the $mp\times nq$ block matrix

$$
\mathbf A\otimes\mathbf B=\begin{bmatrix}a_{11}\mathbf B&a_{12}\mathbf B&\cdots&a_{1n}\mathbf B\\\vdots&&&\vdots\\a_{m1}\mathbf B&a_{m2}\mathbf B&\cdots&a_{mn}\mathbf B\end{bmatrix}.
$$

!!! example "Order matters"

    $$
    \mathbf A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\ \mathbf B=\begin{bmatrix}0&1\\1&0\end{bmatrix}:\quad
    \mathbf A\otimes\mathbf B=\begin{bmatrix}0&1&0&2\\1&0&2&0\\0&3&0&4\\3&0&4&0\end{bmatrix},\quad
    \mathbf B\otimes\mathbf A=\begin{bmatrix}0&0&1&2\\0&0&3&4\\1&2&0&0\\3&4&0&0\end{bmatrix}.
    $$
    Same entries, different arrangement: $\mathbf A\otimes\mathbf B\ne\mathbf B\otimes\mathbf A$ (they differ by reordering rows and columns).

**The rules.** Checking the action on products $\mathbf v\otimes\mathbf w$ (which span the space) gives

$$
(\mathbf A\otimes\mathbf B)(\mathbf C\otimes\mathbf D)=\mathbf A\mathbf C\otimes\mathbf B\mathbf D,
\label{mixed-product}
$$

since both sides send $\mathbf v\otimes\mathbf w$ to $\mathbf A\mathbf C\mathbf v\otimes\mathbf B\mathbf D\mathbf w$. Consequences (for square, invertible factors where needed):

- $(\mathbf A\otimes\mathbf B)^{-1}=\mathbf A^{-1}\otimes\mathbf B^{-1}$ (apply Eq. [[#mixed-product]] with $\mathbf C=\mathbf A^{-1}$, $\mathbf D=\mathbf B^{-1}$);
- $(\mathbf A\otimes\mathbf B)^{\mathsf T}=\mathbf A^{\mathsf T}\otimes\mathbf B^{\mathsf T}$, and the same with $^\dagger$;
- $\operatorname{tr}(\mathbf A\otimes\mathbf B)=\operatorname{tr}\mathbf A\,\operatorname{tr}\mathbf B$ (the diagonal blocks are $a_{ii}\mathbf B$);
- $\det(\mathbf A\otimes\mathbf B)=(\det\mathbf A)^q(\det\mathbf B)^n$ for $\mathbf A$ $n\times n$ and $\mathbf B$ $q\times q$. In the example, $(-2)^2(-1)^2=4$.

**Matrix equations as vector equations.** Stacking the columns of $\mathbf X$ into one long vector $\operatorname{vec}\mathbf X$ turns the matrix equation $\mathbf A\mathbf X\mathbf B=\mathbf C$ into an ordinary linear system:

$$
\operatorname{vec}(\mathbf A\mathbf X\mathbf B)=(\mathbf B^{\mathsf T}\otimes\mathbf A)\operatorname{vec}\mathbf X .
$$

(With row stacking instead, it becomes $(\mathbf A\otimes\mathbf B^{\mathsf T})$; the ordering convention must be stated. More identities: [[matrix-and-tensor-identities]].)

## Application: the two-dimensional Laplacian

On a line of 3 grid points, $-u''$ becomes the second-difference matrix $\mathbf K=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$ ([[band-matrices-and-the-second-difference-matrix]]). On a $3\times3$ grid, number the unknown $u_{ij}$ as position $3(i-1)+j$. Then $\mathbf K\otimes\mathbf I$ takes second differences in $i$ (across blocks) and $\mathbf I\otimes\mathbf K$ in $j$ (within each block), and $-u_{xx}-u_{yy}$ becomes

$$
\mathbf K_{2D}=\mathbf K\otimes\mathbf I+\mathbf I\otimes\mathbf K=\begin{bmatrix}\mathbf K+2\mathbf I&-\mathbf I&\mathbf 0\\-\mathbf I&\mathbf K+2\mathbf I&-\mathbf I\\\mathbf 0&-\mathbf I&\mathbf K+2\mathbf I\end{bmatrix}.
\label{laplacian-2d}
$$

Its middle row (the centre point of the grid) is $(0,-1,0,-1,4,-1,0,-1,0)$: the familiar five-point stencil, 4 at the point and $-1$ at its four neighbours. The figure shows the same construction on a $4\times4$ grid.

![Nonzero patterns of three 16 by 16 matrices for a 4 by 4 grid. K⊗I has three diagonals at distance 0 and ±4 (couplings between blocks). I⊗K is block diagonal with tridiagonal blocks (couplings inside each block). Their sum has five diagonals: the five-point Laplacian.](kronecker-laplacian-pattern.png)

The eigenvalues of $\mathbf K\otimes\mathbf I+\mathbf I\otimes\mathbf K$ are all sums $\lambda_i+\lambda_j$ of eigenvalues of $\mathbf K$, and those of $\mathbf A\otimes\mathbf B$ all products $\lambda_i(\mathbf A)\lambda_j(\mathbf B)$ (both follow from Eq. [[#mixed-product]] once eigenvectors are available: [[eigenvalues-and-eigenvectors]]). For the $3\times3$ grid the smallest is $2(2-\sqrt2)\approx1.172$ and the largest $2(2+\sqrt2)\approx6.828$.

## Application: qubits and spin-orbitals

**Two qubits.** One qubit has basis $|0\rangle=(1,0)$, $|1\rangle=(0,1)$. Two qubits live in $\mathbb C^2\otimes\mathbb C^2=\mathbb C^4$ with basis $|00\rangle,|01\rangle,|10\rangle,|11\rangle$; for example $|0\rangle\otimes|1\rangle=(0,1,0,0)$. Operators on one qubit become Kronecker products:

$$
\mathbf Z\otimes\mathbf Z=\operatorname{diag}(1,-1,-1,1),\qquad
\mathbf X\otimes\mathbf I=\begin{bmatrix}0&0&1&0\\0&0&0&1\\1&0&0&0\\0&1&0&0\end{bmatrix}\ (\text{flips the first qubit}).
$$

Which qubit is written first is a convention, and software packages differ ([[qubit-ordering-conventions]]). The quantum-mechanical tensor product, with partial traces, is in [[tensor-products-and-partial-trace]].

**Spin-orbitals.** A spin-orbital is a spatial orbital times a spin function; the one-electron space is (spatial, dimension $K$) $\otimes$ (spin, dimension 2), so $K$ spatial orbitals give $2K$ spin-orbitals ([[spin-orbitals-and-antisymmetry]]). Two electrons live in the tensor product of two one-electron spaces, dimension $(2K)^2$, before antisymmetry selects a subspace of it.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Using the union for "both spaces together".** The union is not a subspace; use the sum.
    - **Adding dimensions for a sum that overlaps.** $\dim(V+W)=\dim V+\dim W$ only for a direct sum.
    - **Confusing $\times$ and $\otimes$.** Dimensions add for $\times$ and multiply for $\otimes$. Two qubits happen to give 4 either way ($2+2=2\cdot2$), but three qubits need $2\cdot2\cdot2=8$ dimensions, not 6.
    - **Assuming every vector of $V\otimes W$ is a product.** Products are only the rank-one elements.
    - **Swapping the factors.** $\mathbf A\otimes\mathbf B\ne\mathbf B\otimes\mathbf A$; keep one ordering convention throughout.

## Where it leads

Orthogonal complements, the most important direct sums, are [[orthogonal-subspaces-and-complements]]. The tensor product of Hilbert spaces, partial traces and reduced density matrices are [[tensor-products-and-partial-trace]]; the direct product of group representations and selection rules use the same Kronecker structure ([[direct-products-and-selection-rules]]).

## Check yourself

1. $S$ and $T$ are subspaces of $\mathbb R^{13}$ with $\dim S=7$ and $\dim T=8$. What are the largest and smallest possible dimensions of $S\cap T$ and of $S+T$?
2. Find the intersection and the sum of the $xy$ plane and the $yz$ plane in $\mathbb R^3$, and check the dimension formula.
3. $V$ is spanned by $(1,1,0,0)$, $(0,1,1,0)$ and $W$ by $(0,0,1,1)$, $(1,0,0,1)$. Find $\dim(V+W)$ and a basis of $V\cap W$.
4. Check the dimension formula for $V$ = upper triangular and $W$ = lower triangular $3\times3$ matrices.
5. Compute $(1,-1)\otimes(2,1)$. Is $(1,0,0,1)$ of the form $\mathbf v\otimes\mathbf w$? Is $(2,1,-2,-1)$?
6. With $\mathbf F=\begin{bmatrix}1&1\\1&-1\end{bmatrix}$, write the $4\times4$ matrix $\mathbf F\otimes\mathbf F$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $S\cap T$: at most 7 (when $S\subset T$), at least $7+8-13=2$ (when $S+T=\mathbb R^{13}$). $S+T$: at least 8, at most 13.
2. Intersection: the $y$ axis. Sum: all of $\mathbb R^3$. $3+1=2+2$.
3. $[\mathbf A\ \mathbf B]$ has rank 3, so $\dim(V+W)=3$ and $\dim(V\cap W)=2+2-3=1$. The null vector $(-1,1,-1,1)$ gives $-(1,1,0,0)+(0,1,1,0)=(-1,0,1,0)$, which also equals $-(1,0,0,1)+(0,0,1,1)$. Basis: $(1,0,-1,0)$.
4. $\dim V=\dim W=6$, $V\cap W$ = diagonal (3), $V+W$ = all (9): $9+3=6+6$.
5. $(1,-1)\otimes(2,1)=(2,1,-2,-1)$, a product by construction (its matrix $\begin{bmatrix}2&1\\-2&-1\end{bmatrix}$ has rank 1). $(1,0,0,1)$ has the rank-2 matrix $\mathbf I$, so it is not a product.
6. $\mathbf F\otimes\mathbf F=\begin{bmatrix}\mathbf F&\mathbf F\\\mathbf F&-\mathbf F\end{bmatrix}=\begin{bmatrix}1&1&1&1\\1&-1&1&-1\\1&1&-1&-1\\1&-1&-1&1\end{bmatrix}$.

</details>

## Summary

- $V\cap W$ and $V+W$ are subspaces; $V\cup W$ generally is not.
- $\dim(V+W)=\operatorname{rank}[\mathbf A\ \mathbf B]$; $V\cap W\leftrightarrow N([\mathbf A\ \mathbf B])$; $\dim(V+W)+\dim(V\cap W)=\dim V+\dim W$.
- Direct sum ($V\cap W=\{\mathbf 0\}$): unique splitting, dimensions add.
- Cartesian product: dimensions add, block matrices. Tensor product: dimensions multiply; products $\mathbf v\otimes\mathbf w$ are the rank-one elements.
- Kronecker product: blocks $a_{ij}\mathbf B$; $(\mathbf A\otimes\mathbf B)(\mathbf C\otimes\mathbf D)=\mathbf A\mathbf C\otimes\mathbf B\mathbf D$; 2D Laplacian $\mathbf K\otimes\mathbf I+\mathbf I\otimes\mathbf K$; multi-qubit operators.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Appendix A, pp. 459-465 (intersection, sum and the dimension formula through the nullspace of $[\mathbf A\ \mathbf B]$, Cartesian and tensor products, the Kronecker product, the two-dimensional Laplacian $\mathbf K\otimes\mathbf I+\mathbf I\otimes\mathbf K$, eigenvalues and determinant of Kronecker products); Problems A.1, A.2, A.3, A.7 and A.11 are the models for exercises 1-6.

The two-plane and $\mathbb R^4$ examples (exercise 3 uses different vectors from Strang's A.7), the vec identity, the entanglement remark and the qubit and spin-orbital applications are additions. All numbers come from `Claude outputs/part0_strang_batch4.py` (section C), which also draws the figure.
