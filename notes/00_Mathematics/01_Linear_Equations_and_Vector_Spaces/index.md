Almost every calculation in this notebook ends in a system of linear equations.

## What this chapter is about

Once a basis is chosen, every operator becomes a matrix and every state a column of numbers. This chapter builds the first half of the linear algebra the rest of the notebook uses: vectors, linear equations and how to solve them, matrices and their algebra, vector spaces, orthogonality and determinants. The second half, eigenvalues and the matrix decompositions built on them, is [[matrix-eigenvalue-problem|Chapter 2]]. Both chapters follow the storyline of Strang's *Linear Algebra and Its Applications* and are written for a reader meeting the subject for the first time: every idea appears first on a small example worked by hand, then in general, then with its proof.

The chapter has four stages:

- **A. Linear equations and matrices.** Vectors and dot products; the row and column pictures of $\mathbf A\mathbf x=\mathbf b$; Gaussian elimination; matrix multiplication; the factorization $\mathbf P\mathbf A=\mathbf L\mathbf U$; inverses, transposes and symmetric matrices; band matrices and ill-conditioning.
- **B. Vector spaces.** Subspaces, the column space and the nullspace; the complete solution of $\mathbf A\mathbf x=\mathbf b$; independence, basis and dimension; the four fundamental subspaces; graphs and networks; linear transformations; sums, intersections and Kronecker products; Dirac notation and change of basis.
- **C. Orthogonality.** Orthogonal subspaces, projections, least squares, Gram–Schmidt and $\mathbf A=\mathbf Q\mathbf R$, orthonormal functions.
- **D. Determinants.** Properties, formulas, cofactors, Cramer's rule, volumes.

## Why it matters

Linear equations are the working core of quantum chemistry:

- **Response and gradients.** Coupled-perturbed Hartree–Fock, the Z-vector equations of analytic gradients and the Newton step of an optimizer are all $\mathbf A\mathbf x=\mathbf b$, solved by elimination or by iteration.
- **Bases.** Orbitals are linear combinations of basis functions. Whether a basis is linearly dependent, how many independent functions it contains and how to orthogonalize it are questions about rank, independence and Gram–Schmidt.
- **Least squares.** Fitting potential-energy surfaces, density fitting of integrals and extrapolations are least-squares problems, solved by projections.
- **Determinants.** Slater determinants are how many-electron wave functions obey the Pauli principle, and the determinant decides when the secular equations have nonzero solutions.
- **Numerical practice.** Sparse grid Hamiltonians, the cost of elimination and the danger of near-dependent bases are the practical side of the same theory.

## Where it is used later

- The eigenvalue chapter ([[matrix-eigenvalue-problem|Chapter 2]]), which needs elimination, inverses, subspaces and determinants.
- [[basis-orthogonalization|Löwdin and canonical orthogonalization]] and the [[rhf|Roothaan equations]] in Part 4, Chapter 3.
- [[slater-determinants|Slater determinants]] in Part 4, Chapter 2.
- Coupled-perturbed and Z-vector equations ([[cphf-closed-shell]], [[z-vector-method]]) in Part 4, Chapter 15.
- The numerical linear algebra of Part 7 ([[cholesky-and-generalized-eigenproblem|Cholesky factorization]], [[choosing-an-iterative-solver|iterative solvers]]).

## The main ideas, in order

1. **Vectors and combinations.** Vectors add and scale; the dot product gives lengths and angles.
2. **Two pictures of $\mathbf A\mathbf x=\mathbf b$.** Rows: hyperplanes meeting in a point. Columns: $\mathbf b$ as a combination of the columns of $\mathbf A$.
3. **Elimination.** Subtracting multiples of rows makes the system triangular; the pivots decide between one solution, none and infinitely many; the cost is about $n^3/3$.
4. **Matrix algebra.** $\mathbf A\mathbf B$ is defined by $(\mathbf A\mathbf B)\mathbf x=\mathbf A(\mathbf B\mathbf x)$; it is associative but not commutative, and elimination is a product of simple matrices.
5. **Factorization.** Elimination records itself as $\mathbf A=\mathbf L\mathbf U$ (with row exchanges $\mathbf P\mathbf A=\mathbf L\mathbf U$); solve with the factors, never with the inverse.
6. **Inverses and transposes.** Invertible means $n$ pivots; $(\mathbf A\mathbf B)^{-1}=\mathbf B^{-1}\mathbf A^{-1}$ and $(\mathbf A\mathbf B)^{\mathsf T}=\mathbf B^{\mathsf T}\mathbf A^{\mathsf T}$; symmetric matrices factor as $\mathbf L\mathbf D\mathbf L^{\mathsf T}$.
7. **Structure and conditioning.** Band matrices are cheap to eliminate; ill-conditioned problems cannot be solved accurately by any method.
8. **Subspaces and rank.** The column space and nullspace of $\mathbf A$ answer existence and uniqueness; the rank $r$ fixes the dimensions $r$, $n-r$, $r$, $m-r$ of the four fundamental subspaces, and row rank equals column rank.
9. **Representation.** A basis turns kets into columns and operators into matrices; a change between orthonormal bases is unitary.
10. **Function spaces.** A complete orthonormal set of functions behaves like a basis with infinitely many components.

## How to read it

**Path.** Stage A: [[vectors-dot-products-and-lengths]], [[geometry-of-linear-equations]], [[gaussian-elimination]], [[matrix-multiplication-and-matrix-algebra]], then [[matrices-and-determinants]] (a compact reference for matrix operations and determinants, to be rewritten for Stage D), [[lu-factorization-and-row-exchanges]], [[inverses-and-transposes]], [[band-matrices-and-the-second-difference-matrix]]. Stage B: [[vector-spaces-and-subspaces]], [[solving-ax-0-and-ax-b]], [[linear-independence-basis-and-dimension]], [[four-fundamental-subspaces]], then [[dirac-notation]] and [[change-of-basis]]. Stage C: [[orthonormal-functions-and-operators]]. The planned sections below fill the gaps between these, in the order listed.

**Needs.** Nothing beyond school algebra for Stage A. From Stage B on, complex numbers ([[complex-numbers]], Chapter 6) for the complex vectors of quantum mechanics.

**Leads to.** Chapter 2 (eigenvalues and matrix decompositions); Part 2 (operators and observables); Part 4, Chapters 2, 3 and 15; Part 7, Chapters 1 and 3.

**Core (first pass).** [[vectors-dot-products-and-lengths]], [[geometry-of-linear-equations]], [[gaussian-elimination]], [[matrix-multiplication-and-matrix-algebra]], [[lu-factorization-and-row-exchanges]], [[inverses-and-transposes]], [[vector-spaces-and-subspaces]], [[solving-ax-0-and-ax-b]], [[linear-independence-basis-and-dimension]], [[four-fundamental-subspaces]], [[dirac-notation]], [[change-of-basis]], [[orthonormal-functions-and-operators]].

**Deep (second pass).** [[band-matrices-and-the-second-difference-matrix]], [[matrices-and-determinants]].

**Checkpoint.** Solve a $3\times3$ system by elimination, write the steps as one matrix $\mathbf E$ with $\mathbf E\mathbf A=\mathbf U$, and read off $\mathbf L=\mathbf E^{-1}$ without inverting anything. Then invert the same matrix by Gauss–Jordan and check that solving with $\mathbf L$ and $\mathbf U$ gives the same answer as $\mathbf A^{-1}\mathbf b$. For a $3\times4$ matrix of rank 2, find $\mathbf R$, the complete solution of $\mathbf A\mathbf x=\mathbf b$, and a basis of each of the four fundamental subspaces, and check that their dimensions add up to 4 and 3.

**Source.** The new notes follow Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Chapters 1-4; the older notes follow Szabo–Ostlund and Nielsen–Chuang, as their Source sections say. The placement plan is `Claude outputs/strang-and-part0-beginner-plan.md`.

**Planned sections:** Graphs and networks; Linear transformations; Sums, intersections and Kronecker products; Orthogonal subspaces and complements; Projections and projection matrices; Least squares and the normal equations; Gram–Schmidt and QR factorization; Determinant formulas, cofactors and Cramer's rule.
