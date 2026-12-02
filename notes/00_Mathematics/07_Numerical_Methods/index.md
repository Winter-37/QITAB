Numerical methods with their error estimates. Most quantities in this notebook are integrals, roots or interpolated values that cannot be found in closed form. Examples include the Boys function behind Gaussian integrals, the grids of density functional theory, and the turning points of WKB. This chapter starts with what limits every such calculation, the errors of floating-point arithmetic and of truncated formulas, and then builds the methods: interpolation, finite differences, quadrature, extrapolation and the integration of ordinary differential equations. Large linear-algebra problems such as iterative diagonalization belong to Part 7.

## What this chapter is about

A computed number carries two kinds of error:

- **round-off**, because every floating-point operation rounds to about 16 digits;
- **truncation**, because a formula approximates a limit (a derivative, an integral, an infinite series).

They behave in opposite ways as a step size shrinks, so there is a best step. On top of both, the **conditioning** of a problem decides how many digits any algorithm can keep, and the **stability** of an algorithm decides whether it keeps them.

## Why it matters

- **Energy differences cancel.** Reaction, binding and excitation energies are small differences of large totals, so absolute errors in the totals matter.
- **Finite differences have a floor.** Numerical gradients and Hessians, used to check analytic derivatives, cannot be more accurate than about $10^{-11}$ (central) or $10^{-8}$ (forward) in relative terms, and need tightly converged energies.
- **Integrals and trajectories are numerical.** DFT energies are sums over grid points, Coulomb integrals over Gaussians are Gaussian quadratures, and molecular dynamics is a long chain of integrator steps whose errors must stay bounded.
- **Near-linear dependence costs digits.** An ill-conditioned overlap matrix loses $\log_{10}\kappa$ digits, which is why basis sets are pruned by canonical orthogonalization.

## The main ideas, in order

1. **Floating point:** machine epsilon, rounding of every operation, comparisons with tolerances.
2. **Cancellation** and how to rewrite formulas to avoid it; compensated summation; conditioning and stability.
3. **Interpolation:** Lagrange and Newton forms, the interpolation error, the Runge phenomenon and Chebyshev nodes. Every rule below is built on it.
4. **Finite differences:** stencils from undetermined coefficients, second and mixed derivatives, the optimal step under round-off, the complex step.
5. **Quadrature:** Newton–Cotes rules, Gaussian quadrature from orthogonal polynomials, Golub–Welsch, Lebedev grids, product grids around atoms, Rys quadrature for Coulomb integrals.
6. **Richardson extrapolation:** the extrapolation table, observed order, Romberg integration, basis-set and zero-noise extrapolation.
7. **ODE integrators:** Euler methods and the convergence proof; Runge–Kutta methods, order conditions, stability functions and adaptive steps; linear multistep methods and Dahlquist's theorems; stiffness, implicit methods and the choice of a solver.
8. **Symplectic integration:** velocity Verlet, time reversibility, the shadow Hamiltonian, time-step limits, and energy drift in ab initio MD.

## How to read it

**Path.**

1. [[floating-point-and-numerical-error]]
2. [[polynomial-interpolation]]
3. [[finite-difference-derivatives]]
4. [[gaussian-quadrature]]
5. [[richardson-extrapolation]]
6. [[euler-methods-and-convergence]]
7. [[runge-kutta-methods]]
8. [[linear-multistep-methods]]
9. [[numerical-integration-of-odes]] (stiffness, implicit methods and choosing a solver)
10. [[velocity-verlet-and-symplectic-integration]]

**Needs.** Chapter 1 (matrices), Chapter 4 (Taylor series, for truncation errors) and Chapter 6 (orthogonal polynomials, first-order ODEs).

**Leads to.** Numerical solution of classical equations of motion (Part 1, Chapter 1), finite-difference checks of analytic gradients and finite-field properties (Part 4, Chapters 15 and 17), eigenvalue accuracy and backward stability in Part 7 ([[floating-point-and-eigenvalue-perturbation]]), molecular integrals and DFT grids (Part 4, Chapters 4 and 8), molecular dynamics, and the error estimates of every worked example.

**Planned sections:** Root finding; Splines and piecewise interpolation; Molecular integration grids (radial grids and atomic partitioning).
