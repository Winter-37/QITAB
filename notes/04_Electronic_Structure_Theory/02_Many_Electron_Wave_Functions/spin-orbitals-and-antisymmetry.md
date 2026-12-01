---
id: spin-orbitals-and-antisymmetry
title: Spin orbitals and the antisymmetry principle
summary: Electron spin enters a nonrelativistic theory through two orthonormal spin functions α and β. Spatial orbitals times spin functions give spin orbitals, and many-electron wave functions must change sign when the space-spin coordinates of any two electrons are exchanged.
status: in-progress
kind: theory
level: introductory
tags: [basics, spin, pauli, antisymmetry, spin-orbitals]
prerequisites: [molecular-hamiltonian]
related: [slater-determinants, spin-operators, spin-adapted-configurations]
conventions: [ia-letters]
order: 10
date: 2026-11-03
---

## Introduction

The electronic Hamiltonian contains no reference to spin, yet spin decides how electrons fill orbitals and why there are at most two in each. Spin enters quantum chemistry through two ingredients: a spin label on every orbital, and one rule about how the wave function behaves when two electrons are exchanged.

**The familiar picture.** Every electron is "spin up" or "spin down". The Pauli exclusion principle says that two electrons cannot share all their quantum numbers, so an orbital holds two electrons of opposite spin.

**The result.** Each electron gets a spin coordinate and two orthonormal spin functions, $\alpha$ and $\beta$. A spatial orbital times a spin function is a **spin orbital**, the basic one-electron building block of all that follows. The Pauli principle in its general form, the **antisymmetry principle**, requires the many-electron wave function to change sign when the space and spin coordinates of any two electrons are interchanged. The familiar exclusion rule is one consequence of it.

**How this note gets there.** It introduces the spin functions, builds spatial and spin orbitals, and states the antisymmetry principle.

## Spin functions

The electronic Hamiltonian contains no spin. Spin is added by giving each electron a spin coordinate $\omega$ and two spin functions, $\alpha(\omega)$ (up) and $\beta(\omega)$ (down). Operationally all we need is that they are orthonormal and complete for one electron's spin:

$$
\int\mathrm d\omega\ \alpha^*(\omega)\alpha(\omega) = \int\mathrm d\omega\ \beta^*(\omega)\beta(\omega) = 1,
\qquad
\int\mathrm d\omega\ \alpha^*(\omega)\beta(\omega) = 0,
$$

or $\langle\alpha|\alpha\rangle = \langle\beta|\beta\rangle = 1$ and $\langle\alpha|\beta\rangle = 0$. The "integral" over $\omega$ is formal: it is a sum over the two spin states. One electron is then described by four coordinates,

$$
\mathbf x = \{\mathbf r,\omega\},
\qquad
\int\mathrm d\mathbf x \equiv \int\mathrm d\mathbf r\int\mathrm d\omega .
$$

## Spatial and spin orbitals

A **spatial orbital** $\psi_p(\mathbf r)$ is a one-electron wave function: $|\psi_p(\mathbf r)|^2\mathrm d\mathbf r$ is the probability of finding the electron in $\mathrm d\mathbf r$. The orbitals are taken orthonormal,

$$
\int\mathrm d\mathbf r\ \psi_p^*(\mathbf r)\psi_q(\mathbf r) = \delta_{pq}.
$$

In practice only a finite set $\{\psi_p\}_{p=1}^K$ is available, so results are "exact" only within the space it spans.

A **spin orbital** $\chi(\mathbf x)$ describes both the spatial distribution and the spin. From each spatial orbital one can form two,

$$
\chi(\mathbf x) = \psi(\mathbf r)\alpha(\omega)\quad\text{or}\quad\psi(\mathbf r)\beta(\omega).
$$

From $K$ spatial orbitals we get $2K$ spin orbitals:

$$
\chi_{2p-1}(\mathbf x) = \psi_p(\mathbf r)\alpha(\omega),
\qquad
\chi_{2p}(\mathbf x) = \psi_p(\mathbf r)\beta(\omega),
\qquad p = 1,\dots,K .
$$

These are orthonormal if the spatial orbitals are: the spin integral gives $\delta$ between spins, the spatial integral gives $\delta$ between orbitals,

$$
\langle\chi_p|\chi_q\rangle = \int\mathrm d\mathbf x\ \chi_p^*(\mathbf x)\chi_q(\mathbf x) = \delta_{pq}.
$$

!!! example "Different spatial orbitals for different spins"
    Take two orthonormal spatial sets $\{\psi_p^\alpha\}$ and $\{\psi_p^\beta\}$ that overlap each other, $\int\psi_p^{\alpha*}\psi_q^\beta\,\mathrm d\mathbf r = S_{pq}\ne0$. Form $\chi_{2p-1} = \psi_p^\alpha\alpha$ and $\chi_{2p} = \psi_p^\beta\beta$.

    - **Same spin.** $\langle\chi_{2p-1}|\chi_{2q-1}\rangle = \langle\psi_p^\alpha|\psi_q^\alpha\rangle\langle\alpha|\alpha\rangle = \delta_{pq}$, and likewise for $\beta$.
    - **Opposite spin.** $\langle\chi_{2p-1}|\chi_{2q}\rangle = S_{pq}\,\langle\alpha|\beta\rangle = 0$.

    So the $2K$ spin orbitals are orthonormal even though the spatial sets are not mutually orthogonal: the spin integral does the work. These are the **unrestricted** spin orbitals used in UHF (see [[spin-adapted-configurations]]).

## The antisymmetry principle

Because the Hamiltonian ignores spin, merely letting the wave function depend on $\omega$ changes nothing. The physics of spin enters through an extra postulate. **A many-electron wave function must be antisymmetric under exchange of the full coordinates (space and spin) of any two electrons:**

$$
\Phi(\mathbf x_1,\dots,\mathbf x_i,\dots,\mathbf x_j,\dots,\mathbf x_N) = -\,\Phi(\mathbf x_1,\dots,\mathbf x_j,\dots,\mathbf x_i,\dots,\mathbf x_N).
$$

This is the general form of the Pauli exclusion principle. It is an independent postulate: the exact wave function must both solve the Schrödinger equation and obey it.

Two consequences:

- **Probability density.** $|\Phi|^2$ is unchanged by exchanging two electrons, so electrons are indistinguishable.
- **Exclusion.** If $\Phi$ is built from orbitals, two electrons cannot occupy the same spin orbital. [[slater-determinants]] build in both properties automatically.

## Source

Szabo and Ostlund, *Modern Quantum Chemistry* (Dover, 1996; reprint of the revised first edition, McGraw-Hill, 1989), Sec. 2.1.3 and 2.2.1, pp. 45-47, Eqs. (2.19)-(2.27), Ex. 2.1.

Book items referred to in the text (Szabo): Ex. 2.1 (Different spatial orbitals for different spins).
