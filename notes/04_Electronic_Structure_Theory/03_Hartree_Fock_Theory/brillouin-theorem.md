---
id: brillouin-theorem
title: Brillouin's theorem and the Hartree-Fock Hamiltonian
summary: Singly excited determinants do not mix with the Hartree-Fock ground state because ⟨Ψ0|H|Ψ_i^a⟩ = f_ia = 0. The Hartree-Fock Hamiltonian H0 = Σ f(i) has every determinant as an eigenfunction with eigenvalue equal to a sum of orbital energies; the fluctuation potential V = H − H0 corrects the double counting.
status: in-progress
kind: derivation
level: intermediate
tags: [hartree-fock, brillouin, single-excitations, zeroth-order-hamiltonian, perturbation-theory]
prerequisites: [fock-operator, slater-condon-rules, excited-determinants]
related: [hartree-fock-equations, koopmans-theorem, spin-orbital-to-spatial-orbital, mp2, scf-second-order-and-stability]
order: 30
date: 2026-11-03
conventions: [ia-letters, antisymmetrized-integrals]
---

## Introduction

Once the Hartree–Fock determinant is found, the natural next step is to improve it by mixing in excited determinants. **Brillouin's theorem** says that single excitations alone do not help: they do not interact directly with the Hartree–Fock ground state.

**The familiar picture.** Variational optimization of orbitals should leave nothing to gain from small changes of those orbitals. A single excitation $i\to a$ is exactly such a small change: it mixes a bit of virtual orbital $a$ into occupied orbital $i$.

**The result.** The Hamiltonian matrix element between the Hartree–Fock determinant and any singly excited determinant equals the occupied–virtual element of the Fock operator, $f_{ia}$, and the Hartree–Fock equations make it zero. The leading correction to Hartree–Fock therefore comes from double excitations. The same construction defines the **Hartree–Fock Hamiltonian**, a sum of Fock operators, which has every determinant as an eigenfunction with eigenvalue equal to a sum of orbital energies. The difference between the true Hamiltonian and this sum, the **fluctuation potential**, is the starting point of Møller–Plesset perturbation theory.

**How this note gets there.** It proves the theorem from the Slater–Condon rules, defines the Hartree–Fock Hamiltonian, and identifies the fluctuation potential.

## Brillouin's theorem

For the Hartree-Fock determinant $|\Psi_0\rangle$ and any single excitation $|\Psi_i^a\rangle$, the Case 2 [[slater-condon-rules]] give

$$
\langle\Psi_0|\hat H|\Psi_i^a\rangle = \langle i|h|a\rangle + \sum_j^N\langle ij||aj\rangle = \langle\chi_i|f|\chi_a\rangle .
$$

Since $f|\chi_a\rangle = \varepsilon_a|\chi_a\rangle$ and $\langle\chi_i|\chi_a\rangle = 0$,

$$
\langle\Psi_0|\hat H|\Psi_i^a\rangle = 0 .
$$

**Singly excited determinants do not interact directly with the Hartree-Fock reference.**

**It is a stationarity condition.** Brillouin's theorem only needs the occupied-virtual block $f_{ia}$ to vanish, not $f$ to be diagonal. Read the other way, it characterizes the Hartree-Fock solution: rotating occupied into virtual orbitals, $\chi_i\to\chi_i + \kappa\chi_a$, changes the energy to first order by $2\,\mathrm{Re}\,\kappa\langle\Psi_0|\hat H|\Psi_i^a\rangle$. Stationarity of $E_0$ under all such rotations is the same as $f_{ia} = 0$. Gradient-based SCF solvers drive exactly this quantity to zero.

**Consequences.**

- **Truncated CI.** In CI on top of Hartree-Fock, singles enter the ground state only indirectly, through doubles. CISD has small singles amplitudes, and CIS gives no correlation to the ground state.
- **Second-order energy.** In MP2, the second-order energy contains only doubles.
- **One-particle properties.** For one-electron properties, singles matter more than their energy contribution suggests.

!!! example "Minimal-basis H₂"
    The only single excitations are ungerade or have $M_S\ne0$, so they vanish by symmetry anyway ([[minimal-basis-h2-model]]). Brillouin's theorem is the general statement that does not need symmetry.

## The Hartree-Fock Hamiltonian

Define the **Hartree-Fock (zeroth-order) Hamiltonian** as a sum of Fock operators:

$$
\hat H_0 = \sum_{i=1}^N f(i) = \sum_i\big[h(i) + v^{\text{HF}}(i)\big].
$$

**Every determinant is an eigenfunction.** $\hat H_0$ is a sum of one-electron operators that is symmetric under permutation of electron labels, so it commutes with antisymmetrization. Acting on each Hartree product of canonical spin orbitals gives the sum of their orbital energies:

$$
\hat H_0|\Psi_0\rangle = \Big(\sum_i\varepsilon_i\Big)|\Psi_0\rangle,
\qquad
\hat H_0|\Psi_{ij}^{ab}\rangle = \Big(\sum_k\varepsilon_k - \varepsilon_i - \varepsilon_j + \varepsilon_a + \varepsilon_b\Big)|\Psi_{ij}^{ab}\rangle .
$$

**The eigenvalue is not the Hartree-Fock energy.** As in [[fock-operator]], $\sum_i\varepsilon_i$ counts each electron pair twice.

## The fluctuation potential

Split the full Hamiltonian as

$$
\hat H = \hat H_0 + \hat V,
\qquad
\hat V = \sum_{i<j}r_{ij}^{-1} - \sum_i v^{\text{HF}}(i).
$$

$\hat V$ is the difference between the true instantaneous electron repulsion and its mean-field average.

**Expectation value.** With the rules for one- and two-electron operators,

$$
\langle\Psi_0|\hat V|\Psi_0\rangle = \tfrac12\sum_{ij}\langle ij||ij\rangle - \sum_{ij}\langle ij||ij\rangle = -\tfrac12\sum_{ij}\langle ij||ij\rangle .
$$

**Hartree-Fock energy.** Combining the two pieces,

$$
E_0 = \langle\Psi_0|\hat H_0|\Psi_0\rangle + \langle\Psi_0|\hat V|\Psi_0\rangle = \sum_i\varepsilon_i - \tfrac12\sum_{ij}\langle ij||ij\rangle .
$$

In perturbation language, $E_0^{(0)} = \sum_i\varepsilon_i$ and $E_0^{(1)} = -\tfrac12\sum_{ij}\langle ij||ij\rangle$. The Hartree-Fock energy is correct through first order. Correlation starts at second order. This partition defines Møller-Plesset perturbation theory.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 3.3.2-3.3.3, pp. 128-131, Eqs. (3.98)-(3.111), Ex. 3.7-3.8.

Book items referred to in the text (Szabo): Ch. 4 (Brillouin's theorem); Ex. 3.7 (The Hartree-Fock Hamiltonian); Ex. 3.8 (The fluctuation potential); Ch. 6 (The fluctuation potential).
