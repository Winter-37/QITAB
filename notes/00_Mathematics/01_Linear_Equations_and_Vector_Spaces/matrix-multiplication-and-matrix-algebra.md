---
id: matrix-multiplication-and-matrix-algebra
title: Matrix multiplication and the rules of matrix algebra
summary: A matrix times a vector, Ax, can be computed by rows (each entry is a row of A dotted with x) or by columns (Ax is the combination of the columns of A with coefficients x_j). The product AB is defined so that (AB)x = A(Bx); it has four equivalent descriptions (entries, columns, rows, and a sum of column-times-row pieces) and exists only when the inner sizes match. Matrix multiplication is associative and distributive but not commutative, and AB = 0 does not force A or B to be zero. Each elimination step is multiplication by an elimination matrix E_ij, a row exchange is multiplication by a permutation matrix, and products can be computed block by block.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, matrix-multiplication, matrix-vector-product, associativity, noncommutativity, identity-matrix, elimination-matrix, permutation-matrix, block-matrix, outer-product, triangular-matrix, strang]
prerequisites: [gaussian-elimination, vectors-dot-products-and-lengths]
related: [lu-factorization-and-row-exchanges, inverses-and-transposes, matrices-and-determinants, tensor-products-and-partial-trace, tiled-matrix-multiplication, matrix-and-tensor-identities, linear-transformations]
key: entry
order: 40
date: 2026-12-07
---

## Introduction

In the last two notes, a system of equations was written as $\mathbf A\mathbf x=\mathbf b$, and elimination was carried out on rows of numbers. This note makes the notation into algebra: it defines exactly how a matrix multiplies a vector and how two matrices multiply each other, and it lists the rules these products obey. Every later topic, from the LU factorization to the eigenvalue problem, the Hartree–Fock equations $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ and the transformation of integrals to a new orbital basis, is written in this language.

**The familiar picture.** A matrix is a rectangular table of numbers, like a spreadsheet. Matrices of the same shape add entry by entry. Multiplication is the surprising operation: it is *not* entry by entry, and the order matters, $\mathbf A\mathbf B\ne\mathbf B\mathbf A$ in general.

**Why multiplication is defined the way it is.** The definition is forced by two requirements. First, $\mathbf A\mathbf x$ must reproduce the left-hand sides of the equations, which fixes the matrix–vector product: it is either a stack of row-times-vector dot products (the row picture) or a combination of the columns of $\mathbf A$ (the column picture). Second, applying $\mathbf B$ and then $\mathbf A$ to a vector must be the same as applying the single matrix $\mathbf A\mathbf B$: $(\mathbf A\mathbf B)\mathbf x=\mathbf A(\mathbf B\mathbf x)$. This second requirement fixes the matrix–matrix product completely, and it is also why the order cannot be swapped: doing $\mathbf B$ then $\mathbf A$ is a different process from doing $\mathbf A$ then $\mathbf B$.

**The payoff.** Each step of Gaussian elimination becomes a multiplication by a simple **elimination matrix**, and the whole of elimination becomes one product. That is the step to the factorization $\mathbf A=\mathbf L\mathbf U$ in the next note.

**How this note gets there.** It defines matrices, their sum and the matrix–vector product two ways, then the matrix product four ways, with one $2\times2$ example done in every way. It lists the laws of matrix algebra with proofs and counterexamples, writes elimination and row exchanges as matrix products, introduces block multiplication and special shapes of matrices, and ends with common mistakes, exercises and a summary.

## Matrices, addition and scalar multiples

An $m\times n$ **matrix** is a rectangular array of numbers with $m$ rows and $n$ columns. Its entry in row $i$ and column $j$ is written $a_{ij}$ (or $A_{ij}$, or $(\mathbf A)_{ij}$). A vector with $n$ components is an $n\times1$ matrix, a single column. A matrix with $m=n$ is **square**.

Matrices of the **same shape** are added entry by entry, and a number multiplies every entry:

$$
\begin{bmatrix}1&2\\3&4\end{bmatrix}+\begin{bmatrix}0&1\\1&-1\end{bmatrix}=\begin{bmatrix}1&3\\4&3\end{bmatrix},
\qquad
3\begin{bmatrix}1&2\\3&4\end{bmatrix}=\begin{bmatrix}3&6\\9&12\end{bmatrix}.
$$

These follow the same rules as vector addition ([[vectors-dot-products-and-lengths]]). The **zero matrix** $\mathbf 0$ has every entry 0.

## Matrix times vector: by rows and by columns

Let $\mathbf A$ be $m\times n$ and $\mathbf x$ a vector with $n$ components. The product $\mathbf A\mathbf x$ is a vector with $m$ components, defined so that $\mathbf A\mathbf x=\mathbf b$ is the system of equations. There are two ways to compute it.

**By rows.** Entry $i$ of $\mathbf A\mathbf x$ is the dot product of row $i$ of $\mathbf A$ with $\mathbf x$:

$$
(\mathbf A\mathbf x)_i=a_{i1}x_1+a_{i2}x_2+\dots+a_{in}x_n=\sum_{j=1}^{n}a_{ij}x_j .
\label{ax}
$$

**By columns.** $\mathbf A\mathbf x$ is the linear combination of the columns of $\mathbf A$ whose coefficients are the components of $\mathbf x$:

$$
\mathbf A\mathbf x=x_1(\text{column }1)+x_2(\text{column }2)+\dots+x_n(\text{column }n).
\label{axcol}
$$

!!! example "Both ways, by hand"

    $$
    \mathbf A=\begin{bmatrix}2&1&0\\1&3&1\\0&1&2\end{bmatrix},\qquad \mathbf x=\begin{bmatrix}1\\-1\\2\end{bmatrix}.
    $$

    *By rows:* $(2)(1)+(1)(-1)+(0)(2)=1$; $\;(1)(1)+(3)(-1)+(1)(2)=0$; $\;(0)(1)+(1)(-1)+(2)(2)=3$. So $\mathbf A\mathbf x=(1,0,3)$.

    *By columns:*
    $$
    1\begin{bmatrix}2\\1\\0\end{bmatrix}-1\begin{bmatrix}1\\3\\1\end{bmatrix}+2\begin{bmatrix}0\\1\\2\end{bmatrix}=\begin{bmatrix}2-1+0\\1-3+2\\0-1+4\end{bmatrix}=\begin{bmatrix}1\\0\\3\end{bmatrix}.
    $$

    The nine multiplications are the same; they are just added in a different order.

The row way is the row picture of [[geometry-of-linear-equations]], and the column way is the column picture. The column way carries the key idea: **every $\mathbf A\mathbf x$ is a combination of the columns of $\mathbf A$**, so $\mathbf A\mathbf x=\mathbf b$ can be solved exactly when $\mathbf b$ is such a combination.

**Sizes.** The number of columns of $\mathbf A$ must equal the number of components of $\mathbf x$. An $m\times n$ matrix turns $n$-component vectors into $m$-component vectors.

**The identity matrix.** The $n\times n$ matrix $\mathbf I$ (also written $\mathbf 1$) with 1s on the main diagonal and 0s elsewhere satisfies $\mathbf I\mathbf x=\mathbf x$ for every $\mathbf x$: its columns are the standard unit vectors $\mathbf e_1,\dots,\mathbf e_n$, and $x_1\mathbf e_1+\dots+x_n\mathbf e_n=\mathbf x$. Its entries are the **Kronecker delta**, $\delta_{ij}=1$ if $i=j$ and 0 otherwise.

## Matrix times matrix

**The defining requirement.** If $\mathbf B$ acts on $\mathbf x$ first and $\mathbf A$ acts on the result, the combined effect should be a single matrix, called $\mathbf A\mathbf B$:

$$
(\mathbf A\mathbf B)\mathbf x=\mathbf A(\mathbf B\mathbf x)\quad\text{for every }\mathbf x .
$$

Take $\mathbf x=\mathbf e_j$, the $j$-th standard unit vector. Then $\mathbf B\mathbf e_j$ is column $j$ of $\mathbf B$ (call it $\mathbf b_j$), and $(\mathbf A\mathbf B)\mathbf e_j$ is column $j$ of $\mathbf A\mathbf B$. So the requirement forces:

$$
\text{column } j \text{ of } \mathbf A\mathbf B=\mathbf A\,(\text{column } j\text{ of }\mathbf B),\qquad \mathbf A\mathbf B=\mathbf A\begin{bmatrix}\mathbf b_1&\cdots&\mathbf b_p\end{bmatrix}=\begin{bmatrix}\mathbf A\mathbf b_1&\cdots&\mathbf A\mathbf b_p\end{bmatrix}.
$$

**Sizes.** $\mathbf A$ ($m\times n$) can multiply $\mathbf B$ only if $\mathbf B$ has $n$ rows; with $\mathbf B$ of size $n\times p$ the product is $m\times p$:

$$
(m\times n)\,(n\times p)=(m\times p).
$$

The inner sizes must match and disappear; the outer sizes give the shape of the result.

**Four ways to see the same product.** Each of the following follows from the column rule above together with the two ways of computing $\mathbf A\mathbf x$.

1. **Entry by entry.** The $(i,j)$ entry is row $i$ of $\mathbf A$ dotted with column $j$ of $\mathbf B$:
   $$
   (\mathbf A\mathbf B)_{ij}=\sum_{k=1}^{n}a_{ik}b_{kj}.
   \label{entry}
   $$
2. **Column by column.** Column $j$ of $\mathbf A\mathbf B$ is $\mathbf A$ times column $j$ of $\mathbf B$: a combination of the **columns of $\mathbf A$**.
3. **Row by row.** Row $i$ of $\mathbf A\mathbf B$ is (row $i$ of $\mathbf A$) times $\mathbf B$: a combination of the **rows of $\mathbf B$**, with coefficients from row $i$ of $\mathbf A$.
4. **Columns times rows.** $\mathbf A\mathbf B$ is the sum of $n$ matrices, each a column of $\mathbf A$ times the matching row of $\mathbf B$:
   $$
   \mathbf A\mathbf B=\sum_{k=1}^{n}(\text{column }k\text{ of }\mathbf A)(\text{row }k\text{ of }\mathbf B).
   \label{outer}
   $$
   A column ($m\times1$) times a row ($1\times p$) is a full $m\times p$ matrix whose $(i,j)$ entry is $a_{ik}b_{kj}$, called an **outer product**. Adding over $k$ gives Eq. [[#entry]] again.

!!! example "One product, four ways"

    $$
    \mathbf A=\begin{bmatrix}1&2\\3&4\end{bmatrix},\qquad \mathbf B=\begin{bmatrix}0&1\\1&-1\end{bmatrix}.
    $$

    1. *Entries:* $(1)(0)+(2)(1)=2$; $\;(1)(1)+(2)(-1)=-1$; $\;(3)(0)+(4)(1)=4$; $\;(3)(1)+(4)(-1)=-1$. So $\mathbf A\mathbf B=\begin{bmatrix}2&-1\\4&-1\end{bmatrix}$.
    2. *Columns:* column 1 of $\mathbf A\mathbf B$ is $0\,(1,3)+1\,(2,4)=(2,4)$; column 2 is $1\,(1,3)-1\,(2,4)=(-1,-1)$.
    3. *Rows:* row 1 of $\mathbf A\mathbf B$ is $1\,(0,1)+2\,(1,-1)=(2,-1)$; row 2 is $3\,(0,1)+4\,(1,-1)=(4,-1)$.
    4. *Columns times rows:*
    $$
    \begin{bmatrix}1\\3\end{bmatrix}\begin{bmatrix}0&1\end{bmatrix}+\begin{bmatrix}2\\4\end{bmatrix}\begin{bmatrix}1&-1\end{bmatrix}
    =\begin{bmatrix}0&1\\0&3\end{bmatrix}+\begin{bmatrix}2&-2\\4&-4\end{bmatrix}=\begin{bmatrix}2&-1\\4&-1\end{bmatrix}.
    $$

    In the other order, $\mathbf B\mathbf A=\begin{bmatrix}3&4\\-2&-2\end{bmatrix}$, a different matrix.

**Cost.** Each of the $mp$ entries of $\mathbf A\mathbf B$ needs $n$ multiplications, $mnp$ in total; for two $n\times n$ matrices, $n^3$. How this is organized on real hardware is the subject of [[tiled-matrix-multiplication]].

## The rules of matrix algebra

**Rules that hold** (whenever the sizes allow the operations):

| rule | statement |
|---|---|
| associative | $(\mathbf A\mathbf B)\mathbf C=\mathbf A(\mathbf B\mathbf C)$, so one writes $\mathbf A\mathbf B\mathbf C$ |
| distributive | $\mathbf A(\mathbf B+\mathbf C)=\mathbf A\mathbf B+\mathbf A\mathbf C$, $\;(\mathbf B+\mathbf C)\mathbf D=\mathbf B\mathbf D+\mathbf C\mathbf D$ |
| scalars move freely | $\mathbf A(c\mathbf B)=c(\mathbf A\mathbf B)$ |
| identity | $\mathbf I\mathbf A=\mathbf A$ and $\mathbf A\mathbf I=\mathbf A$ (identities of the right sizes) |
| powers | $\mathbf A^p\mathbf A^q=\mathbf A^{p+q}$, $\;(\mathbf A^p)^q=\mathbf A^{pq}$, with $\mathbf A^0=\mathbf I$ |

**Why associativity holds.** By the column rule, column $j$ of $(\mathbf A\mathbf B)\mathbf C$ is $(\mathbf A\mathbf B)\mathbf c_j$, and by the defining requirement this equals $\mathbf A(\mathbf B\mathbf c_j)$, which is $\mathbf A$ times column $j$ of $\mathbf B\mathbf C$, i.e. column $j$ of $\mathbf A(\mathbf B\mathbf C)$. In index form, both sides have $(i,j)$ entry $\sum_k\sum_l a_{ik}b_{kl}c_{lj}$; the two orders of summation give the same sum. Associativity is the single most useful property: it lets elimination steps be collected into one matrix, and it is what makes $\mathbf A^p$ well defined.

**Rules that fail.**

- **Not commutative.** In general $\mathbf A\mathbf B\ne\mathbf B\mathbf A$, as the example above shows. Even when both products exist they may have different sizes: a $2\times3$ times a $3\times2$ is $2\times2$, the other order $3\times3$. Matrices that do satisfy $\mathbf A\mathbf B=\mathbf B\mathbf A$ are said to **commute**; the identity commutes with everything, and every matrix commutes with its own powers.
- **No cancellation.** $\mathbf A\mathbf B=\mathbf 0$ does not imply $\mathbf A=\mathbf 0$ or $\mathbf B=\mathbf 0$:
  $$
  \begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}1&-1\\-1&1\end{bmatrix}=\begin{bmatrix}0&0\\0&0\end{bmatrix}.
  $$
  For the same reason $\mathbf A\mathbf C=\mathbf B\mathbf C$ does not imply $\mathbf A=\mathbf B$.
- **School algebra identities change.** $(\mathbf A+\mathbf B)^2=\mathbf A^2+\mathbf A\mathbf B+\mathbf B\mathbf A+\mathbf B^2$, which equals $\mathbf A^2+2\mathbf A\mathbf B+\mathbf B^2$ only if $\mathbf A$ and $\mathbf B$ commute. With $\mathbf A=\begin{bmatrix}1&0\\0&0\end{bmatrix}$, $\mathbf B=\begin{bmatrix}0&1\\0&0\end{bmatrix}$: $(\mathbf A+\mathbf B)^2=\begin{bmatrix}1&1\\0&0\end{bmatrix}$ but $\mathbf A^2+2\mathbf A\mathbf B+\mathbf B^2=\begin{bmatrix}1&2\\0&0\end{bmatrix}$.

Non-commutativity is not a nuisance to be avoided: in quantum mechanics it is the mathematics of incompatible observables, through the commutator $\mathbf A\mathbf B-\mathbf B\mathbf A$ ([[baker-campbell-hausdorff]]).

## Elimination as matrix multiplication

Return to the example of [[gaussian-elimination]]:

$$
\mathbf A=\begin{bmatrix}2&1&1\\6&2&1\\-2&2&1\end{bmatrix}.
$$

The first step subtracted 3 times row 1 from row 2. The same effect comes from multiplying on the left by

$$
\mathbf E_{21}=\begin{bmatrix}1&0&0\\-3&1&0\\0&0&1\end{bmatrix}:
\qquad
\mathbf E_{21}\mathbf A=\begin{bmatrix}2&1&1\\0&-1&-2\\-2&2&1\end{bmatrix}.
$$

Use the row rule to see why: row 2 of $\mathbf E_{21}\mathbf A$ is $-3(\text{row }1\text{ of }\mathbf A)+1(\text{row }2\text{ of }\mathbf A)$, and the other rows of $\mathbf E_{21}$ copy rows 1 and 3 unchanged.

**The general elimination matrix.** $\mathbf E_{ij}$ (for $i>j$) is the identity with the number $-\ell_{ij}$ placed in row $i$, column $j$. Multiplying $\mathbf E_{ij}\mathbf A$ subtracts $\ell_{ij}$ times row $j$ from row $i$. Because of associativity, multiplying $\mathbf A\mathbf x=\mathbf b$ on both sides by $\mathbf E_{ij}$ gives $(\mathbf E_{ij}\mathbf A)\mathbf x=\mathbf E_{ij}\mathbf b$: the operation acts on both sides at once.

The other two steps of the example used $\ell_{31}=-1$ and $\ell_{32}=-3$:

$$
\mathbf E_{31}=\begin{bmatrix}1&0&0\\0&1&0\\1&0&1\end{bmatrix},\qquad
\mathbf E_{32}=\begin{bmatrix}1&0&0\\0&1&0\\0&3&1\end{bmatrix},\qquad
\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}\mathbf A=\begin{bmatrix}2&1&1\\0&-1&-2\\0&0&-4\end{bmatrix}=\mathbf U .
$$

The order is right to left: $\mathbf E_{21}$ acts first. Multiplying the three together gives the single matrix that does all of elimination,

$$
\mathbf E=\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}=\begin{bmatrix}1&0&0\\-3&1&0\\-8&3&1\end{bmatrix},\qquad \mathbf E\mathbf A=\mathbf U .
$$

Two things are worth noticing. The entry $-8$ in $\mathbf E$ is not one of the multipliers: it appears because row 2 had already been changed when it was used to change row 3. And the order matters. $\mathbf E_{21}$ and $\mathbf E_{31}$ commute (both use row 1, which neither changes), but $\mathbf E_{21}$ and $\mathbf E_{32}$ do not:

$$
\mathbf E_{21}\mathbf E_{32}=\begin{bmatrix}1&0&0\\-3&1&0\\0&3&1\end{bmatrix},\qquad
\mathbf E_{32}\mathbf E_{21}=\begin{bmatrix}1&0&0\\-3&1&0\\-9&3&1\end{bmatrix}.
$$

In the *reverse* order the multipliers sit cleanly in place, untouched by each other. That reverse order is exactly what undoes elimination, and it is the reason the matrix $\mathbf L$ in $\mathbf A=\mathbf L\mathbf U$ simply collects the multipliers ([[lu-factorization-and-row-exchanges]]).

**Row exchanges.** Exchanging rows 2 and 3 is multiplication by the **permutation matrix** $\mathbf P_{23}$, the identity with its rows 2 and 3 exchanged:

$$
\mathbf P_{23}=\begin{bmatrix}1&0&0\\0&0&1\\0&1&0\end{bmatrix},\qquad
\mathbf P_{23}\mathbf A=\begin{bmatrix}2&1&1\\-2&2&1\\6&2&1\end{bmatrix},\qquad
\mathbf A\mathbf P_{23}=\begin{bmatrix}2&1&1\\6&1&2\\-2&1&2\end{bmatrix}.
$$

Multiplying on the **left** acts on **rows**; multiplying on the **right** acts on **columns**. This left–right rule holds for every matrix, not only permutations: in $\mathbf A\mathbf B$, the rows of $\mathbf B$ are combined (by $\mathbf A$), and the columns of $\mathbf A$ are combined (by $\mathbf B$).

## Block multiplication

A matrix can be cut into rectangular **blocks** by horizontal and vertical lines. If the cuts of $\mathbf A$ between columns match the cuts of $\mathbf B$ between rows, the product can be computed by treating the blocks as if they were numbers:

$$
\begin{bmatrix}\mathbf A_{11}&\mathbf A_{12}\\\mathbf A_{21}&\mathbf A_{22}\end{bmatrix}
\begin{bmatrix}\mathbf B_{11}&\mathbf B_{12}\\\mathbf B_{21}&\mathbf B_{22}\end{bmatrix}
=\begin{bmatrix}\mathbf A_{11}\mathbf B_{11}+\mathbf A_{12}\mathbf B_{21}&\mathbf A_{11}\mathbf B_{12}+\mathbf A_{12}\mathbf B_{22}\\\mathbf A_{21}\mathbf B_{11}+\mathbf A_{22}\mathbf B_{21}&\mathbf A_{21}\mathbf B_{12}+\mathbf A_{22}\mathbf B_{22}\end{bmatrix}.
\label{block}
$$

The order inside each product must be kept ($\mathbf A_{11}\mathbf B_{11}$, not $\mathbf B_{11}\mathbf A_{11}$), since blocks are matrices. The reason it works: entry $(i,j)$ of $\mathbf A\mathbf B$ is a sum over $k$, and the sum can be split into the part with $k$ in the first block of columns and the part with $k$ in the second.

!!! example "A $4\times4$ product in $2\times2$ blocks"

    $$
    \mathbf A=\left[\begin{array}{rr|rr}1&2&1&0\\0&1&0&1\\\hline 2&0&1&1\\1&1&0&2\end{array}\right],\qquad
    \mathbf B=\left[\begin{array}{rr|rr}1&0&2&1\\0&1&1&0\\\hline 1&1&0&0\\0&2&1&1\end{array}\right].
    $$

    The top-left block of $\mathbf A\mathbf B$ is $\mathbf A_{11}\mathbf B_{11}+\mathbf A_{12}\mathbf B_{21}=\begin{bmatrix}1&2\\0&1\end{bmatrix}+\begin{bmatrix}1&1\\0&2\end{bmatrix}=\begin{bmatrix}2&3\\0&3\end{bmatrix}$, and the full product, block by block or entry by entry, is
    $$
    \mathbf A\mathbf B=\begin{bmatrix}2&3&4&1\\0&3&2&1\\3&3&5&3\\1&5&5&3\end{bmatrix}.
    $$

Blocks appear constantly in practice: occupied and virtual blocks of the Fock matrix, the $\alpha$ and $\beta$ spin blocks of a Hamiltonian, the fragment and bath blocks of an embedding problem. Block elimination on a $2\times2$ block matrix produces the **Schur complement** $\mathbf A_{22}-\mathbf A_{21}\mathbf A_{11}^{-1}\mathbf A_{12}$, which appears in [[inverses-and-transposes]].

## Special shapes

- **Diagonal:** $a_{ij}=0$ for $i\ne j$. Two diagonal matrices multiply entry by entry along the diagonal, and they commute.
- **Upper triangular:** $a_{ij}=0$ for $i>j$ (zeros below the diagonal), like $\mathbf U$ from elimination. **Lower triangular:** zeros above the diagonal, like every $\mathbf E_{ij}$.
- **The product of two lower triangular matrices is lower triangular.** For $i<j$, every term $a_{ik}b_{kj}$ of $(\mathbf A\mathbf B)_{ij}$ needs $k\le i$ (else $a_{ik}=0$) and $k\ge j$ (else $b_{kj}=0$), impossible when $i<j$. Example:
  $$
  \begin{bmatrix}1&0&0\\2&1&0\\-1&4&1\end{bmatrix}\begin{bmatrix}3&0&0\\1&2&0\\0&-2&1\end{bmatrix}=\begin{bmatrix}3&0&0\\7&2&0\\1&6&1\end{bmatrix}.
  $$
  The same holds for upper triangular matrices.
- **Symmetric:** $a_{ij}=a_{ji}$, the matrix equals its mirror image in the diagonal. Overlap, Fock and Hessian matrices are symmetric (Hermitian, when complex). Symmetry and the transpose are developed in [[inverses-and-transposes]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Multiplying entry by entry.** That is a different operation (the Hadamard product, `A * B` in NumPy). The matrix product is `A @ B`.
    - **Swapping the order.** $\mathbf A\mathbf B\ne\mathbf B\mathbf A$ in general, and expansions such as $(\mathbf A+\mathbf B)^2$ must keep the order of every product.
    - **Mismatched sizes.** $(m\times n)(n\times p)$ only; a $2\times3$ matrix cannot multiply a $2\times3$ matrix.
    - **Cancelling a matrix.** From $\mathbf A\mathbf C=\mathbf B\mathbf C$ one cannot conclude $\mathbf A=\mathbf B$ unless $\mathbf C$ is invertible.
    - **Reading a product of elimination matrices in the wrong order.** In $\mathbf E_{32}\mathbf E_{31}\mathbf E_{21}\mathbf A$ the rightmost matrix acts first.
    - **Left versus right.** Left multiplication changes rows; right multiplication changes columns.

## Where it leads

Collecting the elimination matrices and inverting them gives $\mathbf A=\mathbf L\mathbf U$ ([[lu-factorization-and-row-exchanges]]); inverses and transposes follow in [[inverses-and-transposes]]. The column picture $\mathbf A\mathbf x=\sum_jx_j\mathbf a_j$ grows into the column space and rank ([[vector-spaces-and-subspaces]]), and a matrix viewed as a map from vectors to vectors is a [[linear-transformations|linear transformation]]. The outer-product form [[#outer]] reappears in the spectral decomposition $\mathbf A=\sum_k\lambda_k\mathbf q_k\mathbf q_k^{\mathsf T}$, in the singular value decomposition and in the Hartree–Fock density matrix, which is the product $\mathbf C_{\rm occ}\mathbf C_{\rm occ}^{\mathsf T}$ of the occupied orbital coefficients (times 2 for doubly occupied orbitals).

## Check yourself

1. Compute $\begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}2&0\\1&1\end{bmatrix}$ and the product in the other order.
2. For $\mathbf A=\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}$, compute $\mathbf A(0,1,0)$ and $\mathbf A(1,1,1)$ using the column rule. What do they pick out?
3. With $a_{ij}=i+j$ and $b_{ij}=(-1)^{i+j}$ for $i,j=1,2$, write down $\mathbf A$ and $\mathbf B$ and compute $\mathbf A\mathbf B$ and $\mathbf B\mathbf A$.
4. How many multiplications does a $3\times4$ matrix times a $4\times2$ matrix need? What is the size of the result?
5. Write the elimination matrix that produces a zero in position (2,1) of $\begin{bmatrix}1&2\\4&5\end{bmatrix}$, and the result.
6. Show with an example that $\mathbf A\mathbf B=\mathbf 0$ is possible with neither factor zero, and explain with the column picture why the columns of $\mathbf B$ in your example must be special.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\begin{bmatrix}1&2\\3&4\end{bmatrix}\begin{bmatrix}2&0\\1&1\end{bmatrix}=\begin{bmatrix}4&2\\10&4\end{bmatrix}$; in the other order $\begin{bmatrix}2&4\\4&6\end{bmatrix}$.
2. $\mathbf A(0,1,0)=$ column 2 $=(2,5,8)$; $\mathbf A(1,1,1)=$ sum of the columns $=(6,15,24)$, the row sums.
3. $\mathbf A=\begin{bmatrix}2&3\\3&4\end{bmatrix}$, $\mathbf B=\begin{bmatrix}1&-1\\-1&1\end{bmatrix}$; $\mathbf A\mathbf B=\begin{bmatrix}-1&1\\-1&1\end{bmatrix}$, $\mathbf B\mathbf A=\begin{bmatrix}-1&-1\\1&1\end{bmatrix}$.
4. $3\cdot4\cdot2=24$ multiplications; the result is $3\times2$.
5. $\ell_{21}=4$, so $\mathbf E_{21}=\begin{bmatrix}1&0\\-4&1\end{bmatrix}$ and $\mathbf E_{21}\begin{bmatrix}1&2\\4&5\end{bmatrix}=\begin{bmatrix}1&2\\0&-3\end{bmatrix}$.
6. $\begin{bmatrix}1&1\\1&1\end{bmatrix}\begin{bmatrix}1&-1\\-1&1\end{bmatrix}=\mathbf 0$. Each column of $\mathbf A\mathbf B$ is $\mathbf A$ times a column of $\mathbf B$, so every column of $\mathbf B$ must solve $\mathbf A\mathbf x=\mathbf 0$ with $\mathbf x\ne\mathbf 0$. That is only possible because $\mathbf A$ is singular (its columns are equal): the columns of $\mathbf B$ lie in the nullspace of $\mathbf A$.

</details>

## Summary

- $\mathbf A\mathbf x$: by rows, $(\mathbf A\mathbf x)_i=\sum_ja_{ij}x_j$; by columns, $\mathbf A\mathbf x=\sum_jx_j(\text{column }j)$.
- $\mathbf A\mathbf B$ is defined by $(\mathbf A\mathbf B)\mathbf x=\mathbf A(\mathbf B\mathbf x)$: column $j$ of $\mathbf A\mathbf B$ is $\mathbf A\mathbf b_j$; entry $(i,j)$ is $\sum_ka_{ik}b_{kj}$; also row by row and as a sum of column-times-row pieces.
- Sizes: $(m\times n)(n\times p)=(m\times p)$; cost $mnp$ multiplications.
- Associative and distributive, not commutative; no cancellation.
- Elimination step = left multiplication by $\mathbf E_{ij}$; row exchange = left multiplication by a permutation $\mathbf P_{ij}$; right multiplication acts on columns.
- Blocks multiply like entries, keeping the order.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.4, pp. 21-35 (matrix notation, multiplication of a matrix and a vector by rows and by columns, the matrix form of one elimination step, matrix multiplication, its three descriptions, associativity, distributivity, non-commutativity, the order of elimination matrices; block multiplication and the column-times-row form appear among the problems).

The examples are chosen for this note. The derivation of the column rule from $(\mathbf A\mathbf B)\mathbf x=\mathbf A(\mathbf B\mathbf x)$ with $\mathbf x=\mathbf e_j$, the proof that products of lower triangular matrices are lower triangular, and the remark on the Schur complement are written here. Every product, including the elimination matrices of the [[gaussian-elimination]] example and the block example, is computed in `Claude outputs/part0_strang_batch1.py` (section D).
