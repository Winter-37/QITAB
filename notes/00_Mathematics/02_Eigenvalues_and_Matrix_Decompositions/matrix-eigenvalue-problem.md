---
id: matrix-eigenvalue-problem
title: The Hermitian matrix eigenvalue problem
summary: Hermitian operators (and real symmetric matrices) have real eigenvalues and orthonormal eigenvectors, so a single unitary U diagonalizes them, U†OU = diag(ω); for real symmetric S this is the spectral theorem S = QΛQᵀ. Proofs of reality and orthogonality, Schmidt orthogonalization of degenerate eigenvectors, the column picture OU = Uω, the secular determinant, the closed-form 2×2 Jacobi rotation, a complex Hermitian 2×2 and the 3×3 second-difference matrix worked by hand, and how libraries actually do it.
status: in-progress
kind: derivation
level: introductory
tags: [basics, linear-algebra, eigenvalues, diagonalization, hermitian, symmetric-matrix, spectral-theorem, jacobi, secular-equation, strang]
prerequisites: [eigenvalues-and-eigenvectors, diagonalization-and-powers-of-a-matrix, dirac-notation, change-of-basis]
related: [matrices-and-determinants, functions-of-matrices, spectral-decomposition-and-normal-operators, positive-definite-matrices, minimum-principles-and-the-rayleigh-quotient, linear-variation-method, jacobi-eigenvalue-method]
key: spectral
order: 40
date: 2026-12-11
---

## Introduction

Multiplying a vector by a matrix usually changes its direction. For a few special vectors it does not: the matrix only stretches them by some factor. These are the **eigenvectors**, and the stretching factors are the **eigenvalues** ([[eigenvalues-and-eigenvectors]]). A general matrix can have complex eigenvalues, too few eigenvectors, or eigenvectors at awkward angles ([[diagonalization-and-powers-of-a-matrix]]). The matrices of quantum mechanics are better behaved. Observables are **Hermitian**, and for them none of these problems occur. In quantum mechanics this is the central computation: the allowed energies of a molecule are the eigenvalues of its Hamiltonian matrix, and the eigenvectors are its states.

**The familiar picture.** Stretch a rubber sheet along one direction. Arrows along that direction or perpendicular to it keep pointing the same way, only longer or unchanged; every other arrow is turned. Those two special directions are the eigenvectors of the stretch.

**The result.** For a Hermitian matrix, the kind that represents an observable, the eigenvalues are always real and the eigenvectors can be chosen orthonormal. Collecting the eigenvectors as columns gives a unitary matrix $\mathbf U$ that makes the original matrix diagonal, $\mathbf U^\dagger\mathbf O\mathbf U$: in the basis of its eigenvectors, an observable is as simple as it can be. The eigenvalues are the roots of the **secular determinant** $\det(\mathbf O-\omega\mathbf 1)=0$, and the $2\times2$ case can be solved in closed form.

**How this note gets there.** It states the problem, proves the properties of Hermitian matrices, shows diagonalization as a unitary transformation, states the real symmetric case as $\mathbf S=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ with two worked examples, sets up the secular determinant, solves the $2\times2$ case, and says how computers do it.

## Statement

A ket $|\alpha\rangle$ is an eigenvector of $\hat O$ with eigenvalue $\omega_\alpha$ if

$$
\hat O|\alpha\rangle = \omega_\alpha|\alpha\rangle,
\qquad \langle\alpha|\alpha\rangle = 1 .
$$

Throughout, $\hat O$ is **Hermitian**, $\langle a|\hat O|b\rangle = \langle b|\hat O|a\rangle^*$.

## Properties of Hermitian operators

**1. Eigenvalues are real.** Set $a=b=\alpha$ in the Hermiticity condition: $\langle\alpha|\hat O|\alpha\rangle = \langle\alpha|\hat O|\alpha\rangle^*$. The left side is $\omega_\alpha$, the right side $\omega_\alpha^*$, so $\omega_\alpha = \omega_\alpha^*$.

**2. Eigenvectors with different eigenvalues are orthogonal.** The adjoint of $\hat O|\beta\rangle = \omega_\beta|\beta\rangle$ is $\langle\beta|\hat O = \omega_\beta\langle\beta|$ (using $\hat O^\dagger=\hat O$, $\omega_\beta$ real). Close the first equation (for $\alpha$) with $\langle\beta|$ and the second with $|\alpha\rangle$, and subtract:

$$
(\omega_\alpha - \omega_\beta)\langle\beta|\alpha\rangle = 0 .
$$

So $\langle\beta|\alpha\rangle = 0$ whenever $\omega_\alpha\ne\omega_\beta$.

**3. Degenerate eigenvectors can be made orthogonal.** If $\hat O|1\rangle = \omega|1\rangle$ and $\hat O|2\rangle = \omega|2\rangle$, any combination $x|1\rangle + y|2\rangle$ has the same eigenvalue. Let both be normalized with real overlap $S = \langle1|2\rangle \ne 0$ ($0<|S|<1$). **Schmidt orthogonalization:** keep $|\mathrm I\rangle = |1\rangle$ and take $|\mathrm{II}'\rangle = |1\rangle + c|2\rangle$ with $c = -1/S$ so that $\langle\mathrm I|\mathrm{II}'\rangle = 1 + cS = 0$. Normalizing,

$$
|\mathrm{II}\rangle = (S^{-2}-1)^{-1/2}\left(|1\rangle - S^{-1}|2\rangle\right).
$$

Check: $\langle\mathrm{II}'|\mathrm{II}'\rangle = 1 + 2cS + c^2 = 1 - 2 + S^{-2} = S^{-2}-1$. The book takes $S$ real. For complex $S$ the general Gram-Schmidt step is $|\mathrm{II}\rangle \propto |2\rangle - |1\rangle\langle1|2\rangle$, normalized by $(1-|S|^2)^{-1/2}$; for real $S$ it is the same vector as above up to sign.

Hence the eigenvectors of a Hermitian operator form an orthonormal set, $\langle\alpha|\beta\rangle = \delta_{\alpha\beta}$, and in that basis the operator is diagonal, $\langle\beta|\hat O|\alpha\rangle = \omega_\alpha\delta_{\alpha\beta}$.

## Diagonalization as a unitary transformation

Given $O_{ij} = \langle i|\hat O|j\rangle$ in an orthonormal basis, we want the orthonormal basis $\{|\alpha\rangle\}$ in which $\hat O$ is diagonal. By [[change-of-basis]] the two matrices are related by $\boldsymbol\Omega = \mathbf U^\dagger\mathbf{OU}$, so the task is to find unitary $\mathbf U$ with

$$
\mathbf U^\dagger\mathbf O\mathbf U = \boldsymbol\omega = \operatorname{diag}(\omega_1,\dots,\omega_N).
$$

An $N\times N$ Hermitian matrix therefore has $N$ eigenvalues (counted with degeneracy).

**Column picture.** Write the problem as $\mathbf O\mathbf c^\alpha = \omega_\alpha\mathbf c^\alpha$, with normalized, mutually orthogonal $\mathbf c^\alpha$: $\sum_i (c_i^\alpha)^*c_i^\beta = \delta_{\alpha\beta}$. Put the eigenvectors in the columns of $\mathbf U$, $U_{i\alpha} = c_i^\alpha$. Then the $N$ eigenvalue equations are one matrix equation, and orthonormality is unitarity:

$$
\mathbf{OU} = \mathbf U\boldsymbol\omega,
\qquad
\mathbf U^\dagger\mathbf U = \mathbf 1
\;\Longrightarrow\;
\mathbf U^\dagger\mathbf{OU} = \boldsymbol\omega .
$$

Column $\alpha$ of $\mathbf{OU} = \mathbf U\boldsymbol\omega$ reads $\sum_j O_{ij}U_{j\alpha} = U_{i\alpha}\omega_\alpha$, which is exactly $\mathbf O\mathbf c^\alpha = \omega_\alpha\mathbf c^\alpha$.

## The real symmetric case: $\mathbf S=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$

A real symmetric matrix is Hermitian, so its eigenvalues are real, its eigenvectors can be chosen real and orthonormal, and the unitary $\mathbf U$ becomes a real orthogonal matrix $\mathbf Q$ ($\mathbf Q^{\mathsf T}\mathbf Q=\mathbf I$). Compared with a general diagonalization $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$, the inverse is just the transpose. This is the **spectral theorem**:

$$
\mathbf S=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}=\lambda_1\mathbf q_1\mathbf q_1^{\mathsf T}+\lambda_2\mathbf q_2\mathbf q_2^{\mathsf T}+\dots+\lambda_n\mathbf q_n\mathbf q_n^{\mathsf T}.
\label{spectral}
$$

The second form writes $\mathbf S$ as a combination of projections $\mathbf q_i\mathbf q_i^{\mathsf T}$ onto perpendicular lines ([[projections-and-projection-matrices]]), weighted by the eigenvalues. The general version for normal operators is [[spectral-decomposition-and-normal-operators]].

!!! example "The second-difference matrix"

    $\mathbf K_3=\begin{bmatrix}2&-1&0\\-1&2&-1\\0&-1&2\end{bmatrix}$ has eigenvalues $2-\sqrt2,\ 2,\ 2+\sqrt2$ ([[eigenvalues-and-eigenvectors]]). Its eigenvectors, normalised, are perpendicular, and
    $$
    \mathbf Q=\begin{bmatrix}\tfrac12&\tfrac1{\sqrt2}&\tfrac12\\\tfrac1{\sqrt2}&0&-\tfrac1{\sqrt2}\\\tfrac12&-\tfrac1{\sqrt2}&\tfrac12\end{bmatrix},\qquad
    \mathbf K_3=\mathbf Q\begin{bmatrix}2-\sqrt2&&\\&2&\\&&2+\sqrt2\end{bmatrix}\mathbf Q^{\mathsf T}.
    $$

!!! example "A complex Hermitian $2\times2$"

    $\mathbf H=\begin{bmatrix}2&1-i\\1+i&3\end{bmatrix}$ equals its conjugate transpose. Trace 5 and determinant $6-|1-i|^2=4$ give $\omega=1$ and $\omega=4$, both real. Eigenvectors: $(1-i,\,-1)$ for 1 and $(1-i,\,2)$ for 4. Their inner product, with the conjugate on the first factor, is $(1+i)(1-i)+(-1)(2)=2-2=0$. Normalising (lengths $\sqrt3$ and $\sqrt6$) gives a unitary $\mathbf U$ with $\mathbf U^\dagger\mathbf H\mathbf U=\operatorname{diag}(1,4)$.

By contrast, a real **antisymmetric** matrix such as $\begin{bmatrix}0&2\\-2&0\end{bmatrix}$ has purely imaginary eigenvalues $\pm2i$, and an orthogonal (or unitary) matrix has eigenvalues of modulus 1. In all three cases the eigenvectors are orthogonal; only the location of the eigenvalues (real axis, imaginary axis, unit circle) differs.

## The secular determinant

$(\mathbf O - \omega\mathbf 1)\mathbf c = 0$ has a nonzero solution only if (see [[matrices-and-determinants]])

$$
|\mathbf O - \omega\mathbf 1| = 0 ,
$$

a polynomial of degree $N$ in $\omega$ whose roots are the eigenvalues. Each eigenvector then follows from the linear equations, up to a factor fixed by normalization. This route is useful by hand for $N=2$ or $3$; numerical codes never use it (see "Computational note").

## The 2x2 real symmetric case

Let $O_{12} = O_{21}$ (real).

### Via the secular equation

$$
\begin{vmatrix}O_{11}-\omega & O_{12}\\ O_{12} & O_{22}-\omega\end{vmatrix}
= \omega^2 - (O_{11}+O_{22})\,\omega + O_{11}O_{22} - O_{12}^2 = 0,
$$

$$
\omega_{\mp} = \tfrac12\left[O_{11}+O_{22} \mp \sqrt{(O_{22}-O_{11})^2 + 4O_{12}^2}\right].
$$

Special case $O_{11}=O_{22}=a$, $O_{12}=b$: $\omega = a\mp b$ (with $b>0$ the lower is $a-b$), with eigenvectors

$$
\omega = a-b:\ \ \mathbf c = 2^{-1/2}(1,-1)^{\mathsf T},
\qquad
\omega = a+b:\ \ \mathbf c = 2^{-1/2}(1,1)^{\mathsf T}.
$$

(The eigenvector equation for $a+b$ gives $ac_1 + bc_2 = (a+b)c_1$, so $c_1 = c_2$.)

**Without determinants.** Set $\mathbf c = (1, c)^{\mathsf T}$. The two equations are $O_{11} + O_{12}c = \omega$ and $O_{21} + O_{22}c = \omega c$. Eliminating $c = (\omega - O_{11})/O_{12}$ from the second gives back the same quadratic. The same trick finds the lowest root of a matrix by iteration, without forming a determinant.

### Via a rotation (Jacobi)

A real $2\times2$ orthogonal matrix has one free parameter. Take

$$
\mathbf U = \begin{pmatrix}\cos\theta & \sin\theta\\ \sin\theta & -\cos\theta\end{pmatrix},
\qquad \mathbf U^{\mathsf T}\mathbf U = \mathbf 1 \text{ for all } \theta .
$$

Then

$$
\mathbf U^{\mathsf T}\mathbf{OU} =
\begin{pmatrix}
O_{11}\cos^2\theta + O_{22}\sin^2\theta + O_{12}\sin2\theta &
\tfrac12(O_{11}-O_{22})\sin2\theta - O_{12}\cos2\theta\\
\tfrac12(O_{11}-O_{22})\sin2\theta - O_{12}\cos2\theta &
O_{11}\sin^2\theta + O_{22}\cos^2\theta - O_{12}\sin2\theta
\end{pmatrix}.
$$

The off-diagonal element vanishes for

$$
\theta_0 = \tfrac12\tan^{-1}\frac{2O_{12}}{O_{11}-O_{22}},
$$

and the eigenpairs are

$$
\omega_1 = O_{11}\cos^2\theta_0 + O_{22}\sin^2\theta_0 + O_{12}\sin2\theta_0,
\quad
\mathbf c^1 = \begin{pmatrix}\cos\theta_0\\ \sin\theta_0\end{pmatrix},
$$

$$
\omega_2 = O_{11}\sin^2\theta_0 + O_{22}\cos^2\theta_0 - O_{12}\sin2\theta_0,
\quad
\mathbf c^2 = \begin{pmatrix}\sin\theta_0\\ -\cos\theta_0\end{pmatrix}.
$$

!!! warning "Which root is the lower one"
    With $\theta_0$ taken from the principal branch $|\theta_0|\le\pi/4$, $\omega_1$ is the eigenvalue "connected" to $O_{11}$: it is the **larger** root when $O_{11}>O_{22}$ and the smaller one when $O_{11}<O_{22}$. Label the roots by value afterwards, not by subscript. If $O_{11} = O_{22}$ use $\theta_0 = \pm\pi/4$ (sign of $O_{12}$).

The **Jacobi method** for $N\times N$ matrices repeats such $2\times2$ rotations on the largest off-diagonal element until the matrix is diagonal to working precision (the classical variant; cyclic orders, convergence and cost are in [[jacobi-eigenvalue-method]]).

!!! example "Two 2x2 matrices"
    **$\mathbf A = \begin{pmatrix}3&1\\1&3\end{pmatrix}$.** Equal diagonal, so $\omega = 3\mp1$:
    $$
    \omega = 2:\ 2^{-1/2}(1,-1)^{\mathsf T}, \qquad \omega = 4:\ 2^{-1/2}(1,1)^{\mathsf T}.
    $$
    In the rotation route $O_{11}-O_{22} = 0$, so $\theta_0 = \pi/4$ and $\omega_1 = \tfrac32 + \tfrac32 + 1 = 4$, $\omega_2 = 2$.

    **$\mathbf B = \begin{pmatrix}3&1\\1&2\end{pmatrix}$.** Secular route:
    $$
    \omega^2 - 5\omega + 5 = 0
    \;\Rightarrow\;
    \omega = \frac{5\mp\sqrt5}{2} = 1.381966,\ 3.618034 .
    $$
    Rotation route: $\tan2\theta_0 = 2/(3-2) = 2$, so $\theta_0 = \tfrac12\tan^{-1}2 = 0.553574$ rad $= 31.7175^\circ$. Since $O_{11}>O_{22}$, $\omega_1 = 3.618034$ with $\mathbf c^1 = (0.850651, 0.525731)^{\mathsf T}$, and $\omega_2 = 1.381966$ with $\mathbf c^2 = (0.525731, -0.850651)^{\mathsf T}$. Check: $\omega_1+\omega_2 = 5 = \operatorname{tr}\mathbf B$ and $\omega_1\omega_2 = 5 = |\mathbf B|$. All values checked with `numpy.linalg.eigh`.

## Computational note

Expanding the characteristic polynomial is numerically unstable and costs far more than needed. Library routines reduce the matrix to tridiagonal form by orthogonal transformations and then diagonalize it, at $O(N^3)$ cost ([[householder-tridiagonalization]]). `numpy.linalg.eigh` calls LAPACK `dsyevd`/`zheevd` (divide and conquer). `scipy.linalg.eigh` defaults to `dsyevr`/`zheevr` (driver `"evr"`); see [[choosing-a-symmetric-eigensolver]] for the full map. Accuracy limits are in [[floating-point-and-eigenvalue-perturbation]]. For very large sparse matrices (CI), one uses iterative methods such as Davidson that only need matrix-vector products.

```python
import numpy as np
B = np.array([[3., 1.], [1., 2.]])
w, U = np.linalg.eigh(B)          # ascending eigenvalues, eigenvectors in columns
print(w)                          # [1.38196601 3.61803399]
print(np.allclose(U.T @ B @ U, np.diag(w)))   # True
```

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Using the plain transpose for complex vectors.** Orthogonality and normalisation use the conjugate: $\mathbf c^{\alpha\dagger}\mathbf c^\beta=\delta_{\alpha\beta}$.
    - **Expecting orthogonal eigenvectors from a non-symmetric matrix.** $\begin{bmatrix}4&1\\2&3\end{bmatrix}$ has eigenvectors $(1,1)$ and $(1,-2)$, not perpendicular.
    - **Assuming a degenerate eigenvector from a solver is "the" eigenvector.** Inside a degenerate eigenspace any orthonormal basis is valid; choose one with a second operator if labels matter.
    - **Labelling Jacobi-rotation roots by subscript.** Sort them by value.
    - **Solving large problems with the characteristic polynomial.** Use a library eigensolver.

## Where it leads

Functions of a Hermitian matrix follow directly from $\mathbf O=\mathbf U\boldsymbol\omega\mathbf U^\dagger$ ([[functions-of-matrices]]). The signs of the eigenvalues decide positive definiteness ([[positive-definite-matrices]]); the lowest eigenvalue is the minimum of the Rayleigh quotient, the basis of the variational method ([[minimum-principles-and-the-rayleigh-quotient]], [[linear-variation-method]]). With an overlap matrix the problem becomes $\mathbf F\mathbf C=\mathbf S\mathbf C\boldsymbol\varepsilon$ ([[congruence-law-of-inertia-and-generalized-eigenproblem]]).

## Check yourself

1. Find the eigenvalues and orthonormal eigenvectors of $\begin{bmatrix}3&4\\4&-3\end{bmatrix}$ and write it as $\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$.
2. Find the eigenvalues of the Hermitian matrix $\begin{bmatrix}1&i\\-i&1\end{bmatrix}$ and check that its eigenvectors are orthogonal.
3. Show that the eigenvalues of a real antisymmetric matrix are purely imaginary. (Hint: $i\mathbf A$ is Hermitian.)
4. For $\mathbf B=\begin{bmatrix}3&1\\1&2\end{bmatrix}$, check $\omega_1+\omega_2=\operatorname{tr}\mathbf B$ and $\omega_1\omega_2=\det\mathbf B$ with the values above.
5. Why can a real symmetric matrix not be defective?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. Trace 0 and determinant $-25$: $\lambda=\pm5$. Eigenvectors $(2,1)/\sqrt5$ for 5 and $(1,-2)/\sqrt5$ for $-5$; $\mathbf Q=\frac1{\sqrt5}\begin{bmatrix}2&1\\1&-2\end{bmatrix}$.
2. Trace 2, determinant $1-1=0$: $\lambda=0$ with $(-i,1)$ and $\lambda=2$ with $(i,1)$. Inner product $\overline{(-i)}\,i+1\cdot1=i\cdot i+1=0$.
3. If $\mathbf A^{\mathsf T}=-\mathbf A$ (real), then $(i\mathbf A)^\dagger=-i\mathbf A^{\mathsf T}=i\mathbf A$, so $i\mathbf A$ has real eigenvalues $\mu$, and $\mathbf A$ has eigenvalues $-i\mu$.
4. $3.618034+1.381966=5$ and $3.618034\times1.381966=5.000000$.
5. The unitary diagonalization $\mathbf U^\dagger\mathbf O\mathbf U=\boldsymbol\omega$ always exists for Hermitian $\mathbf O$, so there are always $n$ orthonormal (hence independent) eigenvectors.

</details>

## Summary

- Hermitian: real eigenvalues, orthogonal eigenvectors for distinct eigenvalues, orthonormal choice within degenerate eigenspaces.
- $\mathbf O\mathbf U=\mathbf U\boldsymbol\omega$ and $\mathbf U^\dagger\mathbf U=\mathbf 1$, so $\mathbf U^\dagger\mathbf O\mathbf U=\boldsymbol\omega$; real symmetric: $\mathbf S=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}=\sum\lambda_i\mathbf q_i\mathbf q_i^{\mathsf T}$.
- Eigenvalues from $\det(\mathbf O-\omega\mathbf 1)=0$ by hand; the $2\times2$ case also by a Jacobi rotation.
- Libraries: Householder tridiagonalization plus a tridiagonal solver, $O(N^3)$.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 1.1.6, pp. 15-21, Eqs. (1.72)-(1.107), Ex. 1.9-1.11.

The iteration trick is used later in Szabo and Ostlund.

Book items referred to in the text (Szabo): Ex. 1.9 (Diagonalization as a unitary transformation); Ex. 1.10 (Via the secular equation); Ex. 1.11 (Two 2x2 matrices).

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 5.5, pp. 312-324 (Hermitian, real symmetric, antisymmetric and unitary matrices; real eigenvalues and orthogonal eigenvectors; the spectral theorem $\mathbf S=\mathbf Q\boldsymbol\Lambda\mathbf Q^{\mathsf T}$ as a sum of projections). The $\mathbf K_3$ and complex Hermitian examples and the exercises were added in the December 2026 rewrite; their numbers come from `Claude outputs/part0_strang_ch2.py` (section D).
