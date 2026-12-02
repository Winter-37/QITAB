---
id: multiple-time-step-integration
title: Multiple time-step integration - fast and slow forces, the r-RESPA splitting of the Liouville propagator, its cost, and the resonance instability near half the fastest period
summary: When the forces separate into cheap fast ones (bond vibrations, short-range repulsion) and expensive slow ones (non-bonded and long-range interactions), the Liouville propagator can be split so that the slow forces act as half kicks at the ends of a long step Δt and the fast forces are integrated with velocity Verlet at a short step δt = Δt/n in between. This r-RESPA scheme is symplectic and time-reversible and evaluates the slow forces n times less often. Its limit is resonance: for a fast oscillator of frequency ω_f the outer kicks become unstable in windows just below Δt = kπ/ω_f, of width about ω_s²Δt/ω_f, which in practice keeps the outer step below half the fastest period. Worked examples: flexible triatomics with eight times fewer non-bonded force evaluations, the exact stability windows of a two-frequency oscillator, and the resonance peak in the liquid.
status: in-progress
kind: algorithm
level: advanced
tags: [multiple-time-step, r-respa, liouville-operator, operator-splitting, symplectic-integrator, resonance-instability, fast-and-slow-forces, molecular-dynamics, time-step]
prerequisites: [molecular-dynamics-integrators]
related: [constraint-dynamics-shake-and-rattle, velocity-verlet-and-symplectic-integration, hamiltonian-mechanics-and-phase-space, particle-mesh-ewald-and-pppm]
key: respa
order: 35
date: 2026-12-02
---

## Introduction

Constraints remove the fastest motions; sometimes they must be kept instead, because the vibrations matter or because the fast forces are not bonds at all but the steep short-range part of the non-bonded interaction. A second way to save time is to note that the fast forces are usually cheap (a few bonded terms per atom) while the slow ones are expensive (all non-bonded pairs, long-range electrostatics).

**The familiar picture.** In [[molecular-dynamics-integrators]] velocity Verlet appeared as a symmetric product of kicks and drifts. Nothing requires every kick to use the same force or the same step.

**The result.** Splitting the force into fast and slow parts and nesting the factors gives the **reversible reference system propagator algorithm (r-RESPA)**: half a slow kick, $n$ velocity-Verlet steps under the fast force alone, half a slow kick. It is symplectic, reversible, and evaluates the slow force once per outer step. Its limitation is **resonance**: the periodic slow kicks can pump energy into the fast motion when the outer step approaches a multiple of half its period.

**How this note gets there.** It writes the split propagator, counts the cost, derives the resonance windows from a two-frequency oscillator, and tests both in a liquid of flexible molecules.

## Notation

- $\mathbf f_i=\mathbf f_i^{\rm fast}+\mathbf f_i^{\rm slow}$; unit masses in the examples.
- $\Delta t$: outer (long) step; $\delta t=\Delta t/n$: inner (short) step.
- $iL_r=\sum_i\mathbf v_i\cdot\partial/\partial\mathbf r_i$, $iL_{\rm fast}=\sum_i(\mathbf f^{\rm fast}_i/m_i)\cdot\partial/\partial\mathbf v_i$, $iL_{\rm slow}$ likewise.
- $\omega_f$, $\omega_s$: frequencies of a fast and a slow harmonic motion in the model problem; $\theta=\omega_f\Delta t$.

## The split propagator

The Liouville operator separates into three parts, $iL=iL_r+iL_{\rm fast}+iL_{\rm slow}$. Group the first two, which describe the fast reference system, and apply the symmetric factorization of [[molecular-dynamics-integrators#split]] twice:

$$
e^{iL\Delta t}\approx e^{iL_{\rm slow}\Delta t/2}\left[e^{iL_{\rm fast}\delta t/2}\,e^{iL_r\delta t}\,e^{iL_{\rm fast}\delta t/2}\right]^{n}e^{iL_{\rm slow}\Delta t/2}.
\label{respa}
$$

In words:

1. $\mathbf v\leftarrow\mathbf v+\tfrac12\Delta t\,\mathbf f^{\rm slow}/m$;
2. $n$ steps of velocity Verlet of length $\delta t$ with $\mathbf f^{\rm fast}$ only;
3. compute $\mathbf f^{\rm slow}$ at the new positions; $\mathbf v\leftarrow\mathbf v+\tfrac12\Delta t\,\mathbf f^{\rm slow}/m$.

Every factor is the exact flow of a Hamiltonian, and the product is symmetric, so the scheme is symplectic and time-reversible with a bounded energy error. With $n=1$ it reduces to velocity Verlet.

**Cost.** Per outer step: one slow-force and $n$ fast-force evaluations, against $n$ of each for velocity Verlet at step $\delta t$. When the slow force dominates the cost, the saving approaches a factor $n$.

**Choosing the split.**

- **Bonded versus non-bonded:** bonds and angles fast, everything else slow (the example below).
- **Short versus long range:** the non-bonded potential divided by switching functions into a short-range part (steep, few pairs, fast) and a long-range part (smooth, many pairs, slow). There are many more distant pairs than close ones (the number grows as $r^2$), but they need updating less often.
- **Reciprocal-space electrostatics** in particle-mesh Ewald ([[particle-mesh-ewald-and-pppm]]) is smooth and expensive, a natural slow force.

The split should put forces that change quickly in the fast group even if they are expensive; a slow force that varies on the scale of $\delta t$ makes the outer step inaccurate.

## Resonance: a model that can be solved

Take one coordinate $q$ (unit mass) with a fast spring $\omega_f$ treated as the reference system and integrated exactly, and a weak slow spring $\omega_s$ applied as kicks. On the phase-space vector $(q,p)$ the slow half kick and the fast rotation are

$$
K=\begin{pmatrix}1&0\\-\tfrac12\omega_s^2\Delta t&1\end{pmatrix},\qquad
R=\begin{pmatrix}\cos\theta&\omega_f^{-1}\sin\theta\\-\omega_f\sin\theta&\cos\theta\end{pmatrix},\qquad \theta=\omega_f\Delta t .
$$

One outer step is $M=KRK$, with $\det M=1$. A real $2\times2$ matrix with unit determinant has eigenvalues on the unit circle, and bounded iterates, if and only if $|\operatorname{tr}M|\le2$; otherwise one eigenvalue exceeds 1 in modulus and errors grow exponentially. Since $\operatorname{tr}(KRK)=\operatorname{tr}(RK^2)$,

$$
\operatorname{tr}M=2\cos\theta-\frac{\omega_s^2\Delta t}{\omega_f}\sin\theta .
\label{trace}
$$

Away from $\theta=k\pi$ the small second term cannot push $|\operatorname{tr}M|$ past 2. Near $\theta=\pi$ write $\theta=\pi+\eta$: $\operatorname{tr}M\approx-2+\eta^2+a\eta$ with $a=\omega_s^2\Delta t/\omega_f$, which is below $-2$ for $-a<\eta<0$. Near $\theta=2\pi$ the same algebra gives $\operatorname{tr}M>2$ for $-a<\eta<0$. Hence the scheme is unstable in windows

$$
k\pi-\frac{\omega_s^2\Delta t}{\omega_f}\lesssim\omega_f\Delta t<k\pi,\qquad k=1,2,\dots
\label{window}
$$

just below every multiple of half the fast period. Velocity Verlet applied to the whole force would instead be stable for every $\Delta t<2/\sqrt{\omega_f^2+\omega_s^2}$ and unstable beyond: r-RESPA extends the step far past the fast stability limit, but only between resonances. In a real system the slow force is not harmonic and contains a broad range of frequencies, the fast motions are not single oscillators, and the windows smear into a band of growing energy error. The practical rule is to keep $\Delta t$ below half the period of the fastest motion: about 4–5 fs when bonds to hydrogen are flexible.

## Worked examples

!!! example "Flexible triatomics: cost and accuracy"
    The 108 Lennard-Jones triatomics of [[constraint-dynamics-shake-and-rattle]] with harmonic bonds $k=5000\,\varepsilon/\sigma^2$ (fastest period 0.0513$\tau$), thermalized at $T^*=1$. Fast force: the bonds; slow force: intermolecular Lennard-Jones (force-shifted, $r_c=2.5\sigma$), the expensive part. Microcanonical runs of $2\tau$:

    | method | $\Delta t$ | $\delta t$ | slow / fast evaluations | rms$(\mathcal H)/M$ |
    |---|---|---|---|---|
    | velocity Verlet | 0.0005 | 0.0005 | 4000 / 4000 | 4.0e-5 |
    | r-RESPA, $n=4$ | 0.002 | 0.0005 | 1000 / 4000 | 7.1e-5 |
    | r-RESPA, $n=8$ | 0.004 | 0.0005 | 500 / 4000 | 2.5e-4 |
    | r-RESPA, $n=4$ | 0.004 | 0.001 | 500 / 2000 | 2.8e-4 |
    | r-RESPA, $n=10$ | 0.005 | 0.0005 | 400 / 4000 | 3.8e-4 |
    | r-RESPA, $n=16$ | 0.008 | 0.0005 | 250 / 4000 | 9.8e-4 |

    With eight times fewer non-bonded force evaluations ($\Delta t=0.004\tau$) the energy fluctuation is 2.5e-4 per molecule, comparable to the rigid model with RATTLE at the same step (1.4e-4) and far below velocity Verlet on the flexible model at that step (2.8e-3). At fixed $\Delta t$ the inner step barely matters (2.5e-4 versus 2.8e-4): the remaining error comes from the slow kicks.

!!! example "Stability windows of the two-frequency oscillator"
    $\omega_f=1$, $\omega_s=0.2$, exact trace Eq. [[#trace]] scanned in $\theta$:

    | $k$ | unstable $\theta$ interval | width | estimate $\omega_s^2 k\pi/\omega_f$ |
    |---|---|---|---|
    | 1 | [3.0209, 3.1416] | 0.1207 | 0.1257 |
    | 2 | [6.0427, 6.2832] | 0.2405 | 0.2513 |
    | 3 | [9.0660, 9.4248] | 0.3587 | 0.3770 |

    Each window ends exactly at $k\pi$ and its width grows with $\Delta t$ as Eq. [[#window]] predicts, within 4–5 % (the estimate keeps only the leading terms in $\eta$). Velocity Verlet on the total force is stable up to $\Delta t=1.961$, below the first window.

!!! example "Resonance in the liquid"
    Same triatomics, inner step fixed at $0.0005\tau$, outer step increased. Half the fastest period is $\pi/\omega_{\max}=0.0257\tau$.

    | $\Delta t/\tau$ | 0.005 | 0.010 | 0.015 | 0.020 | 0.0225 | 0.024 | 0.025 | 0.0255 | 0.026 | 0.0265 | 0.0275 | 0.030 |
    |---|---|---|---|---|---|---|---|---|---|---|---|---|
    | $\omega_{\max}\Delta t/\pi$ | 0.19 | 0.39 | 0.58 | 0.78 | 0.88 | 0.94 | 0.97 | 0.99 | 1.01 | 1.03 | 1.07 | 1.17 |
    | rms$(\mathcal H)/M$ | 3.8e-4 | 1.6e-3 | 3.7e-3 | 9.0e-3 | 1.4e-2 | 1.6e-2 | 6.9e-2 | 0.31 | 0.12 | 0.094 | 0.32 | 0.54 |

    The error rises smoothly (roughly as $\Delta t^2$) up to $0.94\pi/\omega_{\max}$, jumps twentyfold in a narrow peak just below $\pi/\omega_{\max}$, falls again just above it, as the model predicts, and then grows because the slow Lennard-Jones kicks themselves become too coarse. From $\Delta t=0.04\tau$ the runs are unstable.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 3.5 (multiple time steps: the three-part Liouville operator, Eqs. (3.54)–(3.56), and Code 3.6), Sec. 5.4 (division of the Lennard-Jones potential into shells with switching functions, Eq. (5.27), following Procacci and Marchi; the $r^2$ geometrical argument). A&T do not use the name r-RESPA; the scheme is that of M. E. Tuckerman, B. J. Berne and G. J. Martyna, "Reversible multiple time scale molecular dynamics", *J. Chem. Phys.* **97**, 1990–2001 (1992), cited in A&T Sec. 3.5 (DOI to verify; the paper itself is not in the library). A&T do not discuss resonance; the two-frequency stability analysis, Eqs. [[#trace]] and [[#window]], is derived here, and the 4–5 fs rule of thumb is common practice, not taken from a book in the library. Calculations in `Claude outputs/part7_molecular_simulation_batch4a.py`, section D, with routines in `Claude outputs/md_lib.py`.
