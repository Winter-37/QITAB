The mathematics the rest of the notebook uses, collected in one place so that physics chapters can cite a result instead of re-deriving it. The chapters are ordered as the subject is learned: linear algebra and calculus first, then vector calculus, series and complex analysis, then differential equations, numerical error, probability, optimization, tensors and groups. The main references are Arfken and Weber's *Mathematical Methods for Physicists*, Strang's *Linear Algebra and Its Applications* (for Chapters 1 and 2 and the linear-algebra parts of Chapters 5, 7 and 10), Griffiths, Sakurai and Nielsen–Chuang, with additions labelled where they go beyond those books. The notes of this part are written for a beginner: each idea is first worked by hand on a small example, and each note ends with exercises (answers hidden) and a summary.

## What this part is about

Quantum mechanics is linear algebra in a complex vector space plus the analysis needed for infinite-dimensional spaces of functions. This part covers both:

- **Linear equations and vector spaces** (Chapter 1): vectors and dot products, linear equations and Gaussian elimination, matrix algebra, the LU factorization, inverses and transposes, band matrices and conditioning, vector spaces and the four fundamental subspaces, orthogonality and least squares, Dirac notation and change of basis, determinants.
- **Eigenvalues and matrix decompositions** (Chapter 2): eigenvalues and eigenvectors, diagonalization and powers, difference equations and Markov matrices, the Hermitian eigenvalue problem, functions of matrices, the spectral theorem, similarity and the Jordan form, positive definite matrices, congruence and the generalized eigenproblem $\mathbf A\mathbf x=\lambda\mathbf M\mathbf x$, the singular value decomposition and the pseudoinverse, minimum principles and the Rayleigh quotient, commutator series, the exponential parametrization of unitary matrices, and a summary table of all factorizations.
- **Calculus** (Chapter 3): functions, limits and continuity, differential and integral calculus in one and several variables, matrix calculus and eigenvalue derivatives, the calculus of variations and functional derivatives.
- **Vector calculus** (Chapter 4): scalars and vectors, gradient, divergence and curl, the theorems of Gauss and Stokes, the Laplacian and vector identities, curvilinear coordinates.
- **Series and expansions** (Chapter 5): convergence, power series, Taylor and binomial expansions, Fourier series and transforms, asymptotic and operator series. Its introduction lists every expansion in the notebook.
- **Complex analysis** (Chapter 6): complex numbers, analytic functions and Cauchy's theorem, Laurent series and residues, and the Laplace transform.
- **Differential equations** (Chapter 7): first- and second-order ODEs, PDEs and separation of variables, the Frobenius method, Sturm–Liouville theory, the special functions (Hermite, Legendre, Laguerre, spherical Bessel), and eigenfunction expansions.
- **Numerical methods** (Chapter 8): floating point, cancellation, truncation and conditioning; interpolation and finite differences; Gaussian quadrature; ODE integrators and velocity Verlet.
- **Probability and statistics** (Chapter 9): expectation values, error analysis and propagation of uncertainty, and how many samples an estimate needs.
- **Optimization** (Chapter 10): constrained stationary points, Lagrange multipliers and the KKT conditions, the envelope theorem, and the Lagrangian (adjoint) method for derivatives of nonvariational energies.
- **Composite systems** (Chapter 11): tensor products, the partial trace, the Schmidt decomposition, and rotational averages of Cartesian tensors.
- **Symmetry** (Chapter 12): finite groups, representations and characters.

## Why it is here

The physics chapters are easier to read when the mathematics is already familiar. Their key steps are often a single theorem used without comment:

- Hartree–Fock is a generalized eigenvalue problem, and the orthogonalizer is $\mathbf S^{-1/2}$.
- Orbital rotations are exponentials of anti-Hermitian matrices.
- The coupled-cluster equations rest on a Baker–Campbell–Hausdorff expansion.
- Geometry optimization and vibrational analysis are a second-order Taylor expansion of the energy.
- Every Coulomb integral uses $\nabla^2(1/r) = -4\pi\delta(\mathbf r)$ and the Legendre expansion of $1/r_{12}$.
- Quantization is the termination of a power series.
- Kramers–Kronig relations and damped response functions are contour integration.
- The DMET bath is a singular value decomposition.
- The cost of VQE is set by sampling statistics.

Collecting these results here also makes conventions explicit: Fourier sign and normalization, Laguerre polynomial normalization, the physics convention for spherical angles, and Kronecker-product index ordering. Different books disagree on all of them.

## The storyline

| Chapter | Topic | Used most in |
|---|---|---|
| 1 | Linear equations, matrices, vector spaces, orthogonality, determinants | Everything; above all response equations and gradients (Part 4, Chapter 15), bases and orthogonalization (Part 4, Chapter 3), Slater determinants (Part 4, Chapter 2) |
| 2 | Eigenvalues and matrix decompositions | Everything; above all Part 4, Chapters 3, 5, 7 and 9 |
| 3 | Calculus, matrix calculus, variational calculus | Everything; analytic gradients and DFT in Part 4 |
| 4 | Vector calculus | Electromagnetism (Part 1), kinetic energy and Coulomb operators, densities and currents |
| 5 | Series and expansions | Perturbation theory, Fourier methods, response functions, asymptotics; Part 2, Chapters 2, 3 and 10 |
| 6 | Complex analysis | Fourier and Green's-function methods, Kramers–Kronig, response theory (Part 4, Chapter 16) |
| 7 | Differential equations and special functions | Part 2, Chapters 2, 4 and 10; basis functions in Part 4, Chapter 4 |
| 8 | Numerical error, quadrature, ODE integrators | Every worked example; integral and DFT grids; molecular dynamics; Part 7 |
| 9 | Probability, statistics and error analysis | Part 2, Chapter 1; measurement cost in Parts 5 and 6 |
| 10 | Constrained optimization and the Lagrangian method | Hartree–Fock and Kohn–Sham equations, orbital optimization, analytic gradients (Part 4, Chapters 3, 7, 8 and 15) |
| 11 | Tensor products, tensors and tensor decompositions | Many-particle states, RDMs, qubits, embedding, isotropic averages; integral factorization and DMRG |
| 12 | Group theory: finite groups, the symmetric group, Lie groups | Symmetry labels, symmetry orbitals and selection rules in Parts 2–4; spin adaptation and CSF counts; orbital rotations; the Pauli group in Part 5 |

## How to read it

For a first pass, read Chapter 1 (Stage A at least), the core of Chapter 2 and Chapters 3–5 before Part 2, and Chapter 4 before Part 1's electromagnetism. Treat the rest as a reference to open when a physics note points to it; the **Needs** line of every chapter introduction says which mathematics it uses.
