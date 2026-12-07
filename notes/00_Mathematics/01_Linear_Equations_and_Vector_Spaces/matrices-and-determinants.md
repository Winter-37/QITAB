---
id: matrices-and-determinants
title: Determinants and their properties
summary: The determinant of a square matrix is fixed by three rules: det I = 1, a row exchange flips the sign, and det is linear in each row separately. All other properties follow from these. Equal rows or a zero row give 0, row operations change nothing, and a triangular matrix gives the product of its diagonal. det A = ± the product of the pivots, and det A ≠ 0 exactly when A is invertible. Also det AB = det A det B, det Aᵀ = det A and det A⁻¹ = 1/det A. Geometrically, |det A| is the area or volume scaling of the transformation and the sign records orientation. Equal rows give zero, which is the Pauli principle for Slater determinants, and det(A − λI) = 0 is the secular equation.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, determinant, matrices, pivots, product-rule, volume, orientation, secular-equation, slater-determinant, singular-matrix, strang]
prerequisites: [lu-factorization-and-row-exchanges, inverses-and-transposes, linear-transformations]
related: [determinant-formulas-cofactors-and-cramers-rule, slater-determinants, matrix-eigenvalue-problem, eigenvalues-and-eigenvectors, huckel-molecular-orbital-theory, change-of-basis, gram-schmidt-and-qr-factorization, dirac-notation]
key: pivot-product
order: 220
date: 2026-12-07
---

## Introduction

A square matrix carries $n^2$ numbers. The **determinant** compresses them into one number, and that number answers a surprising range of questions. Is the matrix invertible? By what factor does the transformation stretch areas and volumes? Does it turn space inside out? For which values of $\lambda$ does $\mathbf A-\lambda\mathbf I$ become singular, which is how eigenvalues are found?

**Why it matters in chemistry.** Two uses dominate. First, a many-electron wave function must change sign when two electrons are exchanged. A **Slater determinant** of orbitals does this automatically, because exchanging two rows of a determinant flips its sign, and it vanishes when two electrons occupy the same spin-orbital, because a determinant with two equal rows is zero: the Pauli principle. Second, energy levels in Hückel theory or any linear variational method come from the **secular equation** $\det(\mathbf H-E\mathbf S)=0$.

**The familiar picture.** For a $2\times2$ matrix the determinant is $ad-bc$, and $|ad-bc|$ is the area of the parallelogram spanned by the two columns. A transformation that doubles every length in the plane multiplies areas by 4, so its determinant is 4. A reflection keeps areas but flips the plane over, and its determinant is $-1$. A projection squashes the plane onto a line, and its determinant is 0.

**How this note gets there.** Rather than start from a big formula (that is [[determinant-formulas-cofactors-and-cramers-rule]]), this note defines the determinant by three simple rules, as Strang does, and derives everything else from them: the effect of elimination, the product of pivots, the invertibility test, the product and transpose rules, and the geometric meaning. It ends with the two chemistry applications.

## Three defining rules

The determinant $\det\mathbf A$ (also written $|\mathbf A|$) of an $n\times n$ matrix is the number with these three properties:

1. **$\det\mathbf I=1$.**
2. **Exchanging two rows changes the sign.**
3. **The determinant is linear in each row separately** (the other rows fixed):
   $$
   \begin{vmatrix}a+a'&b+b'\\c&d\end{vmatrix}=\begin{vmatrix}a&b\\c&d\end{vmatrix}+\begin{vmatrix}a'&b'\\c&d\end{vmatrix},\qquad
   \begin{vmatrix}ta&tb\\c&d\end{vmatrix}=t\begin{vmatrix}a&b\\c&d\end{vmatrix}.
   $$

For $n=2$, $\det\begin{bmatrix}a&b\\c&d\end{bmatrix}=ad-bc$ has all three properties. With $\mathbf A=\begin{bmatrix}3&1\\2&4\end{bmatrix}$, $\det\mathbf A=12-2=10$; exchanging the rows gives $2-12=-10$; replacing row 1 by $(4,1)=(3,1)+(1,0)$ gives $14=10+\begin{vmatrix}1&0\\2&4\end{vmatrix}=10+4$.

Rule 3 does **not** say $\det(\mathbf A+\mathbf B)=\det\mathbf A+\det\mathbf B$ (only one row may change at a time: $\det(\mathbf A+\mathbf I)=18$, not $10+1$), nor $\det(t\mathbf A)=t\det\mathbf A$ (every row gets a factor $t$, so $\det(t\mathbf A)=t^n\det\mathbf A$; $\det(2\mathbf A)=40$ for the $2\times2$ example).

## Seven consequences

Each follows from the rules above, using the earlier consequences.

4. **Two equal rows give $\det\mathbf A=0$.** Exchanging them changes the sign (rule 2) but not the matrix, so $\det\mathbf A=-\det\mathbf A$.
5. **Subtracting a multiple of one row from another leaves $\det\mathbf A$ unchanged.** By rule 3 the change is $-\ell$ times a determinant with two equal rows, which is zero by 4. *Elimination does not change the determinant.*
6. **A row of zeros gives $\det\mathbf A=0$.** Take $t=0$ in rule 3.
7. **A triangular matrix has $\det\mathbf A=a_{11}a_{22}\cdots a_{nn}$.** If the diagonal entries are nonzero, row operations (rule 5) clear the off-diagonal part without changing the determinant, and rule 3 factors out each diagonal entry, leaving $\det\mathbf I=1$. If a diagonal entry is zero, elimination produces a zero row (rule 6).
8. **$\det\mathbf A=0$ exactly when $\mathbf A$ is singular.** Elimination with row exchanges gives $\mathbf P\mathbf A=\mathbf L\mathbf U$ ([[lu-factorization-and-row-exchanges]]). By rules 2, 5 and 7,
   $$
   \det\mathbf A=\pm\det\mathbf U=\pm\,d_1d_2\cdots d_n ,
   \label{pivot-product}
   $$
   **plus or minus the product of the pivots**, with $+$ for an even and $-$ for an odd number of row exchanges. A singular matrix has a zero pivot (a zero row in $\mathbf U$); an invertible one has $n$ nonzero pivots.
9. **The product rule: $\det(\mathbf A\mathbf B)=\det\mathbf A\,\det\mathbf B$.** If $\det\mathbf B=0$, $\mathbf B$ is singular and so is $\mathbf A\mathbf B$; both sides are 0. Otherwise consider $D(\mathbf A)=\det(\mathbf A\mathbf B)/\det\mathbf B$. It satisfies rule 1 ($D(\mathbf I)=1$). It satisfies rules 2 and 3, because exchanging or combining rows of $\mathbf A$ does the same to the rows of $\mathbf A\mathbf B$. A function with the three rules is the determinant, so $D(\mathbf A)=\det\mathbf A$.
   $$
   \det(\mathbf A\mathbf B)=\det\mathbf A\,\det\mathbf B .
   \label{product-rule}
   $$
10. **The transpose rule: $\det\mathbf A^{\mathsf T}=\det\mathbf A$.** From $\mathbf P\mathbf A=\mathbf L\mathbf U$, $\mathbf A^{\mathsf T}\mathbf P^{\mathsf T}=\mathbf U^{\mathsf T}\mathbf L^{\mathsf T}$; triangular matrices and their transposes have the same diagonal, and $\det\mathbf P^{\mathsf T}=\det\mathbf P=\pm1$ (since $\mathbf P^{\mathsf T}\mathbf P=\mathbf I$). Consequently **every rule for rows holds for columns too**.

Two more follow from Eq. [[#product-rule]]: $\det\mathbf A^{-1}=1/\det\mathbf A$ (from $\mathbf A\mathbf A^{-1}=\mathbf I$), and similar matrices have the same determinant, $\det(\mathbf B^{-1}\mathbf A\mathbf B)=\det\mathbf A$ ([[change-of-basis]]). For complex matrices, $\det\mathbf A^\dagger=\overline{\det\mathbf A}$.

!!! example "Determinants by elimination"

    $\mathbf A=\begin{bmatrix}2&1&1\\4&3&3\\8&7&9\end{bmatrix}$ eliminates to $\mathbf U=\begin{bmatrix}2&1&1\\0&1&1\\0&0&2\end{bmatrix}$ with no row exchange, so $\det\mathbf A=2\cdot1\cdot2=4$.

    $\mathbf B=\begin{bmatrix}0&1&2\\1&1&1\\2&3&5\end{bmatrix}$ needs one row exchange (rows 1 and 2), after which the pivots are $1,1,1$. So $\det\mathbf B=-1$.

    $\begin{bmatrix}1&2&3\\4&5&6\\7&8&9\end{bmatrix}$ has determinant 0: its rows are dependent ($(1,-2,1)$ is in its nullspace).

!!! example "Product and transpose"

    With $\mathbf A=\begin{bmatrix}3&1\\2&4\end{bmatrix}$ and $\mathbf B=\begin{bmatrix}1&2\\0&3\end{bmatrix}$: $\mathbf A\mathbf B=\begin{bmatrix}3&9\\2&16\end{bmatrix}$ and $\det(\mathbf A\mathbf B)=48-18=30=10\cdot3$. For the $3\times3$ matrix above, $\det\mathbf A^{\mathsf T}=4$, $\det\mathbf A^{-1}=\tfrac14$ and $\det(2\mathbf A)=2^3\cdot4=32$.

## Geometry: area, volume and orientation

The columns $(3,2)$ and $(1,4)$ of $\mathbf A=\begin{bmatrix}3&1\\2&4\end{bmatrix}$ span a parallelogram of area $|\det\mathbf A|=10$. Equivalently, the transformation $\mathbf x\mapsto\mathbf A\mathbf x$ ([[linear-transformations]]) maps the unit square onto that parallelogram, **multiplying every area by $|\det\mathbf A|$**. The sign says whether orientation is kept ($+$) or reversed ($-$): swapping the columns gives the same parallelogram but $\det=-10$.

![The matrix with columns (3, 2) and (1, 4) maps the unit square (blue) onto a parallelogram of area 10 (orange). Swapping the columns gives the same parallelogram traversed the other way: the area is still 10 but the determinant is −10, meaning the orientation is reversed.](determinant-as-area.png)

Why area obeys the three rules: the unit square has area 1 (rule 1); stretching one side by $t$ multiplies the area by $t$, and areas of parallelograms with a common side add (rule 3, as signed areas); and swapping two sides reverses orientation (rule 2). In $n$ dimensions, $|\det\mathbf A|$ is the volume of the box whose edges are the rows (or columns) of $\mathbf A$, and the volume scaling factor of the transformation. Hence:

- rotations have $\det=1$, reflections $\det=-1$, and every orthogonal matrix has $\det=\pm1$ (from $\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$);
- a projection onto a line or plane has $\det=0$ (it flattens volume);
- $|\det\mathbf A|=r_{11}r_{22}\cdots r_{nn}$ in $\mathbf A=\mathbf Q\mathbf R$ ([[gram-schmidt-and-qr-factorization]]): the volume is base times heights.

The same factor is the **Jacobian** of a change of variables in an integral ([[determinant-formulas-cofactors-and-cramers-rule]]).

## Two uses in chemistry

**The secular equation.** $\mathbf A\mathbf c=\mathbf 0$ has a solution $\mathbf c\ne\mathbf 0$ exactly when $\mathbf A$ is singular, i.e. $\det\mathbf A=0$ (consequence 8). For the eigenvalue problem $\mathbf H\mathbf c=E\mathbf c$, i.e. $(\mathbf H-E\mathbf I)\mathbf c=\mathbf 0$, nonzero coefficient vectors exist only for the $E$ with

$$
\det(\mathbf H-E\mathbf I)=0 .
$$

For ethylene in Hückel theory, $\mathbf H=\begin{bmatrix}\alpha&\beta\\\beta&\alpha\end{bmatrix}$ and

$$
\begin{vmatrix}\alpha-E&\beta\\\beta&\alpha-E\end{vmatrix}=(\alpha-E)^2-\beta^2=0\quad\Longrightarrow\quad E=\alpha\pm\beta
$$

([[huckel-molecular-orbital-theory]]; the general theory is [[eigenvalues-and-eigenvectors]] and [[matrix-eigenvalue-problem]]).

**Slater determinants and the Pauli principle.** For two electrons in orbitals $\phi_a,\phi_b$,

$$
\Psi(x_1,x_2)\propto\begin{vmatrix}\phi_a(x_1)&\phi_b(x_1)\\\phi_a(x_2)&\phi_b(x_2)\end{vmatrix}=\phi_a(x_1)\phi_b(x_2)-\phi_b(x_1)\phi_a(x_2).
$$

Exchanging the electrons exchanges the rows, so $\Psi$ changes sign (rule 2): the wave function is antisymmetric. If $\phi_a=\phi_b$, the two columns are equal and $\Psi=0$ (consequence 4 for columns): no two electrons in the same spin-orbital. Linearity in each column (rule 3) is what lets a determinant of orbitals be expanded in a basis set ([[slater-determinants]]).

## Matrix facts used alongside determinants

These identities, collected here for reference, are derived in the notes linked:

- $\operatorname{tr}(\mathbf A\mathbf B)=\operatorname{tr}(\mathbf B\mathbf A)$, so the trace, like the determinant, is the same for similar matrices ([[change-of-basis]]).
- $(\mathbf A\mathbf B)^{-1}=\mathbf B^{-1}\mathbf A^{-1}$ and $(\mathbf A\mathbf B)^\dagger=\mathbf B^\dagger\mathbf A^\dagger$ ([[inverses-and-transposes]], [[dirac-notation]]).
- If $\mathbf A$, $\mathbf B$ and $\mathbf A\mathbf B$ are all Hermitian, then $\mathbf A\mathbf B=(\mathbf A\mathbf B)^\dagger=\mathbf B\mathbf A$: they commute. The inverse of an invertible Hermitian matrix is Hermitian.
- For $2\times2$ matrices, $\mathbf A^{-1}=\dfrac1{ad-bc}\begin{bmatrix}d&-b\\-c&a\end{bmatrix}$ (the cofactor formula of [[determinant-formulas-cofactors-and-cramers-rule]]).
- A unitary matrix has $|\det\mathbf U|=1$, since $\det\mathbf U^\dagger\det\mathbf U=|\det\mathbf U|^2=1$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **$\det(\mathbf A+\mathbf B)=\det\mathbf A+\det\mathbf B$.** False; linearity is one row at a time.
    - **$\det(t\mathbf A)=t\det\mathbf A$.** False for $n>1$: it is $t^n\det\mathbf A$; in particular $\det(-\mathbf A)=(-1)^n\det\mathbf A$.
    - **Forgetting the sign of row exchanges** when multiplying pivots.
    - **Taking determinants of rectangular matrices.** Only square matrices have them ($\det(\mathbf A^{\mathsf T}\mathbf A)$ is fine; it is square).
    - **Computing large determinants by expansion.** Use elimination: about $n^3/3$ operations instead of $n!$ terms.
    - **Reading a tiny determinant as "nearly singular".** $\det(10^{-1}\mathbf I_{30})=10^{-30}$, yet that matrix is perfectly conditioned; closeness to singularity is measured by the condition number, not the determinant.

## Where it leads

Explicit formulas (the big formula with $n!$ terms, cofactor expansion, $\mathbf A^{-1}$ by cofactors, Cramer's rule, volumes and Jacobians) are [[determinant-formulas-cofactors-and-cramers-rule]]. The characteristic polynomial $\det(\mathbf A-\lambda\mathbf I)$ opens Chapter 2 ([[eigenvalues-and-eigenvectors]]), and determinants of orbitals are the building blocks of [[slater-determinants]].

## Check yourself

1. Find $\det\begin{bmatrix}1&2\\3&4\end{bmatrix}$ and $\det\begin{bmatrix}4&6\\2&3\end{bmatrix}$. Which matrix is singular?
2. Find the pivots and the determinant of $\begin{bmatrix}1&1&1\\1&2&2\\1&2&3\end{bmatrix}$.
3. If $\det\mathbf A=4$ for a $3\times3$ matrix, find $\det(-\mathbf A)$, $\det(2\mathbf A)$, $\det\mathbf A^{-1}$ and $\det(\mathbf A^{\mathsf T}\mathbf A)$.
4. Why is the determinant of a rank-one $3\times3$ matrix $\mathbf u\mathbf v^{\mathsf T}$ zero?
5. Show that if $\mathbf Q$ is orthogonal then $\det\mathbf Q=\pm1$. Which sign does a rotation have, and which a reflection?
6. A $3\times3$ Slater determinant has orbitals $\phi_a,\phi_b,\phi_c$ as columns and electrons $x_1,x_2,x_3$ as rows. What happens to it if electrons 1 and 3 are exchanged? If $\phi_c=2\phi_a-\phi_b$?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $4-6=-2$; $12-12=0$, so the second is singular (row 1 is twice row 2).
2. Elimination gives pivots $1,1,1$; $\det=1$.
3. $\det(-\mathbf A)=(-1)^3\cdot4=-4$; $\det(2\mathbf A)=8\cdot4=32$; $\det\mathbf A^{-1}=\tfrac14$; $\det(\mathbf A^{\mathsf T}\mathbf A)=4\cdot4=16$.
4. Its rank is 1 < 3, so it is singular (all rows are multiples of $\mathbf v^{\mathsf T}$).
5. $1=\det(\mathbf Q^{\mathsf T}\mathbf Q)=(\det\mathbf Q)^2$. Rotations have $+1$ (they can be reached continuously from $\mathbf I$); reflections have $-1$.
6. Exchanging rows 1 and 3 changes the sign. If the third column is a combination of the first two, the columns are dependent and the determinant is zero: linearly dependent orbitals give no state.

</details>

## Summary

- Defining rules: $\det\mathbf I=1$; row exchange flips the sign; linear in each row.
- Consequences: equal rows or a zero row give 0; row operations change nothing; triangular = product of the diagonal.
- $\det\mathbf A=\pm(\text{product of pivots})$; $\det\mathbf A\ne0\iff\mathbf A$ invertible.
- $\det\mathbf A\mathbf B=\det\mathbf A\det\mathbf B$, $\det\mathbf A^{\mathsf T}=\det\mathbf A$, $\det\mathbf A^{-1}=1/\det\mathbf A$, $\det(t\mathbf A)=t^n\det\mathbf A$.
- $|\det\mathbf A|$ = volume scaling; sign = orientation; orthogonal matrices have $\det=\pm1$.
- Secular equation $\det(\mathbf H-E\mathbf I)=0$; Slater determinants enforce antisymmetry and the Pauli principle.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 4.1, pp. 225-226 (the uses of determinants), and Sec. 4.2, pp. 227-235 (the three defining properties and their consequences: equal rows, row operations, zero rows, triangular matrices, singularity, the product of pivots, the product rule and its proof through $\det(\mathbf A\mathbf B)/\det\mathbf B$, the transpose rule). Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.1.2-1.1.3, pp. 5-9, Eqs. (1.20)-(1.40), Ex. 1.3-1.7 (matrix definitions, determinant properties, the condition for nontrivial solutions); the identities in "Matrix facts used alongside determinants" are those of Szabo Ex. 1.4.

This note replaces the earlier compact reference "Matrices and determinants" (same id); the matrix basics it held are now in [[matrix-multiplication-and-matrix-algebra]], [[inverses-and-transposes]] and [[dirac-notation]]. The examples and figure are this note's own. All numbers come from `Claude outputs/part0_strang_batch6.py` (section A), which also draws the figure.
