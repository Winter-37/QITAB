---
id: dirac-notation
title: Dirac notation for finite vector spaces
summary: Complex vectors need complex conjugation in lengths and inner products, ‖z‖² = z^H z and ⟨a|b⟩ = a^H b, so that lengths stay real and positive. Dirac notation writes a vector as a ket |a⟩ (a column) and its conjugate transpose as a bra ⟨a| (a row). Bra times ket is a number, ket times bra is a matrix. In an orthonormal basis the components are a_j = ⟨j|a⟩ and the identity is Σ|j⟩⟨j| (completeness), which can be inserted anywhere. An operator has the matrix O_ji = ⟨j|Ô|i⟩: column i holds the image of basis ket i. The adjoint has the conjugate-transpose matrix, ⟨a|Ô|b⟩ = ⟨b|Ô†|a⟩*. Hermitian operators (Ô† = Ô) have real expectation values.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, dirac-notation, bra-ket, complex-vectors, inner-product, conjugate-transpose, completeness, projector, operators, matrix-elements, adjoint, hermitian, commutator, strang]
prerequisites: [vectors-dot-products-and-lengths, inverses-and-transposes, linear-transformations]
related: [complex-numbers, change-of-basis, orthonormal-functions-and-operators, matrix-eigenvalue-problem, qubits-and-the-bloch-sphere, tensor-products-and-partial-trace, matrices-and-determinants]
key: completeness
order: 150
date: 2026-12-07
---

## Introduction

Quantum mechanics describes the state of a system by a vector, and its amplitudes are **complex numbers**. Paul Dirac introduced a notation for such vectors, their inner products and the operators acting on them that is now universal: almost every equation in quantum chemistry is written in it. This note builds it up from the column vectors and matrices of the previous notes, so that each symbol has a concrete meaning.

**The problem complex numbers cause.** For a real vector, $\mathbf x^{\mathsf T}\mathbf x=x_1^2+\dots+x_n^2$ is the squared length. For a complex vector this fails: $(1,i)^{\mathsf T}(1,i)=1+i^2=0$, a "length" of zero for a nonzero vector. The cure is to conjugate the first factor, $|z|^2=\bar zz$, exactly as for a single complex number ([[complex-numbers]]).

**The familiar picture.** An arrow in space is $\vec a=a_1\hat e_1+a_2\hat e_2+a_3\hat e_3$. Its components are dot products with the unit vectors, $a_j=\hat e_j\cdot\vec a$, so $\vec a=\sum_j\hat e_j(\hat e_j\cdot\vec a)$. Dirac notation is this same structure in $N$ complex dimensions, written so that it can be manipulated almost mechanically.

**The result.** A vector is a **ket** $|a\rangle$ (a column); its conjugate transpose is a **bra** $\langle a|$ (a row). Bra times ket, $\langle a|b\rangle$, is a number (the inner product). Ket times bra, $|a\rangle\langle b|$, is a matrix. In an orthonormal basis the identity is $\sum_j|j\rangle\langle j|$ (**completeness**), and inserting it turns any abstract expression into components and matrices.

**How this note gets there.** It defines complex lengths and inner products, introduces kets and bras, expands vectors in an orthonormal basis, states completeness and projectors, represents operators by matrix elements, and ends with adjoint and Hermitian operators.

## Complex vectors: length and inner product

**Conjugate transpose.** For a complex matrix or vector, $\mathbf A^{\mathsf H}$ (mathematicians) or $\mathbf A^\dagger$ (physicists) is the transpose with every entry conjugated: $(\mathbf A^\dagger)_{ij}=\overline{a_{ji}}$. The rule $(\mathbf A\mathbf B)^\dagger=\mathbf B^\dagger\mathbf A^\dagger$ holds as for transposes ([[inverses-and-transposes]]).

**Length.** $\|\mathbf z\|^2=\mathbf z^\dagger\mathbf z=|z_1|^2+\dots+|z_n|^2$, real and positive for $\mathbf z\ne\mathbf 0$.

!!! example "Why conjugation is needed"

    $\mathbf z=(1+i,\ 2-i)$. Without conjugation, $\mathbf z^{\mathsf T}\mathbf z=(1+i)^2+(2-i)^2=2i+(3-4i)=3-2i$: not even real. With it,
    $$
    \mathbf z^\dagger\mathbf z=|1+i|^2+|2-i|^2=2+5=7,\qquad\|\mathbf z\|=\sqrt7 .
    $$

**Inner product.** For complex vectors,

$$
\langle\mathbf a,\mathbf b\rangle=\mathbf a^\dagger\mathbf b=\sum_i\overline{a_i}\,b_i .
\label{inner-product}
$$

Three properties follow directly:

1. $\langle\mathbf a,\mathbf a\rangle=\|\mathbf a\|^2\ge0$, zero only for $\mathbf a=\mathbf 0$;
2. swapping the factors conjugates: $\langle\mathbf b,\mathbf a\rangle=\overline{\langle\mathbf a,\mathbf b\rangle}$;
3. linear in the second factor, $\langle\mathbf a,c\mathbf b\rangle=c\langle\mathbf a,\mathbf b\rangle$, but $\langle c\mathbf a,\mathbf b\rangle=\bar c\langle\mathbf a,\mathbf b\rangle$.

Physics and chemistry conjugate the **first** factor, as here; many mathematics books conjugate the second. Both are consistent; mixing them is not.

!!! example "An inner product by hand"

    $\mathbf a=(1+i,\ 2-i)$, $\mathbf b=(3,\ i)$:
    $$
    \mathbf a^\dagger\mathbf b=(1-i)\cdot3+(2+i)\cdot i=3-3i+2i-1=2-i,\qquad
    \mathbf b^\dagger\mathbf a=2+i .
    $$
    The two orders give complex conjugates, as property 2 says.

Two complex vectors are **orthogonal** when $\mathbf a^\dagger\mathbf b=0$.

## Kets and bras

Dirac writes the column $\mathbf a$ as a **ket** $|a\rangle$, and the row $\mathbf a^\dagger$ as a **bra** $\langle a|$:

$$
|a\rangle\leftrightarrow\begin{bmatrix}a_1\\\vdots\\a_N\end{bmatrix},\qquad
\langle a|\leftrightarrow\begin{bmatrix}\bar a_1&\cdots&\bar a_N\end{bmatrix}.
$$

The notation then does the bookkeeping:

- **bra·ket** $\langle a|b\rangle=\mathbf a^\dagger\mathbf b$ is a number (row times column); $\langle a|b\rangle=\overline{\langle b|a\rangle}$;
- **ket·bra** $|a\rangle\langle b|=\mathbf a\mathbf b^\dagger$ is an $N\times N$ matrix of rank one (column times row, [[four-fundamental-subspaces]]);
- the bra of $c|a\rangle$ is $\bar c\langle a|$: **constants are conjugated when a ket becomes a bra**.

## Orthonormal bases and components

A basis $|1\rangle,\dots,|N\rangle$ is **orthonormal** if $\langle i|j\rangle=\delta_{ij}$ (1 if $i=j$, else 0). Then every ket has the expansion

$$
|a\rangle=\sum_{j=1}^N|j\rangle\,a_j,\qquad a_j=\langle j|a\rangle .
$$

Take the bra $\langle k|$ of the expansion: $\langle k|a\rangle=\sum_ja_j\langle k|j\rangle=a_k$. **In an orthonormal basis, components are inner products with the basis kets** (for a non-orthonormal basis they are not: a linear system must be solved, [[change-of-basis]]). Two consequences:

$$
\langle a|b\rangle=\sum_j\bar a_jb_j,\qquad\langle a|a\rangle=\sum_j|a_j|^2 .
$$

!!! example "A complex orthonormal basis of $\mathbb C^2$"

    $|u\rangle=\tfrac1{\sqrt2}(1,\,i)$ and $|v\rangle=\tfrac1{\sqrt2}(1,\,-i)$. With conjugation, $\langle u|u\rangle=\tfrac12(1+\bar i\,i)=1$ and $\langle u|v\rangle=\tfrac12(1+\bar i(-i))=\tfrac12(1-1)=0$. (Without conjugation, $\mathbf u^{\mathsf T}\mathbf u=0$: the wrong rule would call $|u\rangle$ a vector of zero length.) For $|c\rangle=(2,\,1+i)$:
    $$
    \langle u|c\rangle=\tfrac1{\sqrt2}\bigl(2-i(1+i)\bigr)=\tfrac{3-i}{\sqrt2},\qquad
    \langle v|c\rangle=\tfrac1{\sqrt2}\bigl(2+i(1+i)\bigr)=\tfrac{1+i}{\sqrt2}.
    $$
    Check the length: $\tfrac{|3-i|^2+|1+i|^2}{2}=\tfrac{10+2}{2}=6=|2|^2+|1+i|^2$.

## Completeness: inserting the identity

Substituting $a_j=\langle j|a\rangle$ into the expansion gives $|a\rangle=\sum_j|j\rangle\langle j|a\rangle$ for every $|a\rangle$. So the matrix $\sum_j|j\rangle\langle j|$ leaves every vector unchanged:

$$
\sum_{j=1}^N|j\rangle\langle j|=\mathbf 1 .
\label{completeness}
$$

Each term $\mathbf P_j=|j\rangle\langle j|$ is the **projector** onto the line through $|j\rangle$: $\mathbf P_j|a\rangle=|j\rangle\langle j|a\rangle$ keeps only the $j$ component, and $\mathbf P_j^2=|j\rangle\langle j|j\rangle\langle j|=\mathbf P_j$ (the complex version of $\mathbf a\mathbf a^{\mathsf T}$ in [[linear-transformations]]). For the basis above,

$$
|u\rangle\langle u|=\frac12\begin{bmatrix}1&-i\\i&1\end{bmatrix},\qquad
|v\rangle\langle v|=\frac12\begin{bmatrix}1&i\\-i&1\end{bmatrix},\qquad
|u\rangle\langle u|+|v\rangle\langle v|=\mathbf I .
$$

Most manipulations in quantum chemistry are "insert $\mathbf 1$ and regroup". For example, $\langle a|b\rangle=\langle a|\mathbf 1|b\rangle=\sum_j\langle a|j\rangle\langle j|b\rangle$ reproduces the component formula.

## Operators and their matrices

A linear operator $\hat O$ sends kets to kets ([[linear-transformations]]). By the column rule it is fixed by its action on the basis, and its matrix elements are found with bras:

$$
\hat O|i\rangle=\sum_j|j\rangle\,O_{ji},\qquad O_{ji}=\langle j|\hat O|i\rangle .
\label{matrix-element}
$$

Note the index order: **column $i$ of $\mathbf O$ holds the components of $\hat O|i\rangle$.** Inserting the identity gives the same result, $\hat O|i\rangle=\sum_j|j\rangle\langle j|\hat O|i\rangle$. In components, $\hat O|a\rangle=|b\rangle$ becomes $b_j=\sum_iO_{ji}a_i$, i.e. $\mathbf b=\mathbf O\mathbf a$. Every operator can be written with its matrix elements as $\hat O=\mathbf 1\hat O\mathbf 1=\sum_{ij}|j\rangle O_{ji}\langle i|$.

!!! example "The Pauli matrix $\sigma_x$ from its action"

    For a spin-$\tfrac12$ particle with basis $|{\uparrow}\rangle=(1,0)$, $|{\downarrow}\rangle=(0,1)$, the operator $\hat\sigma_x$ swaps the two: $\hat\sigma_x|{\uparrow}\rangle=|{\downarrow}\rangle$, $\hat\sigma_x|{\downarrow}\rangle=|{\uparrow}\rangle$. The images are the columns:
    $$
    \boldsymbol\sigma_x=\begin{bmatrix}0&1\\1&0\end{bmatrix},\qquad\langle{\uparrow}|\hat\sigma_x|{\downarrow}\rangle=1 .
    $$

**Products.** For $\hat C=\hat A\hat B$, inserting the identity between the factors,

$$
C_{ij}=\langle i|\hat A\,\mathbf 1\,\hat B|j\rangle=\sum_k\langle i|\hat A|k\rangle\langle k|\hat B|j\rangle=\sum_kA_{ik}B_{kj}:
$$

the matrix of a product is the product of the matrices. In general $\hat A\hat B\ne\hat B\hat A$; the **commutator** and **anticommutator** are

$$
[\hat A,\hat B]=\hat A\hat B-\hat B\hat A,\qquad\{\hat A,\hat B\}=\hat A\hat B+\hat B\hat A .
$$

For the Pauli matrices, $[\boldsymbol\sigma_x,\boldsymbol\sigma_y]=2i\boldsymbol\sigma_z$ with $\boldsymbol\sigma_y=\begin{bmatrix}0&-i\\i&0\end{bmatrix}$, $\boldsymbol\sigma_z=\begin{bmatrix}1&0\\0&-1\end{bmatrix}$.

!!! example "Commutator and anticommutator of two symmetric matrices"

    $$
    \mathbf A=\begin{bmatrix}1&1&0\\1&2&2\\0&2&-1\end{bmatrix},\qquad
    \mathbf B=\begin{bmatrix}1&-1&1\\-1&0&0\\1&0&1\end{bmatrix}.
    $$
    Multiplying out,
    $$
    [\mathbf A,\mathbf B]=\begin{bmatrix}0&-2&4\\2&0&3\\-4&-3&0\end{bmatrix},\qquad
    \{\mathbf A,\mathbf B\}=\begin{bmatrix}0&0&-2\\0&-2&3\\-2&3&-2\end{bmatrix}.
    $$
    Check: for real symmetric $\mathbf A,\mathbf B$, $(\mathbf A\mathbf B)^{\mathsf T}=\mathbf B\mathbf A$, so the commutator must be antisymmetric and the anticommutator symmetric. Both are. Since $[\mathbf A,\mathbf B]\ne\mathbf 0$, the product $\mathbf A\mathbf B$ is not symmetric.

## Adjoint and Hermitian operators

If $\hat O|a\rangle=|b\rangle$, the **adjoint** $\hat O^\dagger$ is the operator that does the same job on bras: $\langle a|\hat O^\dagger=\langle b|$. Taking the inner product with any $|c\rangle$:

$$
\langle a|\hat O^\dagger|c\rangle=\langle b|c\rangle=\overline{\langle c|b\rangle}=\overline{\langle c|\hat O|a\rangle}.
\label{adjoint}
$$

So in an orthonormal basis $(O^\dagger)_{ij}=\overline{O_{ji}}$: **the matrix of the adjoint is the conjugate transpose.** Also $(\hat A\hat B)^\dagger=\hat B^\dagger\hat A^\dagger$.

!!! example "Checking the adjoint rule numerically"

    $\mathbf O=\begin{bmatrix}1&2i\\0&3\end{bmatrix}$, so $\mathbf O^\dagger=\begin{bmatrix}1&0\\-2i&3\end{bmatrix}$. With $|a\rangle=(1,i)$, $|b\rangle=(2,1)$: $\mathbf O\mathbf b=(2+2i,\,3)$ and $\langle a|\hat O|b\rangle=1\cdot(2+2i)+(-i)\cdot3=2-i$. On the other side, $\mathbf O^\dagger\mathbf a=(1,\,-2i+3i)=(1,i)$, so $\langle b|\hat O^\dagger|a\rangle=2+i$, whose conjugate is $2-i$.

An operator is **Hermitian** (self-adjoint) if $\hat O^\dagger=\hat O$, i.e. $O_{ij}=\overline{O_{ji}}$: real diagonal entries, mirror-image entries conjugate. Equivalently, $\langle a|\hat O|b\rangle=\overline{\langle b|\hat O|a\rangle}$ for all $a,b$. Setting $b=a$ shows that **every expectation value $\langle a|\hat O|a\rangle$ of a Hermitian operator is real**; this is why observables are Hermitian. Their eigenvalues are real and their eigenvectors can be chosen orthonormal ([[matrix-eigenvalue-problem]]). The three Pauli matrices and every real symmetric matrix are Hermitian.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Forgetting the conjugate.** $\langle a|b\rangle=\sum\bar a_ib_i$, and the bra of $c|a\rangle$ is $\bar c\langle a|$.
    - **Transposing without conjugating** (or the reverse). Bras are conjugate transposes; $\mathbf A^\dagger$ is conjugate *and* transposed.
    - **Reversing the index order.** $O_{ji}=\langle j|\hat O|i\rangle$: the image of $|i\rangle$ fills column $i$.
    - **Using $a_j=\langle j|a\rangle$ in a non-orthonormal basis.** It holds only when $\langle i|j\rangle=\delta_{ij}$.
    - **Treating $|a\rangle\langle b|$ as a number.** It is a matrix; $\langle b|a\rangle$ is the number.

## Where it leads

Switching between two orthonormal bases is a unitary transformation ([[change-of-basis]]); infinite-dimensional versions, with integrals in place of sums, are [[orthonormal-functions-and-operators]]. Hermitian eigenvalue problems are [[matrix-eigenvalue-problem]], and the bra-ket algebra of qubits starts in [[qubits-and-the-bloch-sphere]].

## Check yourself

1. Normalise $(1,\ 1+i,\ i)$.
2. Write the adjoint of $\begin{bmatrix}2&1-i\\3i&4\end{bmatrix}$. Is the matrix Hermitian?
3. With $|\pm\rangle=\tfrac1{\sqrt2}(1,\pm1)$, check that $|+\rangle\langle+|+|-\rangle\langle-|=\mathbf I$.
4. Using $O_{ij}=\langle i|\hat O|j\rangle$ in the basis $|+\rangle,|-\rangle$, find the matrix of $\hat\sigma_z$.
5. Show from the definition that $\langle a|a\rangle$ is real and non-negative, and that $\langle a|\hat H|a\rangle$ is real when $\hat H$ is Hermitian.
6. Show that $[\hat A,\hat B]^\dagger=[\hat B^\dagger,\hat A^\dagger]$, and deduce that the commutator of two Hermitian operators is anti-Hermitian.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\|\cdot\|^2=1+2+1=4$, so the unit vector is $\tfrac12(1,\ 1+i,\ i)$.
2. $\begin{bmatrix}2&-3i\\1+i&4\end{bmatrix}$. Not Hermitian: the $(1,2)$ entry $1-i$ is not the conjugate of the $(2,1)$ entry $3i$.
3. $\tfrac12\begin{bmatrix}1&1\\1&1\end{bmatrix}+\tfrac12\begin{bmatrix}1&-1\\-1&1\end{bmatrix}=\mathbf I$.
4. $\langle+|\hat\sigma_z|+\rangle=\langle-|\hat\sigma_z|-\rangle=0$ and $\langle+|\hat\sigma_z|-\rangle=\langle-|\hat\sigma_z|+\rangle=1$, so the matrix is $\begin{bmatrix}0&1\\1&0\end{bmatrix}$: $\sigma_z$ in the $\pm$ basis looks like $\sigma_x$ in the standard basis.
5. $\langle a|a\rangle=\sum|a_i|^2\ge0$. For Hermitian $\hat H$, $\langle a|\hat H|a\rangle=\overline{\langle a|\hat H|a\rangle}$, so it equals its own conjugate and is real.
6. $(\hat A\hat B-\hat B\hat A)^\dagger=\hat B^\dagger\hat A^\dagger-\hat A^\dagger\hat B^\dagger=[\hat B^\dagger,\hat A^\dagger]$. For Hermitian $\hat A,\hat B$ this is $[\hat B,\hat A]=-[\hat A,\hat B]$.

</details>

## Summary

- Complex length and inner product conjugate the first factor: $\|\mathbf z\|^2=\mathbf z^\dagger\mathbf z$, $\langle a|b\rangle=\mathbf a^\dagger\mathbf b=\overline{\langle b|a\rangle}$.
- Ket = column, bra = conjugate row; $\langle a|b\rangle$ is a number, $|a\rangle\langle b|$ a rank-one matrix.
- Orthonormal basis: $a_j=\langle j|a\rangle$ and $\sum_j|j\rangle\langle j|=\mathbf 1$; each $|j\rangle\langle j|$ is a projector.
- Matrix elements $O_{ji}=\langle j|\hat O|i\rangle$; products of operators multiply matrices.
- Adjoint = conjugate transpose; Hermitian operators have real expectation values.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.1.1 and 1.1.4, pp. 2-12, Eqs. (1.1)-(1.61), Ex. 1.1-1.2 (kets, bras, completeness, operator matrices, adjoint and Hermitian operators). Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.5, pp. 312-319 (complex vectors, length and inner product with conjugation, the conjugate transpose $\mathbf A^{\mathsf H}$, Hermitian matrices).

The commutator example is the one of Szabo Ex. 1.2, recomputed; the symmetry check compares with Szabo Ex. 1.4(d). The complex-vector examples, the $|u\rangle,|v\rangle$ basis, the $\sigma_x$ construction and the adjoint check are this note's own. All numbers come from `Claude outputs/part0_strang_batch4.py` (section D).
