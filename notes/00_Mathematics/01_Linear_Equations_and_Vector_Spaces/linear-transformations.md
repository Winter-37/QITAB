---
id: linear-transformations
title: Linear transformations and their matrices
summary: A transformation T is linear when T(cx + dy) = cT(x) + dT(y). Every matrix gives one, and every linear transformation between finite-dimensional spaces is a matrix once bases are chosen. Column j of the matrix holds the output coordinates of T applied to input basis vector j. Rotations, projections, reflections and shears of the plane are worked out (projection P = aaᵀ onto a unit vector a, reflection H = 2P − I). Differentiation and integration of polynomials become rectangular matrices, and differentiation is a left inverse of integration. Composing transformations multiplies their matrices, which is why matrix multiplication is defined as it is. The nullspace and column space become the kernel and range.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, linear-transformation, linear-map, matrix-representation, rotation, projection, reflection, shear, differentiation-matrix, kernel, range, composition, symmetry-operation, strang]
prerequisites: [matrix-multiplication-and-matrix-algebra, linear-independence-basis-and-dimension, four-fundamental-subspaces]
related: [change-of-basis, dirac-notation, projections-and-projection-matrices, eigenvalues-and-eigenvectors, molecular-symmetry-and-point-groups, groups-representations-and-characters, single-qubit-gates-and-rotations]
key: column-rule
order: 130
date: 2026-12-07
---

## Introduction

So far a matrix has been a table of numbers that multiplies vectors. This note looks at it the other way round: as an **action** that moves every point of a space. A rotation of the plane, a reflection in a mirror, the projection of a shadow, the differentiation of a polynomial: all of these are **linear transformations**, and each of them *is* a matrix once coordinates are chosen.

**Why it matters.** Quantum mechanics is built on linear operators: the Hamiltonian, the dipole operator, a symmetry operation of a molecule, a quantum gate. Each acts on states, and each is represented by a matrix whose entries depend on the basis. Knowing how to build that matrix (column by column, from what the operator does to each basis vector) is the step behind every "matrix element" $\langle i|\hat O|j\rangle$ of [[dirac-notation]], and behind the representation matrices of group theory ([[groups-representations-and-characters]]).

**The familiar picture.** Rotate a sheet of paper about a pin through its centre. The pin stays put; a vector twice as long rotates into a vector twice as long; the diagonal of a parallelogram rotates into the diagonal of the rotated parallelogram. These three facts (origin fixed, scaling respected, addition respected) are all that "linear" means.

**How this note gets there.** It defines linearity and lists what fails it, shows that a linear transformation is fixed by what it does to a basis, turns that into the rule "column $j$ = image of basis vector $j$", works out rotations, projections, reflections and shears of the plane, treats differentiation and integration as matrices, and shows that composing transformations multiplies matrices.

## Linearity

**Definition.** A transformation $T$ from a vector space $V$ to a vector space $W$ is **linear** if for all vectors $\mathbf v,\mathbf w$ in $V$ and all numbers $c,d$,

$$
T(c\,\mathbf v+d\,\mathbf w)=c\,T(\mathbf v)+d\,T(\mathbf w).
\label{linearity}
$$

Three consequences:

- $T(\mathbf 0)=\mathbf 0$ (take $c=d=0$): **a linear transformation cannot move the origin**;
- $T(c\mathbf v)=cT(\mathbf v)$: lines through the origin go to lines through the origin (or to the single point $\mathbf 0$);
- $T(\mathbf v+\mathbf w)=T(\mathbf v)+T(\mathbf w)$: parallelograms go to parallelograms (possibly flattened).

**Every matrix gives one.** $T(\mathbf x)=\mathbf A\mathbf x$ is linear because $\mathbf A(c\mathbf v+d\mathbf w)=c\mathbf A\mathbf v+d\mathbf A\mathbf w$ ([[matrix-multiplication-and-matrix-algebra]]). An $m\times n$ matrix takes $\mathbb R^n$ to $\mathbb R^m$.

**Not linear.** Shifting, $T(\mathbf x)=\mathbf x+(1,0)$ (moves the origin); squaring, $T(x)=x^2$ ($T(2x)\ne2T(x)$); taking lengths, $T(\mathbf x)=\|\mathbf x\|$ ($T(-\mathbf x)\ne-T(\mathbf x)$); the constant map $T(\mathbf x)=(0,1)$.

**Spaces other than $\mathbb R^n$.** Linearity uses only addition and scaling, so $V$ and $W$ can be any vector spaces ([[vector-spaces-and-subspaces]]). On the space of polynomials, **differentiation** is linear: $\frac{d}{dt}(cp+dq)=cp'+dq'$. So are integration from 0 to $t$, multiplication by a fixed polynomial, and the transpose of a matrix.

## A linear transformation is fixed by a basis

Let $\mathbf v_1,\dots,\mathbf v_n$ be a basis of $V$. Every $\mathbf v$ in $V$ is $\mathbf v=x_1\mathbf v_1+\dots+x_n\mathbf v_n$ ([[linear-independence-basis-and-dimension]]), and linearity gives

$$
T(\mathbf v)=x_1T(\mathbf v_1)+\dots+x_nT(\mathbf v_n).
$$

**Once $T$ is known on the $n$ basis vectors, it is known everywhere.** Nothing else can be chosen freely.

**The column rule.** Choose also a basis $\mathbf w_1,\dots,\mathbf w_m$ of $W$ and write each image in it:

$$
T(\mathbf v_j)=a_{1j}\mathbf w_1+a_{2j}\mathbf w_2+\dots+a_{mj}\mathbf w_m .
\label{column-rule}
$$

The $m\times n$ matrix $\mathbf A=(a_{ij})$ **represents** $T$ in these bases: **column $j$ of $\mathbf A$ holds the output coordinates of $T(\mathbf v_j)$.** Then the input coordinates $\mathbf x$ of $\mathbf v$ go to the output coordinates $\mathbf A\mathbf x$ of $T(\mathbf v)$:

$$
T(\mathbf v)=\sum_jx_jT(\mathbf v_j)=\sum_jx_j\sum_ia_{ij}\mathbf w_i=\sum_i\Bigl(\sum_ja_{ij}x_j\Bigr)\mathbf w_i=\sum_i(\mathbf A\mathbf x)_i\,\mathbf w_i .
$$

!!! example "Building a matrix from two images"

    A linear $T$ from $\mathbb R^2$ to $\mathbb R^3$ sends $(1,0)\mapsto(1,2,0)$ and $(0,1)\mapsto(-1,0,3)$. With the standard bases, these images are the columns:
    $$
    \mathbf A=\begin{bmatrix}1&-1\\2&0\\0&3\end{bmatrix},\qquad T(2,5)=\mathbf A\begin{bmatrix}2\\5\end{bmatrix}=\begin{bmatrix}-3\\4\\15\end{bmatrix}=2(1,2,0)+5(-1,0,3).
    $$

**Different bases, different matrices.** The *transformation* does not depend on coordinates, but its *matrix* does. How the matrix changes when the basis changes is [[change-of-basis]].

## Transformations of the plane

Use the standard basis $\mathbf e_1=(1,0)$, $\mathbf e_2=(0,1)$ and apply the column rule.

**Rotation by $\theta$.** $\mathbf e_1$ turns to $(\cos\theta,\sin\theta)$ and $\mathbf e_2$ to $(-\sin\theta,\cos\theta)$:

$$
\mathbf Q_\theta=\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix},\qquad
\mathbf Q_{90^\circ}=\begin{bmatrix}0&-1\\1&0\end{bmatrix}:\ (x,y)\mapsto(-y,x).
$$

Rotating by $\theta$ and then by $\varphi$ is rotating by $\theta+\varphi$; multiplying the matrices and using the addition formulas confirms $\mathbf Q_\varphi\mathbf Q_\theta=\mathbf Q_{\theta+\varphi}$. In particular $\mathbf Q_\theta\mathbf Q_{-\theta}=\mathbf I$, so $\mathbf Q_\theta^{-1}=\mathbf Q_{-\theta}=\mathbf Q_\theta^{\mathsf T}$.

**Projection onto a line.** Let the line be spanned by the unit vector $\mathbf a$. The projection of $\mathbf x$ (the foot of the perpendicular from $\mathbf x$ to the line) is $(\mathbf a\cdot\mathbf x)\,\mathbf a=\mathbf a(\mathbf a^{\mathsf T}\mathbf x)$, so

$$
\mathbf P=\mathbf a\mathbf a^{\mathsf T}.
$$

For the line through $(3,4)$, $\mathbf a=(3,4)/5$:

$$
\mathbf P=\frac1{25}\begin{bmatrix}9&12\\12&16\end{bmatrix},\qquad
\mathbf P\begin{bmatrix}3\\4\end{bmatrix}=\begin{bmatrix}3\\4\end{bmatrix},\qquad
\mathbf P\begin{bmatrix}4\\-3\end{bmatrix}=\begin{bmatrix}0\\0\end{bmatrix}.
$$

Points on the line stay; the perpendicular direction is killed. $\mathbf P$ has rank 1, and projecting twice changes nothing: $\mathbf P^2=\mathbf a(\mathbf a^{\mathsf T}\mathbf a)\mathbf a^{\mathsf T}=\mathbf P$. Its column space is the line, its nullspace the perpendicular line. Projections onto planes and general subspaces are [[projections-and-projection-matrices]].

**Reflection in a line.** The mirror image $\mathbf H\mathbf x$ and $\mathbf x$ have the projection $\mathbf P\mathbf x$ as their midpoint: $\mathbf H\mathbf x+\mathbf x=2\mathbf P\mathbf x$. So

$$
\mathbf H=2\mathbf P-\mathbf I=\frac1{25}\begin{bmatrix}-7&24\\24&7\end{bmatrix},\qquad
\mathbf H\begin{bmatrix}3\\4\end{bmatrix}=\begin{bmatrix}3\\4\end{bmatrix},\qquad
\mathbf H\begin{bmatrix}4\\-3\end{bmatrix}=\begin{bmatrix}-4\\3\end{bmatrix}.
$$

Reflecting twice restores everything: $\mathbf H^2=4\mathbf P^2-4\mathbf P+\mathbf I=\mathbf I$. Unlike a rotation, $\det\mathbf H=-1$: a reflection reverses orientation.

**Shear.** $\mathbf S=\begin{bmatrix}1&1\\0&1\end{bmatrix}$ keeps $\mathbf e_1$ and sends $\mathbf e_2$ to $(1,1)$: horizontal lines slide sideways by their height. Areas are unchanged ($\det\mathbf S=1$), angles are not.

![Four linear transformations acting on the same L-shaped figure (blue, before; orange, after): rotation by 60 degrees; reflection in the dashed line through (3, 4); projection onto that line, which flattens the figure onto a segment; and a shear that slants the upright part to the right.](transformations-of-the-plane.png)

**In three dimensions: symmetry operations.** The symmetry operations of a molecule are linear transformations of space. A rotation by $120^\circ$ about the $z$ axis ($C_3$) and the mirror in the $xy$ plane ($\sigma_h$) are

$$
\mathbf C_3=\begin{bmatrix}-\tfrac12&-\tfrac{\sqrt3}2&0\\\tfrac{\sqrt3}2&-\tfrac12&0\\0&0&1\end{bmatrix},\qquad
\boldsymbol\sigma_h=\begin{bmatrix}1&0&0\\0&1&0\\0&0&-1\end{bmatrix},
$$

with $\mathbf C_3^3=\mathbf I$ and $\boldsymbol\sigma_h^2=\mathbf I$. Collections of such matrices are the representations of point groups ([[molecular-symmetry-and-point-groups]]).

## Differentiation and integration as matrices

Polynomials of degree at most 3, $p(t)=x_1+x_2t+x_3t^2+x_4t^3$, form a 4-dimensional space with basis $1,t,t^2,t^3$; the coordinates of $p$ are $(x_1,x_2,x_3,x_4)$.

**Differentiation.** The images of the basis are $0,\ 1,\ 2t,\ 3t^2$, with coordinates $(0,0,0,0)$, $(1,0,0,0)$, $(0,2,0,0)$, $(0,0,3,0)$. By the column rule,

$$
\mathbf D=\begin{bmatrix}0&1&0&0\\0&0&2&0\\0&0&0&3\\0&0&0&0\end{bmatrix},\qquad
\mathbf D\begin{bmatrix}1\\-2\\3\\5\end{bmatrix}=\begin{bmatrix}-2\\6\\15\\0\end{bmatrix}:
\quad\frac{d}{dt}(1-2t+3t^2+5t^3)=-2+6t+15t^2 .
$$

Its nullspace is the constants (the derivative of a constant is zero) and its column space is the polynomials of degree $\le2$: nullity 1 + rank 3 = 4, as rank–nullity requires.

**Integration** $\int_0^tp(s)\,ds$ goes from cubics (dimension 4) to quartics (dimension 5), so its matrix is $5\times4$. With $\mathbf D_5$ the $4\times5$ differentiation matrix on quartics,

$$
\mathbf J=\begin{bmatrix}0&0&0&0\\1&0&0&0\\0&\tfrac12&0&0\\0&0&\tfrac13&0\\0&0&0&\tfrac14\end{bmatrix},\qquad
\mathbf D_5\mathbf J=\mathbf I_4,\qquad
\mathbf J\mathbf D_5=\operatorname{diag}(0,1,1,1,1)\ne\mathbf I_5 .
$$

Differentiating an integral gives back the function: $\mathbf D_5$ is a **left inverse** of $\mathbf J$. Integrating a derivative loses the constant term, so it is not a right inverse: rectangular matrices have one-sided inverses at most ([[four-fundamental-subspaces]]).

## Composition is matrix multiplication

If $T$ has matrix $\mathbf B$ and $S$ has matrix $\mathbf A$, then doing $T$ first and $S$ second sends coordinates $\mathbf x$ to $\mathbf A(\mathbf B\mathbf x)=(\mathbf A\mathbf B)\mathbf x$. **The matrix of "$T$, then $S$" is $\mathbf A\mathbf B$**: this is the reason matrix multiplication is defined row-times-column, and why it is associative (composition of maps is).

Order matters. Rotating by $90^\circ$ and then projecting onto the $x$ axis, versus projecting first:

$$
\mathbf P_x\mathbf Q_{90^\circ}=\begin{bmatrix}1&0\\0&0\end{bmatrix}\begin{bmatrix}0&-1\\1&0\end{bmatrix}=\begin{bmatrix}0&-1\\0&0\end{bmatrix},\qquad
\mathbf Q_{90^\circ}\mathbf P_x=\begin{bmatrix}0&0\\1&0\end{bmatrix}.
$$

**Inverse transformations.** $T$ is invertible exactly when its matrix (in any bases) is square and invertible, and the matrix of $T^{-1}$ is $\mathbf A^{-1}$.

**Kernel and range.** In this language the nullspace of $\mathbf A$ is the **kernel** of $T$ (everything sent to $\mathbf 0$) and the column space is the **range** (everything reached). Rank–nullity reads $\dim(\text{kernel})+\dim(\text{range})=\dim V$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Writing images as rows.** The image of basis vector $j$ goes in **column** $j$.
    - **Calling an affine map linear.** $\mathbf x\mapsto\mathbf A\mathbf x+\mathbf b$ with $\mathbf b\ne\mathbf 0$ moves the origin and is not linear.
    - **Reversing composition order.** "First $T$, then $S$" is $\mathbf A\mathbf B$ with $\mathbf B$ (for $T$) on the right.
    - **Confusing a projection with a reflection.** $\mathbf P^2=\mathbf P$ and $\mathbf P$ is singular; $\mathbf H^2=\mathbf I$ and $\mathbf H$ is invertible.
    - **Expecting one matrix per transformation.** The matrix depends on the bases chosen.

## Where it leads

The same transformation in a different basis is [[change-of-basis]], and the best basis, in which the matrix becomes diagonal, is the eigenvector basis ([[eigenvalues-and-eigenvectors]]). In quantum mechanics the matrices of operators are written as $\langle i|\hat O|j\rangle$ ([[dirac-notation]]); single-qubit gates are $2\times2$ complex rotations and reflections ([[single-qubit-gates-and-rotations]]). Projections onto general subspaces are [[projections-and-projection-matrices]].

## Check yourself

1. Which of these maps of $\mathbf v=(v_1,v_2)$ are linear? (a) $(v_2,v_1)$; (b) $(v_1,v_1)$; (c) $(0,v_1)$; (d) $(0,1)$; (e) $(v_1v_2,0)$.
2. Find the $4\times4$ matrix of $d^2/dt^2$ on polynomials of degree $\le3$ (basis $1,t,t^2,t^3$), and its nullspace and column space. What do they mean?
3. A linear $T$ sends $(1,0)\mapsto(2,1)$ and $(1,1)\mapsto(0,3)$. Find its matrix in the standard basis.
4. The right shift $(x_1,x_2,x_3)\mapsto(0,x_1,x_2,x_3)$ is $\mathbf A$ ($4\times3$) and the left shift $(x_1,x_2,x_3,x_4)\mapsto(x_2,x_3,x_4)$ is $\mathbf B$ ($3\times4$). Compute $\mathbf B\mathbf A$ and $\mathbf A\mathbf B$.
5. Does a product of 5 reflections and 8 rotations of the plane give a rotation or a reflection?
6. The transpose map on $2\times2$ matrices, with basis $\mathbf E_{11},\mathbf E_{12},\mathbf E_{21},\mathbf E_{22}$ (a single 1 in the indicated place): find its $4\times4$ matrix and explain why its square is $\mathbf I$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. (a), (b), (c) are linear (each is a matrix times $\mathbf v$). (d) is not: it sends $\mathbf 0$ to $(0,1)$. (e) is not: doubling $\mathbf v$ quadruples $v_1v_2$.
2. $\mathbf D^2=\begin{bmatrix}0&0&2&0\\0&0&0&6\\0&0&0&0\\0&0&0&0\end{bmatrix}$. Nullspace: $1$ and $t$ (straight lines have zero second derivative). Column space: also $1$ and $t$ (the second derivative of a cubic is linear). Rank 2, nullity 2.
3. $T(0,1)=T(1,1)-T(1,0)=(-2,2)$, so $\mathbf A=\begin{bmatrix}2&-2\\1&2\end{bmatrix}$.
4. $\mathbf B\mathbf A=\mathbf I_3$ (shift right then left restores the vector). $\mathbf A\mathbf B=\operatorname{diag}(0,1,1,1)$ (the first component is lost).
5. Determinants multiply: $(-1)^5(+1)^8=-1$, so a reflection.
6. Transposing sends $\mathbf E_{11}\mapsto\mathbf E_{11}$, $\mathbf E_{12}\mapsto\mathbf E_{21}$, $\mathbf E_{21}\mapsto\mathbf E_{12}$, $\mathbf E_{22}\mapsto\mathbf E_{22}$; the matrix is the permutation $\begin{bmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{bmatrix}$. Transposing twice gives the original matrix, so its square is $\mathbf I$.

</details>

## Summary

- Linear: $T(c\mathbf v+d\mathbf w)=cT(\mathbf v)+dT(\mathbf w)$; the origin stays fixed.
- A linear $T$ is fixed by the images of a basis. Column $j$ of its matrix = coordinates of $T(\mathbf v_j)$.
- Plane: rotation $\mathbf Q_\theta$; projection $\mathbf P=\mathbf a\mathbf a^{\mathsf T}$ with $\mathbf P^2=\mathbf P$; reflection $\mathbf H=2\mathbf P-\mathbf I$ with $\mathbf H^2=\mathbf I$; shear.
- Differentiation and integration on polynomials are matrices; $\mathbf D\mathbf J=\mathbf I$ but $\mathbf J\mathbf D\ne\mathbf I$.
- Composition multiplies matrices (first map on the right); kernel = nullspace, range = column space.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.6, pp. 140-149 (linearity, transformations of the plane, polynomials and the differentiation and integration matrices, the column rule, rotations, projections and reflections with $\mathbf H=2\mathbf P-\mathbf I$, the dependence of the matrix on the basis); Problems 2.6.1, 2.6.2, 2.6.7, 2.6.15, 2.6.17 and 2.6.22 are the models for the exercises.

The line through $(3,4)$, the shear figure, the polynomial example and the symmetry-operation matrices are this note's own choices. All numbers come from `Claude outputs/part0_strang_batch4.py` (section B), which also draws the figure.
