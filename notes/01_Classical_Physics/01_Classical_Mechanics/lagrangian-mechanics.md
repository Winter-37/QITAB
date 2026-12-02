---
id: lagrangian-mechanics
title: Lagrangian mechanics - constraints and generalized coordinates, d'Alembert's principle, Lagrange's equations, Hamilton's principle, cyclic coordinates and the energy function
summary: Constraints remove degrees of freedom; the remaining motion is described by n generalized coordinates q_j. Because ideal constraint forces do no virtual work, d'Alembert's principle eliminates them, and rewriting Newton's equations in the q_j gives Lagrange's equations d/dt(∂L/∂q̇_j) − ∂L/∂q_j = 0 with L = T − V. The same equations make the action ∫L dt stationary (Hamilton's principle). A coordinate absent from L (cyclic) has a conserved conjugate momentum p_j = ∂L/∂q̇_j; if L has no explicit time dependence, the energy function h = Σ q̇_j p_j − L is conserved. h equals T + V only for time-independent constraints and velocity-independent potentials: for a bead on a rotating hoop h is conserved while T + V is not. Worked examples: pendulum period versus amplitude, the double pendulum, the rotating hoop.
status: in-progress
kind: theory
level: intermediate
tags: [lagrangian-mechanics, generalized-coordinates, constraints, holonomic-constraints, dalembert-principle, virtual-work, lagrange-equations, hamiltons-principle, cyclic-coordinates, conjugate-momentum, energy-function, conservation-laws, pendulum]
prerequisites: [calculus-of-variations-and-the-euler-lagrange-equation]
related: [hamiltonian-mechanics-and-phase-space, lagrange-multipliers-and-kkt-conditions, charged-particle-in-an-electromagnetic-field, symmetry-conservation-and-degeneracy]
key: lagr
order: 10
date: 2026-12-02
---

## Introduction

Newton's equations, $m\ddot{\mathbf r} = \mathbf F$, are simple to state but awkward to use once the motion is constrained: a pendulum bob stays on a circle, the atoms of a rigid water model keep fixed distances, a bead slides on a wire. The forces that enforce these constraints are unknown in advance. Lagrangian mechanics removes them from the problem and writes the equations of motion directly in whatever coordinates suit the system: angles, bond lengths, normal-mode amplitudes.

**The familiar picture.** For a pendulum, nobody writes Newton's equations for the $x$ and $y$ of the bob together with the unknown tension in the rod. One uses the angle $\theta$ and balances the torque: $ml^2\ddot\theta = -mgl\sin\theta$. The tension never appears, because it acts along the rod and does no work as $\theta$ changes.

**The result.** For a system with $n$ degrees of freedom described by **generalized coordinates** $q_1,\dots,q_n$, the motion obeys **Lagrange's equations**

$$
\frac d{dt}\frac{\partial L}{\partial\dot q_j} - \frac{\partial L}{\partial q_j} = 0,\qquad L = T - V,
$$

where the **Lagrangian** $L$ is the kinetic minus the potential energy written in those coordinates. The same equations say that the **action** $\int L\,dt$ is stationary (**Hamilton's principle**). Symmetries of $L$ give conservation laws: a coordinate missing from $L$ has a conserved **conjugate momentum**, and time-independence of $L$ conserves the **energy function**.

**How this note gets there.** It classifies constraints, derives Lagrange's equations from d'Alembert's principle of virtual work, connects them to the variational principle, derives the conservation laws, and works three examples with symbolic and numerical checks.

## Notation

$N$ particles with positions $\mathbf r_i$ and masses $m_i$; $\mathbf F_i^{(a)}$ the applied force on particle $i$; $\mathbf f_i$ the constraint force. Generalized coordinates $q_j$, $j = 1,\dots,n$; generalized velocities $\dot q_j$. $T$ kinetic energy, $V$ potential energy. Sums over $i$ run over particles and over $j, k$ over generalized coordinates.

## Constraints and generalized coordinates

A constraint is **holonomic** if it can be written as an equation among the coordinates and time,

$$
f(\mathbf r_1, \mathbf r_2, \dots, t) = 0 .
\label{holo}
$$

Examples: a rigid body, $(\mathbf r_i - \mathbf r_j)^2 = c_{ij}^2$; a particle on a surface; a rigid water model in molecular dynamics. Constraints that cannot be put in this form (inequalities such as a wall, rolling without slipping, conditions on velocities) are **nonholonomic**. A constraint is **rheonomic** if it depends explicitly on time (the rotating hoop below) and **scleronomic** if not.

$k$ independent holonomic constraints on $N$ particles leave $n = 3N - k$ degrees of freedom. The positions are then functions of $n$ independent generalized coordinates,

$$
\mathbf r_i = \mathbf r_i(q_1, \dots, q_n, t),
\label{transf}
$$

chosen so that the constraints hold identically. The $q_j$ need not have dimensions of length: angles, distances and normal-mode amplitudes are all used.

## D'Alembert's principle

**Virtual displacements.** A virtual displacement $\delta\mathbf r_i$ is an infinitesimal change of configuration consistent with the constraints *at a fixed instant*: time does not advance, so a moving constraint is frozen.

**Ideal constraints.** The constraint forces of a rigid body, a frictionless surface or a fixed rod are perpendicular to every allowed displacement, so their total virtual work vanishes: $\sum_i\mathbf f_i\cdot\delta\mathbf r_i = 0$. Sliding friction violates this and is excluded.

**The principle.** Newton's law $\dot{\mathbf p}_i = \mathbf F_i^{(a)} + \mathbf f_i$, dotted with $\delta\mathbf r_i$ and summed, loses the constraint forces:

$$
\sum_i\big(\mathbf F_i^{(a)} - \dot{\mathbf p}_i\big)\cdot\delta\mathbf r_i = 0 .
\label{dalembert}
$$

The $\delta\mathbf r_i$ are not independent (they respect the constraints), so the individual brackets need not vanish. The next step changes to independent variables.

## Lagrange's equations

**Generalized forces.** From Eq. [[#transf]], $\delta\mathbf r_i = \sum_j(\partial\mathbf r_i/\partial q_j)\,\delta q_j$, so the applied-force term becomes $\sum_jQ_j\,\delta q_j$ with the **generalized force**

$$
Q_j = \sum_i\mathbf F_i^{(a)}\cdot\frac{\partial\mathbf r_i}{\partial q_j}.
$$

**Two kinematic identities.** Differentiating Eq. [[#transf]], $\dot{\mathbf r}_i = \sum_k(\partial\mathbf r_i/\partial q_k)\dot q_k + \partial\mathbf r_i/\partial t$. The coefficient of $\dot q_j$ gives

$$
\frac{\partial\dot{\mathbf r}_i}{\partial\dot q_j} = \frac{\partial\mathbf r_i}{\partial q_j},
\qquad
\frac d{dt}\frac{\partial\mathbf r_i}{\partial q_j} = \frac{\partial\dot{\mathbf r}_i}{\partial q_j},
$$

the second by exchanging the order of the $t$ and $q_j$ derivatives.

**The inertial term.** Using both identities,

$$
\sum_im_i\ddot{\mathbf r}_i\cdot\frac{\partial\mathbf r_i}{\partial q_j}
= \frac d{dt}\Big(\sum_im_i\dot{\mathbf r}_i\cdot\frac{\partial\dot{\mathbf r}_i}{\partial\dot q_j}\Big) - \sum_im_i\dot{\mathbf r}_i\cdot\frac{\partial\dot{\mathbf r}_i}{\partial q_j}
= \frac d{dt}\frac{\partial T}{\partial\dot q_j} - \frac{\partial T}{\partial q_j},
$$

with $T = \sum_i\tfrac12m_i\dot{\mathbf r}_i^2$.

**Result.** Eq. [[#dalembert]] becomes $\sum_j\big[\tfrac d{dt}\tfrac{\partial T}{\partial\dot q_j} - \tfrac{\partial T}{\partial q_j} - Q_j\big]\delta q_j = 0$. For holonomic constraints the $\delta q_j$ are independent, so each bracket vanishes:

$$
\frac d{dt}\frac{\partial T}{\partial\dot q_j} - \frac{\partial T}{\partial q_j} = Q_j .
\label{lagrQ}
$$

If the applied forces derive from a potential $V(q, t)$, then $Q_j = -\partial V/\partial q_j$. Since $V$ does not depend on $\dot q_j$, it can be moved into the first term, giving

$$
\frac d{dt}\frac{\partial L}{\partial\dot q_j} - \frac{\partial L}{\partial q_j} = 0,\qquad L(q, \dot q, t) = T - V .
\label{lagr}
$$

**Velocity-dependent potentials.** Eq. [[#lagr]] still holds with $L = T - U$ if the generalized forces can be written $Q_j = -\partial U/\partial q_j + \tfrac d{dt}\partial U/\partial\dot q_j$. The Lorentz force is the important case, with $U = q\phi - q\mathbf A\cdot\mathbf v$ ([[charged-particle-in-an-electromagnetic-field]]). Forces that are neither, such as friction, stay on the right-hand side of Eq. [[#lagrQ]].

**Non-uniqueness.** $L$ and $L + dF(q, t)/dt$ give the same equations, because the added term contributes a total time derivative that drops out of Eq. [[#lagr]].

## Hamilton's principle

Eqs. [[#lagr]] are exactly the Euler–Lagrange equations of the functional

$$
I[q] = \int_{t_1}^{t_2}L(q, \dot q, t)\,dt,
$$

so the physical path between fixed end configurations is the one that makes the **action** stationary, $\delta I = 0$. The variational calculation is in [[calculus-of-variations-and-the-euler-lagrange-equation]] and is not repeated here. The principle is coordinate free, extends to fields, and is the starting point of the path-integral formulation of quantum mechanics. Holonomic constraints can also be kept explicitly with Lagrange multipliers instead of being eliminated ([[lagrange-multipliers-and-kkt-conditions]]); that route gives the constraint forces as well, and it is the one used for rigid molecules in molecular dynamics.

## Conservation laws

**Conjugate momentum.** Define

$$
p_j = \frac{\partial L}{\partial\dot q_j}.
$$

For a Cartesian coordinate it is the linear momentum; for an angle, an angular momentum; with a vector potential it acquires the field term $q\mathbf A$.

**Cyclic coordinates.** If $L$ does not contain $q_j$ (only $\dot q_j$), Eq. [[#lagr]] reads $\dot p_j = 0$: the momentum conjugate to a **cyclic** coordinate is conserved. If a translation of the whole system along $\hat{\mathbf n}$ can be made a coordinate and $L$ does not depend on it, the corresponding $p_j$ is the total linear momentum along $\hat{\mathbf n}$. For a rotation about $\hat{\mathbf n}$ it is the total angular momentum about $\hat{\mathbf n}$. Each symmetry of $L$ gives a conserved quantity, the classical form of the result developed for quantum mechanics in [[symmetry-conservation-and-degeneracy]].

**The energy function.** Taking the total time derivative of $L(q, \dot q, t)$ and using Eq. [[#lagr]],

$$
h = \sum_j\dot q_j\frac{\partial L}{\partial\dot q_j} - L,\qquad\frac{dh}{dt} = -\frac{\partial L}{\partial t}.
\label{hfun}
$$

So $h$ is conserved whenever $L$ has no explicit time dependence. Splitting $L = L_0 + L_1 + L_2$ into parts of degree 0, 1, 2 in the velocities, Euler's theorem on homogeneous functions gives $h = L_2 - L_0$. If the constraints are scleronomic, $T$ is a homogeneous quadratic in the $\dot q_j$ ($T = L_2$). If in addition $V$ does not depend on velocities ($V = -L_0$), then $h = T + V = E$. When either condition fails, $h$ and $E$ are different functions; one may be conserved while the other is not.

## Worked examples

!!! example "Three Lagrangians, checked symbolically and numerically (computed for this note)"
    **Pendulum.** With $q = \theta$, $T = \tfrac12ml^2\dot\theta^2$ and $V = -mgl\cos\theta$, Eq. [[#lagr]] gives $ml^2\ddot\theta + mgl\sin\theta = 0$, derived with SymPy. The period at amplitude $\theta_0$ follows from energy conservation as $T = \tfrac2\pi K\big(\sin^2\tfrac{\theta_0}2\big)T_0$, with $K(m)$ the complete elliptic integral of the first kind (parameter $m = k^2$) and $T_0 = 2\pi\sqrt{l/g}$:

    | $\theta_0$ | $T/T_0$ (elliptic integral) | $T/T_0$ (numerical integration) | $1 + \theta_0^2/16$ |
    |---:|---:|---:|---:|
    | 10° | 1.00190719 | 1.00190719 | 1.00190386 |
    | 30° | 1.01740880 | 1.01740880 | 1.01713473 |
    | 60° | 1.07318201 | 1.07318201 | 1.06853892 |
    | 90° | 1.18034060 | 1.18034060 | 1.15421257 |
    | 150° | 1.76220373 | 1.76220373 | 1.42836825 |
    | 179° | 3.90106516 | 3.90106516 | 1.61001542 |

    The leading correction $1 + \theta_0^2/16$ is good to $3\times10^{-4}$ at 30° and fails near the inverted position, where the period diverges logarithmically.

    **Double pendulum.** Two equal masses on equal rods, angles $\theta_1, \theta_2$ from the vertical. SymPy gives

    $$
    L = \tfrac12ml^2\big[2\dot\theta_1^2 + \dot\theta_2^2 + 2\dot\theta_1\dot\theta_2\cos(\theta_1 - \theta_2)\big] + mgl(2\cos\theta_1 + \cos\theta_2)
    $$

    and the coupled equations
    $2l\ddot\theta_1 + l\cos(\theta_1 - \theta_2)\ddot\theta_2 + l\sin(\theta_1 - \theta_2)\dot\theta_2^2 + 2g\sin\theta_1 = 0$,
    $l\ddot\theta_2 + l\cos(\theta_1 - \theta_2)\ddot\theta_1 - l\sin(\theta_1 - \theta_2)\dot\theta_1^2 + g\sin\theta_2 = 0$.
    The rod tensions never appear.

    **Bead on a rotating hoop.** A bead on a hoop of radius $a$ spun about its vertical diameter at fixed angular speed $\omega$ (a rheonomic constraint). With $\theta$ measured from the bottom:

    $$
    L = \tfrac12ma^2(\dot\theta^2 + \omega^2\sin^2\theta) + mga\cos\theta ,\qquad
    \ddot\theta = \omega^2\sin\theta\cos\theta - \frac ga\sin\theta .
    $$

    $L$ has no explicit time dependence, so Eq. [[#hfun]] conserves $h = \tfrac12ma^2(\dot\theta^2 - \omega^2\sin^2\theta) - mga\cos\theta$. The energy $E = T + V$ differs from $h$ by $ma^2\omega^2\sin^2\theta$ and is not conserved: the motor keeping $\omega$ fixed does work. For $m = a = g = 1$, $\omega = 2$, $\theta(0) = 0.3$, $\dot\theta(0) = 0$, integrated to $t = 20$: $h$ stays at $-1.13000087423$ to $4\times10^{-11}$, while $E$ ranges from $-0.78$ to $2.87$. For $\omega^2 > g/a$ the bottom is unstable and the bead oscillates about $\cos\theta^* = g/(a\omega^2)$ ($\theta^* = 75.52°$), here between 17.2° and 117.1°.

## Source

Goldstein, Poole and Safko, *Classical Mechanics* (3rd ed., Addison-Wesley, 2002), Sec. 1.3 (holonomic constraints, Eq. (1.37)), Sec. 1.4 (virtual work and d'Alembert's principle, Eqs. (1.40)–(1.45); generalized forces and the derivation of Lagrange's equations, Eqs. (1.46)–(1.57)), Sec. 1.5 (velocity-dependent potentials), Sec. 2.1 (Hamilton's principle, Eqs. (2.1)–(2.2)), Sec. 2.6 (conjugate momenta and cyclic coordinates, Eqs. (2.44)–(2.50)), Sec. 2.7 (energy function, Eqs. (2.51)–(2.55)). The derivations here follow the same route in different words. The pendulum period formula, the double pendulum and the rotating hoop are standard examples worked out and checked here (SymPy for the equations, SciPy `solve_ivp` and `ellipk` for the numbers). Calculations in `Claude outputs/part1_classical_mechanics_batch2.py`, section A.
