---
id: change-of-basis
title: Change of basis and unitary transformations
summary: With the basis vectors in the columns of B, a vector v has coordinates c = B⁻¹v (v = Bc). A transformation whose matrix is A in the standard basis has the matrix B⁻¹AB in the new basis (a similarity transformation). The trace and determinant do not change, and a well-chosen basis (the eigenvectors) makes the matrix diagonal. For two orthonormal bases the change-of-basis matrix is unitary, U_iα = ⟨i|α⟩, so the inverse is just U† and operator matrices transform as Ω = U†OU. In a non-orthonormal basis such as atomic orbitals with overlap S, orthonormal combinations satisfy C†SC = I, and matrix elements transform as C†FC.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, change-of-basis, coordinates, similarity-transformation, unitary, basis-transformation, invariants, trace, determinant, overlap-matrix, molecular-orbitals, strang]
prerequisites: [linear-transformations, dirac-notation, inverses-and-transposes]
related: [eigenvalues-and-eigenvectors, similarity-and-the-jordan-form, matrix-eigenvalue-problem, orbital-rotations, basis-orthogonalization, rhf, unitary-matrices-exponential-logarithm, single-qubit-gates-and-rotations]
key: similarity
order: 160
date: 2026-12-07
---

## Introduction

The same vector has different coordinates in different coordinate systems: turn the axes, and the numbers describing an arrow change while the arrow does not. The same is true of a transformation: a projection onto a line is one geometric action, but its matrix is simple in one basis and cluttered in another. This note works out how coordinates and matrices change when the basis changes, and what does not change.

**Why it matters.** In quantum chemistry the "axes" are basis functions, and changing basis happens constantly: from atomic orbitals to molecular orbitals, from canonical to localized orbitals, from one qubit basis to another. The whole of Hartree–Fock and every diagonalization can be described as the search for the basis in which a matrix becomes diagonal.

**The familiar picture.** A map of a city can be drawn with north up or with the main street horizontal. The streets are the same; the grid labels change. Two numbers that do not depend on how the map is drawn, such as the distance between two crossings, are the kind of quantity that can carry physical meaning. For matrices, the trace and the determinant play that role.

**How this note gets there.** It finds coordinates in a new basis, derives the matrix of a transformation in a new basis ($\mathbf B^{-1}\mathbf A\mathbf B$) with examples where it becomes diagonal, proves that trace and determinant are invariant, specialises to orthonormal bases (unitary matrices, $\mathbf U^\dagger\mathbf O\mathbf U$) in Dirac notation, and ends with the non-orthonormal atomic-orbital basis of quantum chemistry.

## Coordinates in a new basis

Let $\mathbf b_1,\dots,\mathbf b_n$ be a basis of $\mathbb R^n$ (or $\mathbb C^n$) and put the basis vectors in the columns of $\mathbf B$. The coordinates $\mathbf c$ of a vector $\mathbf v$ in this basis are the numbers with $\mathbf v=c_1\mathbf b_1+\dots+c_n\mathbf b_n$, i.e.

$$
\mathbf v=\mathbf B\mathbf c,\qquad\mathbf c=\mathbf B^{-1}\mathbf v .
\label{coordinates}
$$

$\mathbf B$ is invertible because its columns are a basis ([[four-fundamental-subspaces]]). **$\mathbf B$ converts new coordinates into standard ones; $\mathbf B^{-1}$ goes the other way.**

!!! example "The vector (5, 1) in a skewed basis"

    $\mathbf b_1=(2,1)$, $\mathbf b_2=(1,1)$:
    $$
    \mathbf B=\begin{bmatrix}2&1\\1&1\end{bmatrix},\quad\mathbf B^{-1}=\begin{bmatrix}1&-1\\-1&2\end{bmatrix},\quad
    \mathbf c=\mathbf B^{-1}\begin{bmatrix}5\\1\end{bmatrix}=\begin{bmatrix}4\\-3\end{bmatrix}.
    $$
    Check: $4(2,1)-3(1,1)=(5,1)$. In the basis $(1,1)$, $(1,-1)$ the same vector has coordinates $(3,2)$.

![The vector v = (5, 1) drawn twice. Left: on the standard grid it is 5 steps along e₁ plus 1 along e₂. Right: on the skewed grid of b₁ = (2, 1) and b₂ = (1, 1) it is 4 b₁ followed by −3 b₂, so its coordinates are (4, −3).](same-vector-two-bases.png)

**Orthonormal bases make this easy.** If the columns of $\mathbf B$ are orthonormal, $\mathbf B$ is an orthogonal matrix $\mathbf Q$ (real) or a unitary matrix $\mathbf U$ (complex) with $\mathbf Q^{-1}=\mathbf Q^{\mathsf T}$, $\mathbf U^{-1}=\mathbf U^\dagger$. Then $\mathbf c=\mathbf U^\dagger\mathbf v$: each coordinate is an inner product, $c_j=\mathbf b_j^\dagger\mathbf v=\langle b_j|v\rangle$, as in [[dirac-notation]]. No linear system needs to be solved.

## The matrix of a transformation in a new basis

Let a linear transformation $T$ have matrix $\mathbf A$ in the standard basis ([[linear-transformations]]). To find its matrix in the basis $\mathbf B$, follow a vector given by its new coordinates $\mathbf c$:

1. convert to standard coordinates: $\mathbf B\mathbf c$;
2. apply $T$: $\mathbf A\mathbf B\mathbf c$;
3. convert back to new coordinates: $\mathbf B^{-1}\mathbf A\mathbf B\mathbf c$.

So the matrix of $T$ in the new basis is

$$
\mathbf A_{\text{new}}=\mathbf B^{-1}\mathbf A\mathbf B .
\label{similarity}
$$

Matrices related this way are called **similar**; they represent the same transformation in different bases. (Read right to left: $\mathbf B$ first, $\mathbf B^{-1}$ last.)

!!! example "A projection becomes diagonal"

    The projection onto the line $y=x$ and the reflection in it have, in the standard basis,
    $$
    \mathbf P=\frac12\begin{bmatrix}1&1\\1&1\end{bmatrix},\qquad\mathbf H=\begin{bmatrix}0&1\\1&0\end{bmatrix}.
    $$
    In the basis $\mathbf b_1=(1,1)$ (on the line) and $\mathbf b_2=(1,-1)$ (perpendicular), $\mathbf B=\begin{bmatrix}1&1\\1&-1\end{bmatrix}$ and
    $$
    \mathbf B^{-1}\mathbf P\mathbf B=\begin{bmatrix}1&0\\0&0\end{bmatrix},\qquad\mathbf B^{-1}\mathbf H\mathbf B=\begin{bmatrix}1&0\\0&-1\end{bmatrix}.
    $$
    This is visible without algebra: the column rule says column 1 is the image of $\mathbf b_1$ (kept: $\mathbf b_1$), column 2 the image of $\mathbf b_2$ (killed, or reversed).

!!! example "Same matrix, two bases"

    $\mathbf A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$. In the basis $(2,1),(1,1)$:
    $$
    \mathbf B^{-1}\mathbf A\mathbf B=\begin{bmatrix}2&0\\5&5\end{bmatrix}.
    $$
    In the basis $(1,1),(1,-2)$:
    $$
    \begin{bmatrix}1&1\\1&-2\end{bmatrix}^{-1}\mathbf A\begin{bmatrix}1&1\\1&-2\end{bmatrix}=\begin{bmatrix}5&0\\0&2\end{bmatrix}.
    $$
    The second basis is special: $\mathbf A(1,1)=(5,5)=5(1,1)$ and $\mathbf A(1,-2)=(2,-4)=2(1,-2)$. Each basis vector is only stretched, so the matrix is diagonal. Such vectors are **eigenvectors**, and finding them is the subject of [[eigenvalues-and-eigenvectors]].

**Not only for $\mathbb R^n$.** On polynomials of degree $\le2$, differentiation has the matrix $\begin{bmatrix}0&1&0\\0&0&2\\0&0&0\end{bmatrix}$ in the basis $1,t,t^2$. In the basis $1,\ 1+t,\ 1+t+t^2$ (columns of $\mathbf B$ in the old coordinates: $(1,0,0)$, $(1,1,0)$, $(1,1,1)$) it becomes $\mathbf B^{-1}\mathbf D\mathbf B=\begin{bmatrix}0&1&-1\\0&0&2\\0&0&0\end{bmatrix}$; check column 3: $\frac{d}{dt}(1+t+t^2)=1+2t=-1\cdot1+2(1+t)$.

## What does not change

Similar matrices share every property of the transformation itself. Two that are easy to compute:

**Trace** (sum of the diagonal). Since $\operatorname{tr}(\mathbf X\mathbf Y)=\operatorname{tr}(\mathbf Y\mathbf X)$,

$$
\operatorname{tr}(\mathbf B^{-1}\mathbf A\mathbf B)=\operatorname{tr}(\mathbf A\mathbf B\mathbf B^{-1})=\operatorname{tr}\mathbf A .
$$

**Determinant.** Since $\det(\mathbf X\mathbf Y)=\det\mathbf X\det\mathbf Y$ ([[matrices-and-determinants]]) and $\det\mathbf B^{-1}=1/\det\mathbf B$,

$$
\det(\mathbf B^{-1}\mathbf A\mathbf B)=\det\mathbf A .
$$

In the example, all three forms of $\mathbf A$ have trace 7 and determinant 10 (and $5+2=7$, $5\cdot2=10$). The eigenvalues themselves are also invariant ([[similarity-and-the-jordan-form]]); the rank is too, since $\mathbf B$ and $\mathbf B^{-1}$ are invertible.

## Orthonormal bases: unitary transformations in Dirac notation

Take two complete orthonormal bases of the same $N$-dimensional space, Latin labels for the first and Greek for the second:

$$
\langle i|j\rangle=\delta_{ij},\quad\sum_i|i\rangle\langle i|=\mathbf 1,\qquad
\langle\alpha|\beta\rangle=\delta_{\alpha\beta},\quad\sum_\alpha|\alpha\rangle\langle\alpha|=\mathbf 1 .
$$

**The transformation matrix is unitary.** Expand each new vector in the old basis by inserting the identity:

$$
|\alpha\rangle=\sum_i|i\rangle\langle i|\alpha\rangle=\sum_i|i\rangle\,U_{i\alpha},\qquad U_{i\alpha}\equiv\langle i|\alpha\rangle .
\label{unitary-transform}
$$

Column $\alpha$ of $\mathbf U$ holds the old coordinates of $|\alpha\rangle$: $\mathbf U$ plays the role of $\mathbf B$. Its entries are **overlaps** between old and new basis vectors. The inverse direction uses $\langle\alpha|i\rangle=\overline{\langle i|\alpha\rangle}=(\mathbf U^\dagger)_{\alpha i}$:

$$
|i\rangle=\sum_\alpha|\alpha\rangle\,(\mathbf U^\dagger)_{\alpha i}.
$$

Beware the index order: $\langle\alpha|i\rangle$ is **not** $U_{\alpha i}$. Orthonormality of the old basis gives

$$
\delta_{ij}=\langle i|j\rangle=\sum_\alpha\langle i|\alpha\rangle\langle\alpha|j\rangle=\sum_\alpha U_{i\alpha}(\mathbf U^\dagger)_{\alpha j}=(\mathbf U\mathbf U^\dagger)_{ij},
$$

and the same argument starting from $\langle\alpha|\beta\rangle=\delta_{\alpha\beta}$ gives $\mathbf U^\dagger\mathbf U=\mathbf 1$. So **two orthonormal bases are related by a unitary matrix**, whose elements are the overlaps between them; for real bases $\mathbf U$ is orthogonal. Unitary matrices preserve lengths and inner products, like rotations and reflections.

**How operator matrices transform.** With $O_{ij}=\langle i|\hat O|j\rangle$ and $\Omega_{\alpha\beta}=\langle\alpha|\hat O|\beta\rangle$, inserting the identity twice:

$$
\Omega_{\alpha\beta}=\sum_{ij}\langle\alpha|i\rangle\langle i|\hat O|j\rangle\langle j|\beta\rangle=\sum_{ij}(\mathbf U^\dagger)_{\alpha i}\,O_{ij}\,U_{j\beta},
$$

$$
\boldsymbol\Omega=\mathbf U^\dagger\mathbf O\mathbf U,\qquad\mathbf O=\mathbf U\boldsymbol\Omega\mathbf U^\dagger .
$$

This is Eq. [[#similarity]] with $\mathbf B=\mathbf U$ and $\mathbf B^{-1}=\mathbf U^\dagger$. For a Hermitian $\hat O$ one can always choose the new orthonormal basis so that $\boldsymbol\Omega$ is diagonal; finding that $\mathbf U$ is the [[matrix-eigenvalue-problem]].

!!! example "Qubit bases"

    The Hadamard matrix $\mathbf H=\tfrac1{\sqrt2}\begin{bmatrix}1&1\\1&-1\end{bmatrix}$ has as columns the kets $|\pm\rangle=\tfrac1{\sqrt2}(1,\pm1)$. It is unitary, and
    $$
    \mathbf H^\dagger\boldsymbol\sigma_z\mathbf H=\boldsymbol\sigma_x,\qquad\mathbf H^\dagger\boldsymbol\sigma_x\mathbf H=\boldsymbol\sigma_z :
    $$
    in the $\pm$ basis, $\sigma_z$ looks like $\sigma_x$ and vice versa. With the complex basis $|u\rangle=\tfrac1{\sqrt2}(1,i)$, $|v\rangle=\tfrac1{\sqrt2}(1,-i)$ as columns of $\mathbf U$, $\mathbf U^\dagger\boldsymbol\sigma_y\mathbf U=\begin{bmatrix}1&0\\0&-1\end{bmatrix}$: these are the eigenvectors of $\sigma_y$. Basis changes of a qubit are single-qubit gates ([[single-qubit-gates-and-rotations]]).

**Invariants again.** With $\mathbf U^{-1}=\mathbf U^\dagger$, the trace and determinant arguments above give $\operatorname{tr}\boldsymbol\Omega=\operatorname{tr}\mathbf O$ and $\det\boldsymbol\Omega=\det\mathbf O$.

!!! note "Where this shows up"

    Rotating molecular orbitals among themselves is exactly this transformation ([[orbital-rotations]]). Because a determinant is invariant (up to a phase) under a unitary mixing of its occupied orbitals, the Hartree–Fock energy and density do not depend on which orthonormal set spans the occupied space. This is the freedom used to reach the canonical Hartree–Fock equations.

## Non-orthonormal bases: atomic orbitals

Atomic-orbital basis functions $\chi_\mu$ are normalised but not orthogonal; their overlaps form the matrix $S_{\mu\nu}=\langle\chi_\mu|\chi_\nu\rangle$. Molecular orbitals are combinations $\phi_i=\sum_\mu\chi_\mu C_{\mu i}$, the coefficients of orbital $i$ forming column $i$ of $\mathbf C$. Two rules replace the orthonormal ones:

- the orbitals are orthonormal when $\langle\phi_i|\phi_j\rangle=\sum_{\mu\nu}\overline{C_{\mu i}}S_{\mu\nu}C_{\nu j}=\delta_{ij}$, i.e. $\mathbf C^\dagger\mathbf S\mathbf C=\mathbf I$ (not $\mathbf C^\dagger\mathbf C=\mathbf I$);
- matrix elements of an operator transform as $F^{\text{MO}}_{ij}=\langle\phi_i|\hat F|\phi_j\rangle=(\mathbf C^\dagger\mathbf F^{\text{AO}}\mathbf C)_{ij}$.

!!! example "A two-function model"

    Take $\mathbf S=\begin{bmatrix}1&\tfrac12\\\tfrac12&1\end{bmatrix}$ and model matrix elements $\mathbf F^{\text{AO}}=\begin{bmatrix}-1&-\tfrac34\\-\tfrac34&-1\end{bmatrix}$ (numbers chosen for illustration). The symmetric and antisymmetric combinations, normalised with $\mathbf S$, are
    $$
    \mathbf C=\begin{bmatrix}\tfrac1{\sqrt3}&1\\\tfrac1{\sqrt3}&-1\end{bmatrix},\qquad
    \mathbf C^{\mathsf T}\mathbf S\mathbf C=\mathbf I,\qquad
    \mathbf C^{\mathsf T}\mathbf F^{\text{AO}}\mathbf C=\begin{bmatrix}-\tfrac76&0\\0&-\tfrac12\end{bmatrix}.
    $$
    The bonding combination has the lower diagonal element, $(F_{11}+F_{12})/(1+S_{12})=-7/6$, and the antibonding one $(F_{11}-F_{12})/(1-S_{12})=-1/2$.

The transformation $\mathbf C^\dagger\mathbf F\mathbf C$ of *matrix elements* is not the similarity $\mathbf C^{-1}\mathbf F\mathbf C$ unless $\mathbf C^{-1}=\mathbf C^\dagger$, which needs an orthonormal starting basis. Turning the AO basis into an orthonormal one first ($\mathbf S^{-1/2}$ and related choices) is [[basis-orthogonalization]]; the Roothaan equations $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ are in [[rhf]].

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Using $\mathbf B$ where $\mathbf B^{-1}$ belongs.** $\mathbf v=\mathbf B\mathbf c$ (new to standard), $\mathbf c=\mathbf B^{-1}\mathbf v$ (standard to new); the new matrix is $\mathbf B^{-1}\mathbf A\mathbf B$, not $\mathbf B\mathbf A\mathbf B^{-1}$.
    - **Reading $\langle\alpha|i\rangle$ as $U_{\alpha i}$.** It is $\overline{U_{i\alpha}}=(\mathbf U^\dagger)_{\alpha i}$.
    - **Using $\mathbf U^\dagger$ as an inverse for a non-orthonormal basis.** Only orthonormal bases give unitary $\mathbf B$; otherwise solve with $\mathbf B$ or use $\mathbf S$.
    - **Normalising MO coefficients with $\mathbf C^\dagger\mathbf C$.** In an overlapping AO basis the condition is $\mathbf C^\dagger\mathbf S\mathbf C=\mathbf I$.
    - **Thinking a new matrix means a new operator.** Similar matrices describe the same transformation; trace, determinant, rank and eigenvalues agree.

## Where it leads

Choosing the basis that makes a matrix diagonal is diagonalization ([[eigenvalues-and-eigenvectors]]); when no such basis exists, the best possible is the Jordan form ([[similarity-and-the-jordan-form]]). Unitary matrices as exponentials of anti-Hermitian generators, the language of orbital rotations, are in [[unitary-matrices-exponential-logarithm]].

## Check yourself

1. Find the coordinates of $(3,4)$ in the basis $(1,2)$, $(2,1)$.
2. Find the matrix of the reflection in the line $y=x$ in the basis $(1,1)$, $(1,-1)$, first with $\mathbf B^{-1}\mathbf H\mathbf B$ and then with the column rule.
3. Show that $\operatorname{tr}(\mathbf B^{-1}\mathbf A\mathbf B)=\operatorname{tr}\mathbf A$ for $2\times2$ matrices without the cyclic rule, by checking it on $\mathbf A=\begin{bmatrix}4&1\\2&3\end{bmatrix}$ and $\mathbf B=\begin{bmatrix}2&1\\1&1\end{bmatrix}$. Then state the general reason.
4. Check that $\mathbf H^\dagger\boldsymbol\sigma_x\mathbf H=\boldsymbol\sigma_z$ for the Hadamard matrix.
5. For the two-function model above, check $\mathbf C^{\mathsf T}\mathbf S\mathbf C=\mathbf I$ for the first column, and explain why the first column is not a unit vector in the ordinary sense.
6. Two orthonormal bases of $\mathbb R^2$ are $\mathbf e_1,\mathbf e_2$ and $\mathbf f_1=(\cos\theta,\sin\theta)$, $\mathbf f_2=(-\sin\theta,\cos\theta)$. Write $U_{i\alpha}=\langle e_i|f_\alpha\rangle$ and check that it is orthogonal.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Solve $c_1(1,2)+c_2(2,1)=(3,4)$: $\mathbf c=(5/3,\ 2/3)$.
2. $\mathbf B^{-1}\mathbf H\mathbf B=\operatorname{diag}(1,-1)$. Column rule: $\mathbf H(1,1)=(1,1)$ gives column $(1,0)$; $\mathbf H(1,-1)=(-1,1)=-(1,-1)$ gives column $(0,-1)$.
3. $\mathbf B^{-1}\mathbf A\mathbf B=\begin{bmatrix}2&0\\5&5\end{bmatrix}$, trace $7=4+3$. In general $\operatorname{tr}(\mathbf X\mathbf Y)=\sum_{ij}x_{ij}y_{ji}=\operatorname{tr}(\mathbf Y\mathbf X)$, applied with $\mathbf X=\mathbf B^{-1}$, $\mathbf Y=\mathbf A\mathbf B$.
4. $\boldsymbol\sigma_x\mathbf H=\tfrac1{\sqrt2}\begin{bmatrix}1&-1\\1&1\end{bmatrix}$, and $\mathbf H^\dagger$ times this is $\tfrac12\begin{bmatrix}2&0\\0&-2\end{bmatrix}=\boldsymbol\sigma_z$.
5. $\tfrac13(1,1)\mathbf S(1,1)^{\mathsf T}=\tfrac13(1+\tfrac12+\tfrac12+1)=1$. Its ordinary length squared is $\tfrac23$: the two basis functions overlap, so the length of the orbital is not the length of its coefficient vector.
6. $\mathbf U=\begin{bmatrix}\cos\theta&-\sin\theta\\\sin\theta&\cos\theta\end{bmatrix}$ (column $\alpha$ = coordinates of $\mathbf f_\alpha$), and $\mathbf U^{\mathsf T}\mathbf U=\mathbf I$ because $\cos^2\theta+\sin^2\theta=1$.

</details>

## Summary

- Coordinates: $\mathbf v=\mathbf B\mathbf c$, $\mathbf c=\mathbf B^{-1}\mathbf v$; for an orthonormal basis $\mathbf c=\mathbf U^\dagger\mathbf v$.
- A transformation with matrix $\mathbf A$ has the matrix $\mathbf B^{-1}\mathbf A\mathbf B$ in the new basis; trace, determinant, rank and eigenvalues are unchanged.
- The eigenvector basis makes the matrix diagonal.
- Two orthonormal bases: $U_{i\alpha}=\langle i|\alpha\rangle$ is unitary, and $\boldsymbol\Omega=\mathbf U^\dagger\mathbf O\mathbf U$.
- Non-orthonormal AO basis: $\mathbf C^\dagger\mathbf S\mathbf C=\mathbf I$ for orthonormal MOs, and matrix elements transform as $\mathbf C^\dagger\mathbf F\mathbf C$.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.1.5, pp. 13-14, Eqs. (1.62)-(1.71), Ex. 1.8 (two orthonormal bases related by a unitary matrix, transformation of operator matrices, invariance of trace and determinant). Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.6, pp. 148-149 (the matrix of a projection and a reflection in a basis along and across the line, and $\mathbf S^{-1}\mathbf A\mathbf S$ for a change of basis), and Sec. 5.6, pp. 325-329 (similar matrices and change of basis as a similarity transformation).

The coordinate example and figure, the $2\times2$ examples, the polynomial basis, the qubit examples and the two-function AO model (illustrative numbers, not a computed molecule) are this note's own. All numbers come from `Claude outputs/part0_strang_batch4.py` (section E), which also draws the figure.
