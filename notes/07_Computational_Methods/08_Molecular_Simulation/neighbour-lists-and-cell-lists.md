---
id: neighbour-lists-and-cell-lists
title: Neighbour lists and cell lists - Verlet lists with a skin, the displacement criterion for updates, linked-cell decomposition, and the cost of each in a Lennard-Jones liquid
summary: With a cutoff, each atom interacts with a few dozen neighbours, yet checking all pairs costs N(N−1)/2 distance evaluations per step. A Verlet neighbour list stores, for each atom, the partners within a slightly larger radius r_l = r_c + skin and reuses it for many steps; it must be rebuilt before any unlisted atom can reach r_c, which is guaranteed if the two largest displacements since the last build sum to less than the skin. A cell list divides the box into cells of side at least r_c, so that partners are found in the 27 surrounding cells, making the cost proportional to N. In a 256-atom Lennard-Jones liquid a skin of 0.3σ minimizes the work, to 39 % of all pairs, with rebuilds every ten steps; for 11 000 atoms cells reduce the candidates from 6.0×10⁷ to 3.2×10⁶ pairs, of which 9 % are inside the cutoff.
status: in-progress
kind: algorithm
level: intermediate
tags: [neighbour-list, verlet-list, cell-list, linked-list, skin, cutoff, computational-cost, molecular-dynamics, monte-carlo, lennard-jones-liquid]
prerequisites: [periodic-boundary-conditions-and-cutoffs]
related: [molecular-dynamics-integrators, multiple-time-step-integration, amdahls-law-and-parallel-speedup]
key: criterion
order: 45
date: 2026-12-02
---

## Introduction

In a liquid with a cutoff of $2.5\sigma$ each atom has about 55 neighbours inside $r_c$, whatever the size of the system. Yet a program that loops over all pairs to find them does $N(N-1)/2$ distance calculations per step, and for $N=10^4$ that is $5\times10^7$ to find $3\times10^5$ interacting pairs. The force calculation itself is cheap; finding the pairs dominates.

**The familiar picture.** Atoms in a liquid move slowly compared with the time step: in one step of $0.005\tau$ a typical atom moves less than $0.01\sigma$. The set of neighbours of an atom therefore changes little from one step to the next, and a list made now is still almost right ten steps later.

**The result.** A **Verlet neighbour list** records the partners within $r_l=r_c+\Delta$, where $\Delta$ is the **skin**, and is reused until the atoms have moved far enough that an unlisted partner could have entered $r_c$; a simple **displacement criterion** decides when to rebuild. A **cell list** sorts atoms into cells of side at least $r_c$, so the partners of an atom lie in its own and the 26 adjacent cells, and the cost grows as $N$ rather than $N^2$. Large simulations build Verlet lists from cell lists.

**How this note gets there.** It describes the Verlet list and proves the update criterion, gives the cost of both methods with the trade-off in the skin, and measures them in Lennard-Jones liquids of 256 to 10 976 atoms.

## Notation

- $N$ atoms, cubic box of side $L$, density $\rho$, cutoff $r_c$, list radius $r_l=r_c+\Delta$.
- $\mathbf d_i=\mathbf r_i(t)-\mathbf r_i(t_0)$: displacement of atom $i$ since the list was built at $t_0$.
- $n_c=\lfloor L/r_c\rfloor$ cells per side, of side $\ell=L/n_c\ge r_c$.

## The Verlet neighbour list

At time $t_0$, find every pair with $r_{ij}<r_l$ (minimum image) and store it. At later steps, compute forces only for listed pairs, keeping those with $r_{ij}<r_c$. The list must contain every pair inside $r_c$ at every step until the next rebuild.

**When to rebuild.** A pair not on the list had $r_{ij}(t_0)\ge r_l$. By the triangle inequality,

$$
r_{ij}(t)\ge r_{ij}(t_0)-|\mathbf d_i|-|\mathbf d_j|\ge r_l-|\mathbf d_i|-|\mathbf d_j| ,
$$

so it cannot be inside $r_c$ as long as $|\mathbf d_i|+|\mathbf d_j|<r_l-r_c=\Delta$. The sum is largest for the two atoms with the largest displacements, so a safe rule is

$$
\max_i|\mathbf d_i|+\max_{j\ne i}|\mathbf d_j|>\Delta\quad\Rightarrow\quad\text{rebuild}.
\label{criterion}
$$

The test costs $O(N)$ per step and is conservative: the two fastest atoms are rarely next to each other. With this rule the forces are exactly those of an all-pairs calculation; a fixed rebuild interval instead risks missing pairs, without warning.

**Cost.** The list holds about $\tfrac12N\cdot\tfrac43\pi r_l^3\rho$ pairs. Each step costs the list length; each rebuild costs a full pair search. A thicker skin means rarer rebuilds but a longer list. With $\bar n$ steps between rebuilds, the work per step is roughly

$$
W(\Delta)\approx\frac{2}{3}\pi(r_c+\Delta)^3\rho N+\frac{W_{\rm build}}{\bar n(\Delta)},
\label{costv}
$$

and $\bar n$ grows roughly linearly with $\Delta$ (atoms must travel a distance of order $\Delta/2$). If the rebuild is an all-pairs search, $W_{\rm build}=N(N-1)/2$, the method remains $O(N^2)$, and the gain is a constant factor that grows with $N$.

## Cell lists

Divide the box into $n_c^3$ cubic cells of side $\ell=L/n_c\ge r_c$. Each atom is assigned to a cell in $O(N)$ operations, usually stored as a **linked list**: an array giving the first atom of each cell (the head) and, for each atom, the next atom in the same cell. Since $\ell\ge r_c$, every partner of an atom within $r_c$ lies in its own cell or one of the 26 adjacent ones (with periodic wrap-around). Visiting each pair of neighbouring cells once, the number of candidate pairs per force evaluation is

$$
N_{\rm cand}\approx\tfrac12N\cdot27\,\ell^3\rho ,
\label{costc}
$$

independent of $L$ at fixed density: the cost is $O(N)$. The fraction of candidates inside $r_c$ is $\tfrac43\pi r_c^3/(27\ell^3)\le4\pi/81=0.155$ (for $\ell=r_c$), so most candidates are rejected. Smaller cells, with all cells within $r_c$ of the central one visited, improve that fraction at the cost of more cells; in the limit the cells are so small that each holds at most one atom, the list of cells in range is fixed once, and no linked list is needed. At least three cells per side are needed; otherwise the 27 neighbouring cells include the same cell more than once and the method gains nothing.

**Combining the two.** Large simulations build the Verlet list from a cell list with $\ell\ge r_l$: the rebuild becomes $O(N)$ and the steps between rebuilds use the compact list. Monte Carlo uses the same structures, with single-atom moves updating one atom's cell.

## Worked examples

!!! example "Pairs examined per force evaluation"
    Lennard-Jones liquid-like configurations (fcc lattice plus random displacements of 0.1$\sigma$) at $\rho^*=0.8442$, $r_c=2.5\sigma$; cells built with side $\ge2.8\sigma$, Verlet list with $r_l=2.8\sigma$:

    | $N$ | all pairs | cell candidates | estimate Eq. [[#costc]] | Verlet list | estimate $\tfrac23\pi r_l^3\rho N$ | inside $r_c$ |
    |---|---|---|---|---|---|---|
    | 864 | 372 816 | 372 816 | 373 248 | 32 813 | 33 534 | 23 551 |
    | 2048 | 2 096 128 | 883 712 | 884 736 | 77 812 | 79 489 | 55 878 |
    | 4000 | 7 998 000 | 1 726 000 | 1 728 000 | 151 944 | 155 252 | 109 053 |
    | 6912 | 23 884 416 | 1 863 810 | 1 880 386 | 262 490 | 268 276 | 188 234 |
    | 10 976 | 60 230 800 | 3 171 026 | 3 176 523 | 416 873 | 426 012 | 299 199 |

    At $N=864$ the box holds only three cells per side, so every pair is a candidate. From there the cell candidates grow linearly with $N$ (the cell side changes with $\lfloor L/r\rfloor$), while all pairs grow quadratically; at $N=10\,976$ the cells examine 19 times fewer pairs. The Verlet list is a further 7.6 times shorter, and 72 % of its pairs are inside $r_c$. The counts agree with the estimates to about 2 %; the list falls slightly short because the perturbed lattice is not uniform on the scale of $r_l$.

!!! example "Choosing the skin"
    256 atoms, $\rho^*=0.8442$, $T^*\approx0.73$, force-shifted Lennard-Jones with $r_c=2.5\sigma$, velocity Verlet with $\delta t=0.005\tau$ for $10\tau$ (2000 steps); list rebuilt by the all-pairs search (32 640 pairs) whenever Eq. [[#criterion]] fires:

    | skin $\Delta/\sigma$ | $r_l/\sigma$ | rebuilds | steps between rebuilds | mean list length | pairs examined per step | max $\lvert\mathcal H-\mathcal H_{\rm all\ pairs}\rvert/N$ |
    |---|---|---|---|---|---|---|
    | 0.0 | 2.5 | 2001 | 1.0 | 7013 | 39 669 | 0 |
    | 0.1 | 2.6 | 524 | 3.8 | 7756 | 16 308 | 0 |
    | 0.2 | 2.7 | 287 | 7.0 | 8604 | 13 289 | 0 |
    | 0.3 | 2.8 | 193 | 10.4 | 9603 | 12 753 | 0 |
    | 0.4 | 2.9 | 144 | 13.9 | 10 769 | 13 118 | 0 |
    | 0.5 | 3.0 | 113 | 17.7 | 12 073 | 13 918 | 0 |
    | 0.7 | 3.2 | 76 | 26.3 | 14 891 | 16 132 | 0 |

    The steps between rebuilds grow roughly linearly with the skin, and the work has a broad minimum at $\Delta=0.3\sigma$ ($r_l=2.8\sigma$): 39 % of the all-pairs work. The energies agree with an all-pairs simulation to the last bit, confirming that the criterion never misses a pair. In this pure-NumPy code the wall time does not follow the pair counts, because vectorized all-pairs evaluation is efficient for small $N$; the counts are the meaningful measure of the algorithm.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 5.3.1 (the Verlet neighbour list with a skin, Fig. 5.3 and Code 5.1; automatic updating when the two largest displacements exceed $r_l-r_c$; the trade-off in $r_l$, Fig. 5.4, with a significant speed-up up to $r_l^*\approx2.8$ for a few hundred atoms), Sec. 5.3.2 (cell structures and linked lists, Fig. 5.5; cell side greater than the cutoff; $27N\rho\ell^3$ interactions, $13.5N\rho\ell^3$ using Newton's third law, and a speed-up of about $L^3/27\ell^3$; linked lists; lists unprofitable for $N\approx100$; linked lists in Monte Carlo; domain decomposition on parallel computers; cells holding at most one particle). Building the Verlet list from cells is common practice, described here rather than taken from A&T. The triangle-inequality proof of the criterion and the cost estimates Eqs. [[#costv]] and [[#costc]] are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch4a.py`, section F, with routines (`verlet_list`, `cell_pairs`) in `Claude outputs/md_lib.py`.
