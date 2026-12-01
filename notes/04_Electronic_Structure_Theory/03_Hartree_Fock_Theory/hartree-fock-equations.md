---
id: hartree-fock-equations
title: Derivation of the Hartree-Fock equations
summary: Minimize the energy of a single determinant over its spin orbitals with orthonormality constraints (Lagrange multipliers ε_ji). Functional variation gives f|χ_i⟩ = Σ_j ε_ji|χ_j⟩; a unitary rotation of the occupied orbitals diagonalizes ε and gives the canonical equations f|χ_i⟩ = ε_i|χ_i⟩.
status: in-progress
kind: derivation
level: intermediate
tags: [hartree-fock, variational, lagrange-multipliers, functional-derivative, canonical-orbitals]
prerequisites: [fock-operator, slater-condon-rules, variational-principle]
related: [rhf, uhf, brillouin-theorem, change-of-basis]
order: 20
date: 2026-11-03
conventions: [ia-letters, chemists-integrals]
---

## Introduction

The simplest approximate wave function for $N$ electrons is a single Slater determinant. **Hartree–Fock theory** asks which determinant is best, in the sense of lowest energy, and answers with a set of one-electron equations. It is the foundation of almost every method that follows.

**The familiar picture.** In the orbital picture of atoms and molecules, each electron moves in its own orbital, feeling the nuclei and an average field from all the other electrons. The orbitals and the field must agree with each other: the field is made by electrons in the orbitals, and the orbitals are shaped by the field.

**The result.** Minimizing the energy of a determinant over its spin orbitals, while keeping them orthonormal, gives the **Hartree–Fock equations**. Each occupied orbital is an eigenfunction of one effective one-electron operator, the **Fock operator**. Strictly, the minimization gives a more general equation with a matrix of Lagrange multipliers. Because a determinant is unchanged by mixing its occupied orbitals among themselves, that matrix can always be diagonalized, leaving the **canonical** form $f\chi_i = \varepsilon_i\chi_i$ with orbital energies $\varepsilon_i$.

**How this note gets there.** It states the minimization problem, sets up the Lagrangian with orthonormality constraints, takes its first variation, and transforms to canonical orbitals.

## Problem

Find the single determinant $|\Psi_0\rangle = |\chi_1\cdots\chi_i\cdots\chi_N\rangle$ with the lowest energy

$$
E_0[\{\chi_i\}] = \langle\Psi_0|\hat H|\Psi_0\rangle = \sum_i^N\langle i|h|i\rangle + \tfrac12\sum_{i,j}^N\big([ii|jj] - [ij|ji]\big),
$$

subject to $\langle\chi_i|\chi_j\rangle = \delta_{ij}$. The energy expression assumes orthonormal spin orbitals ([[slater-condon-rules]]), so the constraint is needed for consistency. $E_0$ is a **functional**: a number that depends on functions.

## Functional variation

For a functional $E[\tilde\Phi]$, change the function by an arbitrary small amount, $\tilde\Phi\to\tilde\Phi + \delta\tilde\Phi$, and expand:

$$
E[\tilde\Phi + \delta\tilde\Phi] = E[\tilde\Phi] + \delta E + \mathcal O(\delta\tilde\Phi^2).
$$

$\delta E$, the part linear in $\delta\tilde\Phi$, is the first variation. A stationary point has $\delta E = 0$ for every allowed $\delta\tilde\Phi$.

**Linear-variation check.** With $\tilde\Phi = \sum_p c_p\Psi_p$ and $E = \langle\tilde\Phi|\hat H|\tilde\Phi\rangle - E(\langle\tilde\Phi|\tilde\Phi\rangle - 1)$, requiring $\delta E = 0$ for arbitrary $\delta c_p^*$ gives $\sum_q H_{pq}c_q = E c_p$, the [[linear-variation-method]].

## Lagrangian

Introduce one multiplier per constraint:

$$
\mathcal L[\{\chi_i\}] = E_0[\{\chi_i\}] - \sum_{i,j}^N\varepsilon_{ji}\big(\langle i|j\rangle - \delta_{ij}\big).
$$

$\mathcal L$ is real, and $\langle i|j\rangle^* = \langle j|i\rangle$. Taking the complex conjugate of the constraint sum therefore shows the multipliers form a Hermitian matrix, $\varepsilon_{ji} = \varepsilon_{ij}^*$.

## First variation

Vary every occupied spin orbital, $\chi_i\to\chi_i + \delta\chi_i$, and keep first-order terms:

$$
\delta\mathcal L = \sum_i^N\langle\delta\chi_i|h|\chi_i\rangle
+ \sum_{i,j}^N\big([\delta\chi_i\chi_i|\chi_j\chi_j] - [\delta\chi_i\chi_j|\chi_j\chi_i]\big)
- \sum_{i,j}^N\varepsilon_{ji}\langle\delta\chi_i|\chi_j\rangle
+ \text{c.c.} = 0 .
$$

The factor $\tfrac12$ of the two-electron term disappears because varying either orbital of a pair gives the same contribution. Rewrite the two-electron terms with the [[fock-operator]] pieces $\mathcal J_j$ and $\mathcal K_j$:

$$
\delta\mathcal L = \sum_i^N\int\mathrm d\mathbf x_1\ \delta\chi_i^*(1)\Big[h(1)\chi_i(1) + \sum_j^N\big(\mathcal J_j(1) - \mathcal K_j(1)\big)\chi_i(1) - \sum_j^N\varepsilon_{ji}\chi_j(1)\Big] + \text{c.c.} = 0 .
$$

$\delta\chi_i^*$ is arbitrary, so the bracket vanishes for each $i$:

$$
f(1)\,\chi_i(1) = \sum_j^N\varepsilon_{ji}\,\chi_j(1),
\qquad i = 1,\dots,N .
$$

## Canonical form

Rotate the occupied spin orbitals by a unitary $\mathbf U$:

$$
\chi_i' = \sum_j\chi_j U_{ji}.
$$

**The determinant is unchanged up to a phase.** Write the $N\times N$ matrix $\mathbf A$ with $A_{ni} = \chi_i(n)$ (electron $n$, orbital $i$). Then $\mathbf A' = \mathbf{AU}$ and $|\Psi_0'\rangle = \det(\mathbf U)\,|\Psi_0\rangle$ with $|\det\mathbf U| = 1$ ([[matrices-and-determinants]]).

**$f$ is unchanged.** $\sum_j\mathcal J_j$ and $\sum_j\mathcal K_j$ depend only on $\sum_j\chi_j(2)\chi_j^*(2')$, which is invariant under unitary mixing ([[change-of-basis]]).

**The multipliers transform as a matrix.** $\boldsymbol\varepsilon' = \mathbf U^\dagger\boldsymbol\varepsilon\mathbf U$. Because $\boldsymbol\varepsilon$ is Hermitian, $\mathbf U$ can be chosen to make it diagonal.

The **canonical spin orbitals** then satisfy

$$
f|\chi_i\rangle = \varepsilon_i|\chi_i\rangle .
$$

They are delocalized and have definite symmetry, and their eigenvalues have the Koopmans interpretation ([[koopmans-theorem]]). Other unitary choices, such as localized orbitals, give the same energy and wave function but no orbital energies.

## What has been obtained

- **Infinitely many eigenfunctions.** The canonical equation has infinitely many solutions in a complete space. The $N$ with lowest $\varepsilon$ are occupied, giving the lowest energy among single determinants in typical cases, though the aufbau choice is not guaranteed to be the global minimum. The rest are virtuals.
- **Stationary, not necessarily minimal.** The derivation gives a stationary point of $E_0$. Whether it is a minimum, and whether lower solutions exist when spin or spatial constraints are relaxed, is a stability question (see [[h2-dissociation-rhf-uhf]]).
- **Finite basis.** In a basis of $K$ spatial functions the equations become matrix equations: [[rhf]] (Roothaan) for closed shells and [[uhf]] (Pople-Nesbet) for unrestricted spin orbitals.
- **Hartree-Fock limit.** As the basis approaches completeness, the energy approaches the Hartree-Fock limit. This is still above the exact energy by the correlation energy.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 3.2, pp. 115-123, Eqs. (3.24)-(3.70), Ex. 3.2-3.3.

Book items referred to in the text (Szabo): Ex. 3.2 (Lagrangian); Eq. 3.40 (Lagrangian); Ex. 3.3 (First variation).
