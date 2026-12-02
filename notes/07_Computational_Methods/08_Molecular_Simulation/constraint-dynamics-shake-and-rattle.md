---
id: constraint-dynamics-shake-and-rattle
title: Constraint dynamics - holonomic bond constraints, Lagrange-multiplier forces, the SHAKE iteration, RATTLE velocities, degrees of freedom, and rigid versus stiff bonds in a triatomic liquid
summary: Bond vibrations are the fastest motions in a molecular model and set the time step. Replacing the stiffest bonds by rigid holonomic constraints removes them. The constraint forces are gradients of the constraint functions times Lagrange multipliers. In a Verlet step they appear as corrections along the old bond vectors, and the multipliers are fixed by requiring the new positions to satisfy the constraints. SHAKE solves this nonlinear system by sweeping through the constraints and linearizing each one in turn; RATTLE adds a second correction so that the velocities are tangent to the constraint surface, which makes the scheme a velocity-Verlet method that is symplectic and time-reversible. In a liquid of rigid Lennard-Jones triatomics the energy is conserved as well as in an atomic liquid at δt = 0.004τ, while the same molecules with harmonic bonds of comparable stiffness need about four times smaller steps. A constraint is not the stiff limit of a spring: the two give different equilibrium distributions.
status: in-progress
kind: algorithm
level: intermediate
tags: [constraint-dynamics, shake, rattle, settle, lincs, holonomic-constraints, lagrange-multipliers, rigid-molecules, bond-constraints, degrees-of-freedom, molecular-dynamics, time-step]
prerequisites: [molecular-dynamics-integrators, lagrangian-mechanics, lagrange-multipliers-and-kkt-conditions]
related: [multiple-time-step-integration, velocity-verlet-and-symplectic-integration, force-fields-and-model-potentials, statistical-ensembles-and-partition-functions]
key: shakeit
order: 30
date: 2026-12-02
---

## Introduction

In a molecular force field the bond-stretching terms are the stiffest: an O–H stretch has a period near 10 fs, against picoseconds for translation and rotation of whole molecules. A plain integrator must resolve the fastest motion, so a model with flexible bonds wastes most of its steps on vibrations that are often of no interest and are in any case quantum mechanical rather than classical at room temperature.

**The familiar picture.** [[lagrangian-mechanics]] handles a bead on a wire or a rigid pendulum either with generalized coordinates or with Cartesian coordinates plus **constraint forces**, the forces the wire or rod must exert, found with Lagrange multipliers. For a molecule with dozens of bonds, generalized coordinates are impractical; the Cartesian route is the one that generalizes.

**The result.** Bond lengths are fixed by **holonomic constraints** $\sigma_k(\mathbf r)=0$. In a Verlet step the constraint forces become corrections along the old bond vectors with unknown multipliers. **SHAKE** finds the multipliers iteratively so that the new positions satisfy every constraint; **RATTLE** also corrects the velocities so that they keep the bond lengths constant. The result is time-reversible and symplectic, and allows the time step set by the remaining, slower motions. The temperature must then be computed with the reduced number of **degrees of freedom**.

**How this note gets there.** It writes the constrained equations of motion, derives the SHAKE update and its iteration, adds the RATTLE velocity step, counts degrees of freedom, and discusses when constraints are appropriate. The examples compare rigid and flexible triatomics.

## Notation

- Atoms $a,b,\dots$ with masses $m_a$, positions $\mathbf r_a$, velocities $\mathbf v_a$, unconstrained forces $\mathbf f_a=-\nabla_aV$.
- Constraint $k$ fixes the distance between atoms $a$ and $b$ at $d_k$: $\sigma_k=\mathbf r_{ab}^2-d_k^2=0$ with $\mathbf r_{ab}=\mathbf r_a-\mathbf r_b$. There are $N_c$ constraints.
- $\lambda_k$: Lagrange multiplier of constraint $k$; $\mu_{ab}^{-1}=m_a^{-1}+m_b^{-1}$.
- $\delta t$: time step; a prime marks positions during the iteration.

## Constrained equations of motion

With the constraints added to the Lagrangian through multipliers, Newton's equations become

$$
m_a\ddot{\mathbf r}_a=\mathbf f_a+\mathbf g_a,\qquad \mathbf g_a=-\sum_{k=1}^{N_c}\lambda_k(t)\,\nabla_a\sigma_k .
\label{constraint}
$$

For a distance constraint, $\nabla_a\sigma_k=2\mathbf r_{ab}$ and $\nabla_b\sigma_k=-2\mathbf r_{ab}$: the constraint force acts along the bond, equal and opposite on the two atoms, so it conserves total momentum and does no net work on the bond length. The multipliers are fixed by demanding that the constraints hold at all times, which also requires the time derivative to vanish:

$$
\sigma_k=0,\qquad \dot\sigma_k=2\,\mathbf r_{ab}\cdot\mathbf v_{ab}=0 .
\label{sigdot}
$$

In exact dynamics the second condition follows from the first. In a discrete integrator both must be imposed.

## SHAKE: positions

Take one Verlet (or velocity-Verlet) step with the unconstrained forces only, giving positions $\mathbf r_a^{u}(t+\delta t)$. Adding the constraint forces evaluated at time $t$ shifts them by $c\,\delta t^2\mathbf g_a(t)/m_a$, with $c=1$ for Verlet and $c=\tfrac12$ for velocity Verlet:

$$
\mathbf r_a(t+\delta t)=\mathbf r_a^{u}(t+\delta t)-\frac{c\,\delta t^2}{m_a}\sum_k\lambda_k\,\nabla_a\sigma_k\big|_t
=\mathbf r_a^{u}(t+\delta t)+\frac{1}{m_a}\sum_{k\ni a}\gamma_k\,\mathbf s_k ,
\label{shakeupd}
$$

where $\mathbf s_k=\pm\mathbf r_{ab}(t)$ is the bond vector **at the old time** (sign $+$ for atom $a$, $-$ for atom $b$) and $\gamma_k=-2c\,\delta t^2\lambda_k$ absorbs the constants. The $N_c$ unknowns $\gamma_k$ must make $|\mathbf r_{ab}(t+\delta t)|^2=d_k^2$ for every $k$: a set of coupled quadratic equations.

**The iteration.** SHAKE treats the constraints one at a time. For constraint $k$, with current trial positions $\mathbf r'$, a correction $\gamma$ moves $\mathbf r'_a$ by $\gamma\mathbf s_k/m_a$ and $\mathbf r'_b$ by $-\gamma\mathbf s_k/m_b$, so the bond vector becomes $\mathbf r'_{ab}+\gamma\mu_{ab}^{-1}\mathbf s_k$. Requiring its length to be $d_k$ and dropping the term quadratic in $\gamma$:

$$
\mathbf r'^2_{ab}+2\gamma\,\mu_{ab}^{-1}\,\mathbf r'_{ab}\cdot\mathbf s_k\approx d_k^2
\quad\Rightarrow\quad
\gamma=\frac{d_k^2-\mathbf r'^2_{ab}}{2\,\mu_{ab}^{-1}\,\mathbf r'_{ab}\cdot\mathbf s_k}.
\label{shakeit}
$$

Apply the correction, move to the next constraint, and sweep repeatedly until every $|\mathbf r'^2_{ab}-d_k^2|<2\,\epsilon\,d_k^2$, i.e. every relative bond-length error is below a tolerance $\epsilon$. Corrections for one constraint disturb the others that share an atom, which is why sweeps are needed; the dropped quadratic term vanishes at convergence, so the converged positions satisfy the constraints exactly (to $\epsilon$). Using the old vector $\mathbf s_k$ rather than the current one is what makes the corrections constraint forces evaluated at time $t$.

## RATTLE: velocities

In velocity Verlet the half-step velocities are then reset to match the constrained positions, $\mathbf v_a(t+\tfrac12\delta t)=[\mathbf r_a(t+\delta t)-\mathbf r_a(t)]/\delta t$. After the final half kick with the new forces, the velocities do not in general satisfy $\dot\sigma_k=0$. RATTLE adds a second set of multipliers acting along the **new** bond vectors: for constraint $k$, the correction $\mathbf v_a\to\mathbf v_a+\kappa\mathbf r_{ab}/m_a$, $\mathbf v_b\to\mathbf v_b-\kappa\mathbf r_{ab}/m_b$ changes $\mathbf r_{ab}\cdot\mathbf v_{ab}$ by $\kappa\mu_{ab}^{-1}d_k^2$, so

$$
\kappa=-\frac{\mathbf r_{ab}\cdot\mathbf v_{ab}}{\mu_{ab}^{-1}d_k^2},
\label{rattlev}
$$

again swept over the constraints until all $|\mathbf r_{ab}\cdot\mathbf v_{ab}|$ are below a tolerance. This equation is linear in $\kappa$, so each single correction is exact; sweeps are needed only because constraints share atoms. The complete RATTLE step is velocity Verlet with these two projections; when both iterations are converged it is time-reversible and symplectic on the constrained phase space, and inherits the bounded energy error of [[velocity-verlet-and-symplectic-integration]].

## Degrees of freedom and temperature

Each constraint removes one degree of freedom. With $N$ atoms, $N_c$ independent constraints and conserved total momentum, the kinetic temperature is

$$
k_BT=\frac{2K}{N_f},\qquad N_f=3N-N_c-3 .
\label{dof}
$$

A rigid triatomic (three bonds forming a triangle) has $9-3=6$ degrees of freedom: three translations and three rotations.

## When to constrain, and alternatives

- **Bonds, yes; angles, with care.** Constraining bond lengths, especially bonds to hydrogen, changes structure and dynamics little and allows a larger step. Constraining bond angles is more questionable: in proteins it has been found to distort torsion-angle distributions and conformational rates.
- **A constraint is not an infinitely stiff spring.** For a stiff harmonic bond, the classical partition function integrates over the vibration, which contributes a configuration-dependent factor (a metric determinant) to the distribution of the remaining coordinates. A rigid constraint omits it. The two models therefore sample slightly different equilibrium distributions; a correcting potential exists but is costly.
- **Triangulated units converge slowly.** When constraints form closed rings (a rigid triangle), SHAKE sweeps converge slowly; for fully rigid molecules, rigid-body integration with quaternions or rotation matrices is an alternative.
- **Alternatives to SHAKE.** **SETTLE** solves the three constraints of a rigid three-site water model analytically. **LINCS** applies a matrix correction to the unconstrained positions, with a correction for bond rotation, and needs no iteration; it is reported to be faster than SHAKE. **MILC-SHAKE** solves the tridiagonal constraint matrix of chains directly.

## Worked examples

!!! example "Rigid Lennard-Jones triatomics with RATTLE"
    108 molecules, each an equilateral triangle of three unit-mass Lennard-Jones sites with bond length $d=\sigma$ (three constraints per molecule), intermolecular force-shifted Lennard-Jones with $r_c=2.5\sigma$, box $L=9.6\sigma$ (site density 0.366), $N_f=6M-3=645$; equilibrated at $T^*\approx1$ ($U/M=-6.46\varepsilon$). Microcanonical runs of $t=4\tau$, SHAKE tolerance $10^{-8}$:

    | $\delta t/\tau$ | rms$(\mathcal H)/M$ | drift per $\tau$ | mean SHAKE sweeps | max $\lvert r_{ab}-d\rvert$ |
    |---|---|---|---|---|
    | 0.001 | 9.0e-6 | −1.2e-6 | 6.0 | 4e-10 |
    | 0.002 | 3.7e-5 | −6.6e-6 | 6.2 | 2e-9 |
    | 0.004 | 1.4e-4 | −1.9e-5 | 7.0 | 2e-9 |
    | 0.008 | 5.3e-4 | −6.7e-5 | 8.0 | 3e-9 |

    The fluctuation scales as $\delta t^2$ (ratios 4.1, 3.9, 3.7), as for the atomic liquid in [[molecular-dynamics-integrators]]. A sweep here processes the three bonds of every molecule; the count is set by the slowest-converging molecule.

!!! example "SHAKE tolerance"
    At $\delta t=0.004\tau$ over $t=\tau$:

    | tolerance $\epsilon$ | $10^{-4}$ | $10^{-6}$ | $10^{-8}$ | $10^{-10}$ | $10^{-12}$ |
    |---|---|---|---|---|---|
    | mean sweeps | 2.9 | 5.0 | 7.0 | 9.3 | 11.4 |
    | max $\lvert r_{ab}-d\rvert$ | 2.1e-5 | 5.9e-8 | 1.1e-9 | 1.0e-11 | 2.4e-13 |
    | rms$(\mathcal H)/M$ | 1.17e-4 | 1.16e-4 | 1.16e-4 | 1.16e-4 | 1.16e-4 |

    Each further two decades of accuracy cost about two sweeps (linear convergence, as expected for a Gauss–Seidel-type iteration on a triangle). Below $10^{-6}$ the energy fluctuation is entirely the integrator's.

!!! example "The same molecules with stiff harmonic bonds"
    Replace the constraints by $\tfrac12k(r_{ab}-d)^2$, thermalize all $9M-3$ degrees of freedom at $T^*=1$ (velocities resampled every $0.01\tau$ for $2\tau$), and integrate with velocity Verlet for $2\tau$. The intramolecular normal modes of an isolated triangle are $\sqrt{1.5k}$ (twice) and $\sqrt{3k}$ (breathing). The rms bond-length deviations, 0.0318 and 0.0135$\sigma$, are close to the single-spring estimate $\sqrt{k_BT/k}=0.0316$ and $0.0141$, so the bonds are thermalized.

    | $\delta t/\tau$ | 0.0005 | 0.001 | 0.002 | 0.004 | 0.008 |
    |---|---|---|---|---|---|
    | $k=1000$ ($\omega_{\max}=54.8$), rms$(\mathcal H)/M$ | 1.2e-5 | 4.7e-5 | 1.9e-4 | 7.6e-4 | 3.1e-3 |
    | $k=5000$ ($\omega_{\max}=122.5$), rms$(\mathcal H)/M$ | 4.0e-5 | 1.6e-4 | 6.5e-4 | 2.8e-3 | 1.7e-2 |

    To match the rigid model's fluctuation at $\delta t=0.004\tau$ (1.4e-4), the $k=5000$ model needs $\delta t\approx0.001\tau$: four times as many steps, each with a force evaluation. At $\delta t=0.008\tau$, $\omega_{\max}\delta t=0.98$, halfway to the stability limit $\omega\delta t=2$, and the energy error is already 30 times that of the rigid model.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.4 (constraint dynamics: constraints and their time derivatives, Eqs. (3.44a,b); equations of motion with constraint forces, Eqs. (3.45)–(3.46); the RATTLE position and velocity stages for a triatomic, Eqs. (3.47)–(3.53); the iterative SHAKE solution with a tolerance; SETTLE, MILC-SHAKE, LINCS and WIGGLE; quaternion methods for rigid molecules; slow convergence for triangulated units; the van Gunsteren–Karplus finding on angle constraints in proteins; the remark that a strong harmonic potential differs from a rigid constraint, with the correcting potential of their Eq. (2.161) in Sec. 2.10; degrees of freedom in the temperature). A&T write the derivation for a chain of three atoms with two constraints; the general form with the old bond vectors, the linearized SHAKE step Eq. [[#shakeit]] and the RATTLE step Eq. [[#rattlev]] are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4a.py`, section C, with routines in `Claude outputs/md_lib.py`.
