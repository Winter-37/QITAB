---
id: metropolis-algorithm-and-detailed-balance
title: The Metropolis algorithm and detailed balance - Markov chains, stationarity and balance, the Metropolis acceptance rule, single-particle moves, the maximum displacement, and tests on the Ising model and the Lennard-Jones liquid
summary: A Markov chain whose transition probabilities leave the Boltzmann distribution invariant, and which can reach every state, generates configurations with that distribution without the partition function ever being computed. Detailed balance, ρ_m π_mn = ρ_n π_nm, is a sufficient condition; the Metropolis choice proposes a symmetric trial move and accepts it with probability min(1, e^{−βΔU}), counting the old state again when the move is rejected. For particles, one atom is displaced at random within a cube of side 2δr_max, and only its own interactions are recomputed. Worked examples: a two-state chain converging to its stationary vector, a cyclic chain that satisfies balance without detailed balance, the 2D Ising model against exact enumeration and Onsager's solution, Lennard-Jones Monte Carlo against canonical and microcanonical molecular dynamics, and the effect of the maximum displacement on efficiency.
status: in-progress
kind: algorithm
level: intermediate
tags: [metropolis-algorithm, markov-chain, detailed-balance, stationary-distribution, ergodicity, acceptance-ratio, ising-model, onsager-solution, lennard-jones-liquid, canonical-ensemble, monte-carlo]
prerequisites: [monte-carlo-integration-and-importance-sampling, statistical-ensembles-and-partition-functions]
related: [npt-and-grand-canonical-monte-carlo, block-averaging-and-statistical-errors, thermostats, fluctuations-and-response-functions, matrix-eigenvalue-problem]
key: metro
order: 120
date: 2026-12-03
---

## Introduction

Importance sampling needs configurations drawn from $\rho\propto e^{-\beta U}$, a distribution known only up to its normalization and concentrated in an exponentially small part of configuration space ([[monte-carlo-integration-and-importance-sampling]]). The Metropolis method of 1953 generates such configurations by building a random walk whose long-run visiting frequencies are the Boltzmann weights.

**The familiar picture.** A random walk on a network of states: from each state, step to a neighbour with some probability. After many steps the fraction of time spent in each state no longer depends on where the walk started. The question is how to choose the step probabilities so that this limiting fraction is $e^{-\beta U}/Z$.

**The result.** A **Markov chain** with transition matrix $\pi$ converges to a **stationary distribution** $\rho$, with $\rho\pi=\rho$, if it is ergodic. The sufficient condition of **detailed balance**, $\rho_m\pi_{mn}=\rho_n\pi_{nm}$, involves only ratios $\rho_n/\rho_m=e^{-\beta(U_n-U_m)}$, so the partition function is never needed. The **Metropolis** rule proposes a move symmetrically and accepts it with probability $\min(1,e^{-\beta\Delta U})$; a rejected move counts the old state again. The **maximum displacement** of the trial moves controls efficiency, not correctness.

**How this note gets there.** It defines Markov chains and their stationary distribution, derives the Metropolis rule from detailed balance, describes the single-particle algorithm and its tuning, and tests it on exactly solvable and well-studied systems.

## Notation

- States $m,n$ (configurations) with target probabilities $\rho_m\propto e^{-\beta U_m}$.
- $\pi_{mn}$: probability of moving from $m$ to $n$ in one step, $\sum_n\pi_{mn}=1$; $\alpha_{mn}$: probability of proposing $n$ from $m$; $\mathrm{acc}_{mn}$: probability of accepting it, so $\pi_{mn}=\alpha_{mn}\mathrm{acc}_{mn}$ for $m\ne n$.
- A row vector $\rho^{(t)}$ holds the probabilities after $t$ steps: $\rho^{(t+1)}=\rho^{(t)}\pi$.

## Markov chains and their limit

A Markov chain is a sequence of states in which each step depends only on the current state. If every state can be reached from every other in a finite number of steps (**irreducibility**) and the chain does not cycle deterministically (**aperiodicity**), then $\rho^{(t)}$ converges, from any start, to the unique distribution with

$$
\sum_m\rho_m\pi_{mn}=\rho_n\quad\text{for all }n,
\label{balance}
$$

the left eigenvector of $\pi$ with eigenvalue 1 ([[matrix-eigenvalue-problem]]). The other eigenvalues have modulus below 1 and set the rate of convergence: the slowest one, $\lambda_2$, makes the memory of the start decay as $|\lambda_2|^t$. Time averages along one long trajectory then equal averages over $\rho$, with errors falling as the inverse square root of the run length (the statistical inefficiency of [[block-averaging-and-statistical-errors]] counts how many steps make one independent sample).

**Detailed balance.** A simpler, sufficient condition is that the probability flux between every pair of states balances separately:

$$
\rho_m\pi_{mn}=\rho_n\pi_{nm}.
\label{detbal}
$$

Summing over $m$ and using $\sum_m\pi_{nm}=1$ gives Eq. [[#balance]]. Detailed balance is not necessary: a chain may circulate probability around loops and still be stationary. Sweeping through the atoms in order rather than at random is an example of a valid scheme without detailed balance for each step.

## The Metropolis rule

Choose a symmetric proposal, $\alpha_{mn}=\alpha_{nm}$. Then Eq. [[#detbal]] requires

$$
\frac{\mathrm{acc}_{mn}}{\mathrm{acc}_{nm}}=\frac{\rho_n}{\rho_m}=e^{-\beta(U_n-U_m)} .
$$

The Metropolis solution takes the larger of the two acceptances equal to 1:

$$
\mathrm{acc}_{mn}=\min\left(1,e^{-\beta(U_n-U_m)}\right),\qquad \pi_{mm}=1-\sum_{n\ne m}\pi_{mn}.
\label{metro}
$$

Downhill moves are always accepted; uphill moves are accepted with the Boltzmann factor, by comparing it with a uniform random number. A rejected move leaves the system in state $m$, which is **counted again** in the averages; omitting it biases the result. Other solutions exist, for example the symmetric (Barker) rule $\mathrm{acc}_{mn}=\rho_n/(\rho_m+\rho_n)$. Among chains with the same proposal, larger off-diagonal transition probabilities give smaller statistical inefficiency (Peskun's ordering), and Metropolis is optimal in that sense. Only energy differences appear, so neither the partition function nor absolute energies are needed.

## Single-particle moves in a fluid

1. Pick an atom $i$ at random.
2. Displace it uniformly within a cube of side $2\delta r_{\max}$ centred on its position, a symmetric proposal; apply periodic boundaries.
3. Compute $\Delta U=\sum_{j\ne i}[v(r^{\rm new}_{ij})-v(r^{\rm old}_{ij})]$, $O(N)$ work, or $O(1)$ with cell lists. Long-range corrections are the same before and after and cancel.
4. Accept with Eq. [[#metro]]; otherwise keep the old configuration.

$N$ such attempts make one **sweep** (cycle), whose cost is comparable to one molecular-dynamics step. Averages are collected after each sweep or more often. Nothing in the method involves velocities: Monte Carlo samples configurations only, and kinetic contributions are added analytically.

**The maximum displacement.** Tiny steps are almost always accepted but move nothing; huge steps are almost always rejected. Neither choice biases the result, only the efficiency. An acceptance ratio near 0.5 is the traditional target, but there is no theorem behind it, and different measures of efficiency (decorrelation of the energy, distance travelled) peak at different values. Adjusting $\delta r_{\max}$ during equilibration is fine; during production it must be fixed, because a proposal that depends on the history breaks the Markov property.

**Hard cores.** For hard spheres a move is accepted if it creates no overlap and rejected otherwise; Monte Carlo is then particularly simple.

## Worked examples

!!! example "Two Markov chains"
    The two-state chain $\pi=\begin{pmatrix}0.6&0.4\\0.3&0.7\end{pmatrix}$ started at $(0.5,0.5)$ gives $(0.45,0.55)$, $(0.435,0.565)$ and $(0.42874,0.57125)$ after 1, 2 and 5 steps, converging as $0.3^t$ (the second eigenvalue) to the stationary vector $(3/7,4/7)=(0.428571,0.571429)$. Every two-state stationary chain satisfies detailed balance: $\rho_1\pi_{12}-\rho_2\pi_{21}=0$.

    The cyclic chain with $\pi_{12}=\pi_{23}=\pi_{31}=0.6$ and all other entries 0.2 has the uniform stationary distribution, but the flux from state 1 to 2 is 0.200 and from 2 to 1 only 0.067: balance holds, detailed balance does not.

!!! example "The 2D Ising model"
    $E=-J\sum_{\langle ij\rangle}s_is_j$ on a square lattice with periodic boundaries, $J=k_B=1$; Metropolis spin flips on the two checkerboard sublattices in turn (the spins of one sublattice do not interact, so flipping them in parallel is valid).

    **Against exact enumeration**, 4×4 lattice (all 65 536 states summed), $2\times10^5$ sweeps:

    | $T$ | exact $\langle e\rangle$ | Metropolis $\langle e\rangle$ | exact $\langle\lvert m\rvert\rangle$ | Metropolis $\langle\lvert m\rvert\rangle$ |
    |---|---|---|---|---|
    | 1.5 | −1.95064 | −1.95093(51) | 0.98617 | 0.98626(17) |
    | 2.269 | −1.56577 | −1.5661(18) | 0.84392 | 0.84410(80) |
    | 3.0 | −1.01707 | −1.0178(21) | 0.60129 | 0.6023(11) |

    All agree within one standard error.

    **Against the infinite lattice**, 64×64 lattice, $10^4$ sweeps; Onsager's energy (elliptic-integral form, checked against the numerical derivative of the integral form of the free energy to six digits) and spontaneous magnetization, critical temperature $T_c=2/\ln(1+\sqrt2)=2.2692$:

    | $T$ | 1.5 | 2.0 | 2.2 | 2.269 | 2.4 | 3.0 | 4.0 |
    |---|---|---|---|---|---|---|---|
    | Metropolis $\langle e\rangle$ | −1.95121(12) | −1.74521(53) | −1.5487(13) | −1.4313(29) | −1.2060(15) | −0.81783(42) | −0.55694(31) |
    | Onsager $e$ | −1.95112 | −1.74556 | −1.54649 | −1.41511 | −1.20397 | −0.81731 | −0.55727 |
    | Metropolis $\langle\lvert m\rvert\rangle$ | 0.9865 | 0.9112 | 0.790 | 0.643 | 0.169 | 0.043 | 0.026 |
    | Onsager $m$ | 0.9865 | 0.9113 | 0.785 | 0.377 | 0 | 0 | 0 |
    | acceptance | 0.013 | 0.079 | 0.149 | 0.194 | 0.281 | 0.461 | 0.610 |

    For $T\le2.0$ and $T\ge3.0$ the energies agree with Onsager's to within 0.0006. Near $T_c$ (2.2–2.4) the finite lattice differs from the infinite one: correlations reach the box size, the energy is 0.016 too low at $T_c$, and $\langle|m|\rangle$ stays finite above $T_c$, decreasing with lattice size. Single-flip Metropolis also slows down near $T_c$, which is why cluster algorithms exist.

!!! example "The Lennard-Jones liquid: Monte Carlo against molecular dynamics"
    256 atoms, $\rho^*=0.8442$, $T^*=0.7208$, force-shifted potential ($r_c=2.5\sigma$), $\delta r_{\max}=0.15\sigma$ (acceptance 0.257), $24\,000$ sweeps. The running energy, updated move by move, equals a full recalculation at the end to 8 digits.

    | method | $\langle U\rangle/N$ | $P^*$ |
    |---|---|---|
    | Metropolis Monte Carlo (canonical) | −4.5615(22) | 1.435(11) |
    | Langevin molecular dynamics (canonical, $\gamma=1$, $40\,000$ steps) | −4.5629(29) | 1.430(16) |
    | microcanonical molecular dynamics at the same mean temperature | −4.5570(8) | 1.457(5) |

    The two canonical methods agree. The microcanonical average is higher by about 0.005 per atom and 0.025 in pressure: averages in different ensembles differ by terms of order $1/N$ ([[fluctuations-and-response-functions#lpv]]), which are visible for 256 atoms at this precision.

    **The maximum displacement** (2000 sweeps each from the same state):

    | $\delta r_{\max}/\sigma$ | 0.02 | 0.05 | 0.10 | 0.15 | 0.20 | 0.30 | 0.50 |
    |---|---|---|---|---|---|---|---|
    | acceptance | 0.865 | 0.678 | 0.422 | 0.257 | 0.158 | 0.065 | 0.016 |
    | statistical inefficiency of $U$ (sweeps) | 18 | 15 | 13 | 15 | 16 | 22 | 26 |
    | mean-square displacement per sweep ($10^{-4}\sigma^2$) | 0.6 | 2.5 | 6.1 | 7.3 | 7.1 | 4.9 | 2.0 |

    The energy decorrelates fastest near acceptance 0.4 and atoms travel farthest per sweep near 0.2. The optimum is broad, and the two measures do not agree on where it lies; the statistical inefficiencies from 2000 sweeps are uncertain by about 15 %.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 4.3 (Markov chains, the two-state example, Eqs. (4.12)–(4.18); microscopic reversibility, Eqs. (4.19)–(4.20); the Metropolis and Barker solutions, Eqs. (4.21)–(4.22); convergence, Eq. (4.23); Peskun's ordering, Eqs. (4.24)–(4.26); bottlenecks and ergodicity), Sec. 4.4 (single-particle moves, Figs. 4.2–4.4, Eqs. (4.27)–(4.29); recounting rejected states; adjusting $\delta r_{\max}$ and the 0.5 versus 0.1 acceptance question; sequential selection; multi-particle moves; hard spheres; Codes 4.3–4.4). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Secs. 5.2–5.4 (Ising models, $T_c=2/\ln(1+\sqrt2)$), Sec. 5.5.3 (detailed balance and the Metropolis rule, Eqs. (5.17)–(5.21)), Sec. 5.5.4 (initialization and run length), Sec. 6.7 (Monte Carlo of the Lennard-Jones fluid, Eq. (6.38)). Onsager's energy and spontaneous magnetization of the square-lattice Ising model are standard results, not given in a book in the library; the formulas used are checked against each other numerically and against the Metropolis data (to verify against a statistical-mechanics text). Calculations in `Claude outputs/part7_molecular_simulation_batch5a.py`, section R.
