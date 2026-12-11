Electronic-structure theory is mostly linear algebra in disguise, and most of that linear algebra is the eigenvalue problem.

## What this chapter is about

Chapter 1 solved $\mathbf A\mathbf x=\mathbf b$. This chapter turns to the second central problem of linear algebra, $\mathbf A\mathbf x=\lambda\mathbf x$: the special directions that a matrix only stretches, and the stretching factors. Eigenvalues and eigenvectors diagonalize a matrix, and from the diagonal form follow powers and functions of matrices, the spectral theorem, positive definiteness and the singular value decomposition. Like Chapter 1, it follows Strang's *Linear Algebra and Its Applications* and is written for a first-time reader, with hand-worked examples before every general statement.

The chapter has three stages:

- **E. Eigenvalues.** Eigenvalues and eigenvectors of general matrices; diagonalization and powers; difference equations and Markov matrices; the Hermitian eigenvalue problem; functions of matrices; the spectral theorem and normal operators; similarity and the Jordan form.
- **F. Positive definite matrices and the SVD.** Tests for positive definiteness; congruence, the law of inertia and the generalized eigenproblem $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$; the polar and singular value decompositions; the pseudoinverse; minimum principles and the Rayleigh quotient.
- **G. Exponentials and the summary.** Commutator algebra and the Baker–Campbell–Hausdorff expansion; the exponential form of unitary matrices; a table of all matrix factorizations.

## Why it matters

The central equations of quantum chemistry are eigenvalue problems:

$$
\mathbf{F}\mathbf{C} = \mathbf{S}\mathbf{C}\boldsymbol\varepsilon \quad(\text{Hartree–Fock}),
\qquad
\mathbf{H}\mathbf{c} = E\,\mathbf{c} \quad(\text{CI}),
\qquad
\mathbf U = e^{\boldsymbol\kappa},\ \boldsymbol\kappa^\dagger = -\boldsymbol\kappa \quad(\text{orbital rotations}).
$$

Several recurring tricks are statements from this chapter:

- **Orthogonalization.** The overlap matrix is turned into the identity with $\mathbf S^{-1/2}$, a function of a matrix.
- **Orbital optimization.** Unitary rotations are parametrized by unconstrained anti-Hermitian generators.
- **Coupled cluster.** The similarity-transformed Hamiltonian is evaluated with the Baker–Campbell–Hausdorff series.
- **Natural orbitals and the DMET bath.** Both come from diagonalizing or decomposing a density matrix.
- **Stationary points.** Whether a geometry is a minimum or a transition state is decided by the signs of the Hessian's eigenvalues (positive definiteness).

Knowing which result is being used, and its conditions, is what makes those derivations readable.

## Where it is used later

- [[basis-orthogonalization|Löwdin and canonical orthogonalization]] and the [[rhf|Roothaan equations]] in Part 4, Chapter 3.
- [[orbital-rotations|Orbital rotations]] and the [[generalized-fock-matrix-and-orbital-hessian|orbital Hessian]] in Part 4, Chapter 7.
- [[coupled-cluster-second-quantization|Coupled cluster in second quantization]] (Part 4, Chapter 11), which needs the BCH expansion.
- [[natural-orbitals|Natural orbitals]] and the [[schmidt-decomposition-and-dmet-bath|DMET bath]], which use the eigen- and singular value decompositions.
- The resolvent $(z-\mathbf H)^{-1}$, the starting point of [[one-particle-greens-function|Green's functions]].
- The numerical eigensolvers of Part 7 ([[choosing-a-symmetric-eigensolver|dense]] and [[choosing-an-iterative-solver|iterative]]).

## The main ideas, in order

1. **Eigenvalues and eigenvectors.** $\det(\mathbf A-\lambda\mathbf I)=0$ gives the eigenvalues; their sum is the trace and their product the determinant.
2. **Diagonalization.** $n$ independent eigenvectors give $\mathbf A=\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$, so $\mathbf A^k=\mathbf S\boldsymbol\Lambda^k\mathbf S^{-1}$.
3. **The Hermitian eigenvalue problem.** Eigenvalues are real and eigenvectors can be chosen orthonormal, so a single unitary diagonalizes the matrix.
4. **Functions of matrices.** Diagonalize, apply $f$ to the eigenvalues, transform back: $f(\mathbf A)=\mathbf U f(\mathbf a)\mathbf U^\dagger$.
5. **Which operators can be diagonalized.** Exactly the normal ones ($\mathbf A\mathbf A^\dagger=\mathbf A^\dagger\mathbf A$) by a unitary; the rest come as close as the Jordan form allows. Powers $\mathbf A^k$ decide the fate of difference equations and Markov chains.
6. **Positive definiteness.** Positive eigenvalues, positive pivots and positive energies $\mathbf x^{\mathsf T}\mathbf A\mathbf x>0$ are the same property; congruence keeps the signs (law of inertia) and reduces $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$ to an ordinary problem; the lowest eigenvalue minimises the Rayleigh quotient.
7. **Every matrix has an SVD.** $\mathbf A=\mathbf U\boldsymbol\Sigma\mathbf V^\dagger$, with the polar decomposition and the pseudoinverse as consequences.
8. **Unitary matrices as exponentials.** Every unitary matrix is $e^{\mathbf X}$ with $\mathbf X$ anti-Hermitian, and the commutator series give $e^{\mathbf A}\mathbf B e^{-\mathbf A}$.

## How to read it

**Path.** Stage E: [[eigenvalues-and-eigenvectors]], [[diagonalization-and-powers-of-a-matrix]], [[difference-equations-and-markov-matrices]], [[matrix-eigenvalue-problem]], [[functions-of-matrices]], [[spectral-decomposition-and-normal-operators]], [[similarity-and-the-jordan-form]]. Stage F: [[positive-definite-matrices]], [[congruence-law-of-inertia-and-generalized-eigenproblem]], [[polar-and-singular-value-decompositions]], [[pseudoinverse-and-the-svd-subspaces]], [[minimum-principles-and-the-rayleigh-quotient]]. Stage G: [[baker-campbell-hausdorff]], [[unitary-matrices-exponential-logarithm]], [[matrix-factorizations-summary]].

**Needs.** Chapter 1: elimination and inverses, subspaces and independence, orthogonality, determinants and Dirac notation. Complex numbers ([[complex-numbers]], Chapter 6) for complex eigenvalues.

**Leads to.** Part 2 (operators and observables), Part 4, Chapters 3, 5, 7 and 9, and the eigensolvers of Part 7, Chapters 1 and 3.

**Core (first pass).** [[eigenvalues-and-eigenvectors]], [[diagonalization-and-powers-of-a-matrix]], [[matrix-eigenvalue-problem]], [[functions-of-matrices]], [[positive-definite-matrices]], [[congruence-law-of-inertia-and-generalized-eigenproblem]], [[polar-and-singular-value-decompositions]], [[minimum-principles-and-the-rayleigh-quotient]], [[matrix-factorizations-summary]].

**Deep (second pass).** [[difference-equations-and-markov-matrices]], [[spectral-decomposition-and-normal-operators]], [[similarity-and-the-jordan-form]], [[pseudoinverse-and-the-svd-subspaces]], [[baker-campbell-hausdorff]], [[unitary-matrices-exponential-logarithm]].

**Checkpoint.** Find the eigenvalues and eigenvectors of a non-symmetric $2\times2$ matrix, write it as $\mathbf S\boldsymbol\Lambda\mathbf S^{-1}$ and compute its tenth power. Diagonalize a $2\times2$ Hermitian matrix by hand. Then build $\mathbf S^{-1/2}$ for a two-function overlap matrix, solve $\mathbf F\mathbf c=E\mathbf S\mathbf c$ for the same pair, and check with the five tests that $\mathbf S$ is positive definite. Finally compute the SVD of a $2\times2$ matrix from $\mathbf A^{\mathsf T}\mathbf A$ and its pseudoinverse.

**Source.** The new notes follow Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Chapters 5-6 and Appendices B-C; the existing notes follow Szabo–Ostlund, Nielsen–Chuang, Jørgensen–Simons and Helgaker–Jørgensen–Olsen, as their Source sections say. The placement plan is `Claude outputs/strang-and-part0-beginner-plan.md`.

**Planned sections:** none; all 15 sections are written.
