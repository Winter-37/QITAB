---
id: hamiltonian-mechanics-and-phase-space
title: Hamiltonian mechanics and phase space - the Legendre transformation, Hamilton's equations, Poisson brackets, canonical transformations and the symplectic condition, and Liouville's theorem
summary: A Legendre transformation replaces the velocities of the Lagrangian by the conjugate momenta, H(q, p, t) = Σ pⱼq̇ⱼ − L, and turns n second-order Lagrange equations into 2n first-order Hamilton equations q̇ = ∂H/∂p, ṗ = −∂H/∂q. The state is a point in 2n-dimensional phase space and the motion a flow through it. The Poisson bracket [u, v] gives the time derivative of any function, du/dt = [u, H] + ∂u/∂t, and its fundamental values [qᵢ, pⱼ] = δᵢⱼ are what quantization replaces by commutators. A change of variables preserves the form of Hamilton's equations if its Jacobian M satisfies MJMᵀ = J (canonical, or symplectic, transformations); the time evolution itself is one. Hence the flow preserves phase-space volume and the density of an ensemble is constant along trajectories (Liouville's theorem), the foundation of statistical mechanics and the reason symplectic integrators work. Worked examples check all of these numerically and symbolically.
status: in-progress
kind: theory
level: intermediate
tags: [hamiltonian-mechanics, legendre-transformation, hamilton-equations, phase-space, poisson-bracket, canonical-transformation, symplectic-condition, action-angle-variables, liouville-theorem, phase-space-volume, constants-of-motion, laplace-runge-lenz-vector]
prerequisites: [lagrangian-mechanics]
related: [velocity-verlet-and-symplectic-integration, charged-particle-in-an-electromagnetic-field, heisenberg-picture-and-time-translation, density-operators-and-mixed-states, divergence-and-gauss-theorem]
key: hameq
order: 20
date: 2026-12-02
---

## Introduction

The Hamiltonian form of mechanics says nothing that Lagrange's equations do not, but it says it in a shape that the rest of physics uses. Quantum mechanics is built on the Hamiltonian and on its canonical variables. Statistical mechanics counts states in phase space. Molecular-dynamics integrators are judged by whether they respect the geometry of Hamilton's equations.

**The familiar picture.** The state of a pendulum is not its angle alone but its angle and angular velocity: two numbers, a point in a plane. As the pendulum swings, the point traces a closed curve. Each initial condition gives its own curve, and the curves never cross.

**The result.** Replacing velocities by **momenta** with a **Legendre transformation** gives the **Hamiltonian** $H(q, p, t)$ and **Hamilton's equations**, first-order equations for a point moving in **phase space**. The **Poisson bracket** gives the rate of change of any quantity and identifies the constants of motion. Changes of variables that keep Hamilton's equations intact are **canonical**; they are characterized by the **symplectic condition**, and the motion itself is one. As a consequence the flow conserves phase-space volume: **Liouville's theorem**.

**How this note gets there.** It performs the Legendre transformation, writes Hamilton's equations in compact matrix form, develops the Poisson bracket and its algebra, states and checks the symplectic condition, and derives Liouville's theorem, with symbolic and numerical checks throughout.

## Notation

$n$ generalized coordinates $q_i$ and momenta $p_i = \partial L/\partial\dot q_i$ ([[lagrangian-mechanics]]). The $2n$-component phase-space vector is $\boldsymbol\eta = (q_1,\dots,q_n,p_1,\dots,p_n)$, and

$$
J = \begin{pmatrix}0 & \mathbf 1_n\\ -\mathbf 1_n & 0\end{pmatrix},\qquad J^{\rm T} = J^{-1} = -J,\qquad\det J = 1 .
$$

Repeated indices are summed only where a $\sum$ is written.

## The Legendre transformation and Hamilton's equations

**Changing variables.** $L(q, \dot q, t)$ has differential $dL = \sum_i(\partial L/\partial q_i)dq_i + \sum_ip_id\dot q_i + (\partial L/\partial t)dt$. Define

$$
H(q, p, t) = \sum_ip_i\dot q_i - L(q, \dot q, t),
\label{legendre}
$$

with each $\dot q_i$ expressed through $(q, p)$ by inverting $p_i = \partial L/\partial\dot q_i$ (possible when the matrix $\partial^2L/\partial\dot q_i\partial\dot q_j$ is invertible). Then $dH = \sum_i\dot q_idp_i - \sum_i(\partial L/\partial q_i)dq_i - (\partial L/\partial t)dt$, and Lagrange's equations replace $\partial L/\partial q_i$ by $\dot p_i$. Comparing with $dH$ written in terms of its own partial derivatives:

$$
\dot q_i = \frac{\partial H}{\partial p_i},\qquad\dot p_i = -\frac{\partial H}{\partial q_i},\qquad\frac{\partial H}{\partial t} = -\frac{\partial L}{\partial t}.
\label{hameq}
$$

These are **Hamilton's canonical equations**. $H$ is the energy function $h$ of Lagrangian mechanics, now expressed in $(q, p)$; it equals $T + V$ under the same conditions. Along a trajectory $dH/dt = \partial H/\partial t$.

**Quadratic Lagrangians.** If $L = L_0(q, t) + \dot{\mathbf q}^{\rm T}\mathbf a(q, t) + \tfrac12\dot{\mathbf q}^{\rm T}\mathbf T(q, t)\dot{\mathbf q}$, then $\mathbf p = \mathbf T\dot{\mathbf q} + \mathbf a$ and

$$
H = \tfrac12(\mathbf p - \mathbf a)^{\rm T}\mathbf T^{-1}(\mathbf p - \mathbf a) - L_0 .
$$

For a charge in a magnetic field this is $H = (\mathbf p - q\mathbf A)^2/2m + q\phi$ ([[charged-particle-in-an-electromagnetic-field]]).

**Matrix form.** With $\boldsymbol\eta$ and $J$,

$$
\dot{\boldsymbol\eta} = J\,\frac{\partial H}{\partial\boldsymbol\eta}.
\label{matrixform}
$$

**Phase space.** The state is a point $\boldsymbol\eta$; Eq. [[#matrixform]] defines a velocity field on phase space and the motion is its flow. For time-independent $H$ the solution through a point is unique, so phase-space trajectories never cross. The pendulum, $H = p^2/2 - \cos q$ (units $m = l = g = 1$), shows the three kinds of curves: closed **librations** for $H < 1$, open **rotations** for $H > 1$, and the **separatrix** $H = 1$ through the unstable equilibrium $q = \pi$.

## Poisson brackets

**Definition.** For functions $u(q, p, t)$ and $v(q, p, t)$,

$$
[u, v] = \sum_i\Big(\frac{\partial u}{\partial q_i}\frac{\partial v}{\partial p_i} - \frac{\partial u}{\partial p_i}\frac{\partial v}{\partial q_i}\Big)
= \Big(\frac{\partial u}{\partial\boldsymbol\eta}\Big)^{\rm T}J\,\frac{\partial v}{\partial\boldsymbol\eta}.
\label{pb}
$$

**Equations of motion.** By the chain rule and Eq. [[#hameq]],

$$
\frac{du}{dt} = [u, H] + \frac{\partial u}{\partial t}.
\label{dudt}
$$

A function without explicit time dependence is a **constant of the motion** if and only if its bracket with $H$ vanishes. Hamilton's equations themselves are $\dot q_i = [q_i, H]$ and $\dot p_i = [p_i, H]$.

**Algebra.** The bracket is antisymmetric, bilinear, obeys the product rule $[u, vw] = [u, v]w + v[u, w]$ and the Jacobi identity $[u, [v, w]] + [v, [w, u]] + [w, [u, v]] = 0$. The Jacobi identity implies **Poisson's theorem**: the bracket of two constants of the motion is again a constant of the motion. The **fundamental brackets** are

$$
[q_i, q_j] = 0,\qquad[p_i, p_j] = 0,\qquad[q_i, p_j] = \delta_{ij},
\label{fund}
$$

or $[\boldsymbol\eta, \boldsymbol\eta] = J$ in matrix form.

**Bridge to quantum mechanics.** Dirac's prescription replaces $[u, v]$ by $(\hat u\hat v - \hat v\hat u)/i\hbar$. Eq. [[#fund]] becomes $[\hat q, \hat p] = i\hbar$, and Eq. [[#dudt]] becomes the Heisenberg equation of motion ([[heisenberg-picture-and-time-translation]]). The angular-momentum relations $[L_x, L_y] = L_z$ (cyclic) carry over directly.

## Canonical transformations and the symplectic condition

**Definition.** A change of phase-space variables $\boldsymbol\zeta = \boldsymbol\zeta(\boldsymbol\eta)$, with Jacobian $M_{ij} = \partial\zeta_i/\partial\eta_j$, gives $\dot{\boldsymbol\zeta} = M\dot{\boldsymbol\eta} = MJM^{\rm T}\,\partial H/\partial\boldsymbol\zeta$. Hamilton's equations keep their form, $\dot{\boldsymbol\zeta} = J\,\partial H/\partial\boldsymbol\zeta$, for every $H$ if and only if

$$
MJM^{\rm T} = J .
\label{symp}
$$

Such a transformation is **canonical** (restricted canonical transformations, without explicit time dependence, are meant here); the matrices $M$ obeying Eq. [[#symp]] form the **symplectic group**.

**Equivalent statements.**

- A transformation is canonical if and only if it preserves the fundamental brackets, $[\boldsymbol\zeta, \boldsymbol\zeta]_{\boldsymbol\eta} = MJM^{\rm T} = J$. It then preserves all Poisson brackets, which can therefore be evaluated in any canonical variables.
- Taking determinants of Eq. [[#symp]] gives $(\det M)^2 = 1$; continuity from the identity gives $\det M = 1$. Canonical transformations preserve phase-space volume.

**The motion is a canonical transformation.** For a small time step, $\boldsymbol\zeta = \boldsymbol\eta + \delta t\,J\,\partial H/\partial\boldsymbol\eta$ has $M = \mathbf 1 + \delta t\,J\mathbf H$, with $\mathbf H$ the symmetric Hessian of $H$. Then $MJM^{\rm T} = J + \delta t\,(J\mathbf HJ + J\mathbf HJ^{\rm T}) + O(\delta t^2) = J + O(\delta t^2)$, because $J^{\rm T} = -J$. Composing infinitesimal steps, the map $\boldsymbol\eta(0)\mapsto\boldsymbol\eta(t)$ is canonical for every $t$: the Hamiltonian generates the motion. This is the property that symplectic integrators copy step by step ([[velocity-verlet-and-symplectic-integration]]).

**Action–angle variables of the oscillator.** For $H = \tfrac12(p^2 + \omega^2q^2)$, the transformation $Q = \arctan(\omega q/p)$, $P = (p^2 + \omega^2q^2)/2\omega$ has $[Q, P]_{q,p} = 1$ (checked with SymPy), so it is canonical. In the new variables $H = \omega P$: $P$ is constant and $\dot Q = \partial H/\partial P = \omega$, the angle advancing uniformly.

## Liouville's theorem

**Ensembles.** When the initial state is known only statistically, the system is described by a density $D(q, p, t)$ of representative points in phase space, the ensemble of statistical mechanics.

**Incompressible flow.** The phase-space velocity field of Eq. [[#matrixform]] has zero divergence:

$$
\nabla_{\boldsymbol\eta}\cdot\dot{\boldsymbol\eta} = \sum_i\Big(\frac{\partial\dot q_i}{\partial q_i} + \frac{\partial\dot p_i}{\partial p_i}\Big) = \sum_i\Big(\frac{\partial^2H}{\partial q_i\partial p_i} - \frac{\partial^2H}{\partial p_i\partial q_i}\Big) = 0 .
$$

Points are neither created nor destroyed, so $D$ obeys the continuity equation $\partial D/\partial t + \nabla\cdot(D\dot{\boldsymbol\eta}) = 0$ ([[divergence-and-gauss-theorem]]). With zero divergence this becomes

$$
\frac{dD}{dt} = \frac{\partial D}{\partial t} + [D, H] = 0 .
\label{liouville}
$$

**Liouville's theorem:** the density is constant along each trajectory; equivalently, any region of phase space keeps its volume as it moves, however much it is stretched and folded.

**Consequences.**

- **Equilibrium ensembles.** A stationary ensemble needs $\partial D/\partial t = -[D, H] = 0$, satisfied by any $D = f(H)$ (and functions of other constants of motion). The microcanonical and canonical distributions are of this form.
- **No attractors.** A Hamiltonian flow cannot contract a region onto a point or a limit cycle; dissipation (friction, thermostats that are not Hamiltonian) can. For damped motion $\dot p = -\partial V/\partial q - \gamma p$ the divergence is $-n\gamma$ and phase-space volume shrinks as $e^{-n\gamma t}$.
- **Quantum analogue.** The density operator obeys $d\hat\rho/dt = -\tfrac i\hbar[\hat H, \hat\rho]$, the von Neumann equation ([[density-operators-and-mixed-states]]).

## Worked examples

!!! example "Brackets, symplecticity and volume (computed for this note)"
    **Legendre transformation.** SymPy inverts $\mathbf p = \partial L/\partial\mathbf v$ for $L = \tfrac12m\mathbf v^2 + q\mathbf v\cdot\mathbf A$ with $\mathbf A = \tfrac B2(-y, x, 0)$ and returns $H = (\mathbf p - q\mathbf A)^2/2m$ exactly.

    **Brackets.** $[x_1, p_1] = 1$, $[x_1, p_2] = 0$, $[L_x, L_y] - L_z = 0$. For the Kepler Hamiltonian $H = \mathbf p^2/2 - 1/r$: $[L_z, H] = 0$, $[\mathbf L^2, H] = 0$, and for the Laplace–Runge–Lenz vector $\mathbf A = \mathbf p\times\mathbf L - \mathbf r/r$, $[A_x, H] = 0$. The extra constant $\mathbf A$ is why Kepler orbits close.

    **The pendulum flow is symplectic.** The Jacobian $M$ of the exact flow map (integration to $10^{-11}$ tolerance, central differences with $\delta = 10^{-6}$):

    | start $(q, p)$, time | $M$ | $\det M$ | $\max|MJM^{\rm T} - J|$ |
    |---|---|---:|---:|
    | (1, 0), $t = 5$ | $\begin{pmatrix}-0.6583 & -1.1391\\ 0.8614 & -0.0285\end{pmatrix}$ | 0.999999999 | $7\times10^{-10}$ |
    | (2.5, 0.3), $t = 12$ | $\begin{pmatrix}4.367 & 2.803\\ 5.829 & 3.970\end{pmatrix}$ | 0.99999999 | $1\times10^{-8}$ |

    In the second case the map stretches strongly (entries of order 5) yet keeps unit determinant; the residuals are those of the finite differences.

    **Liouville.** A disc of radius 0.3 centred at $(q, p) = (1, 0)$, area 0.282743, represented by 4000 boundary points carried by the flow (shoelace area):

    | $t$ | Hamiltonian area | boundary length | damped ($\gamma = 0.1$) area | $A_0e^{-\gamma t}$ |
    |---:|---:|---:|---:|---:|
    | 0 | 0.282743 | 1.88 | 0.282743 | 0.282743 |
    | 5 | 0.282743 | 2.06 | 0.171492 | 0.171492 |
    | 20 | 0.282743 | 3.38 | 0.038265 | 0.038265 |
    | 50 | 0.282743 | 7.79 | 0.001905 | 0.001905 |

    The Hamiltonian blob is sheared into a lengthening filament, because the period depends on amplitude, but its area does not change. With damping the area contracts exactly as $e^{-\gamma t}$.

## Source

Goldstein, Poole and Safko, *Classical Mechanics* (3rd ed., Addison-Wesley, 2002), Sec. 8.1 (Legendre transformation and Hamilton's equations, Eqs. (8.1)–(8.19); quadratic Lagrangians, Eq. (8.27)), Sec. 9.4 (the symplectic approach and the symplectic condition, Eqs. (9.44)–(9.58)), Sec. 9.5 (Poisson brackets, Eqs. (9.67)–(9.74)), Sec. 9.9 (Liouville's theorem, Eqs. (9.149)–(9.150)), Sec. 3.9 (Laplace–Runge–Lenz vector, Eq. (3.82)). Goldstein derives Liouville's theorem from the invariance of the volume element under canonical transformations (Poincaré's integral invariant); this note uses the equivalent divergence argument. The action–angle example and all checks are worked out here with SymPy and SciPy. Calculations in `Claude outputs/part1_classical_mechanics_batch2.py`, section B.
