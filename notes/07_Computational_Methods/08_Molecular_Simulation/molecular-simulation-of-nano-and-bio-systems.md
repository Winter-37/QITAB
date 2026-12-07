---
id: molecular-simulation-of-nano-and-bio-systems
title: Molecular simulation of nano and bio systems - scales and the time-scale problem, biomolecular and cross-material force fields, nanoclusters and surface fractions, Lennard-Jones cluster structures, membranes and the Helfrich spectrum, enhanced sampling, coarse graining and QM/MM
summary: Proteins, membranes and nanoparticles combine the methods of this chapter with large sizes (10⁴–10⁷ atoms), long time scales (microseconds to seconds) and heterogeneous chemistry. This note surveys what changes, qualitatively, with small calculations to anchor it. Biomolecular force fields with rigid water and particle-mesh Ewald are standard; interfaces between biomolecules and inorganic materials need cross-material parameters, sometimes with polarization. In nanoclusters a large fraction of atoms lies at the surface (39 % at about 1000 atoms) and structures differ from the bulk crystal: relaxed Lennard-Jones 13- and 55-atom icosahedra lie 3.4 and 11.0 ε below the cuboctahedral fragments of the fcc crystal and equal the published global minima. Membranes are described at long wavelengths by the Helfrich bending energy, which predicts sub-nanometre undulations for typical patches. Time scales beyond direct simulation call for enhanced sampling, coarse graining, and QM/MM where chemistry happens.
status: in-progress
kind: theory
level: introductory
tags: [biomolecular-simulation, nanoclusters, lennard-jones-clusters, icosahedron, magic-numbers, surface-fraction, membranes, helfrich-energy, coarse-graining, enhanced-sampling, qm-mm, force-fields, molecular-simulation]
prerequisites: [force-fields-and-model-potentials, water-box-simulation]
related: [particle-mesh-ewald-and-pppm, constraint-dynamics-shake-and-rattle, thermostats, npt-and-grand-canonical-monte-carlo, dmet-embedding-hamiltonian, born-oppenheimer-approximation]
key: helfrich
order: 160
date: 2026-12-03
---

## Introduction

Molecular simulation is most visible in biology and nanoscience: protein folding and binding, ion channels, lipid membranes, drug design, nanoparticles and their surfaces. The methods are the ones of this chapter, but the systems are large, heterogeneous and slow.

**The familiar picture.** The Lennard-Jones liquid of the previous sections has one kind of atom, a structure that relaxes in picoseconds, and no surfaces. A solvated protein has tens of thousands of atoms of dozens of types, water, ions, a hierarchy of motions from bond vibrations (10 fs) to folding (microseconds to seconds), and interfaces. A nanoparticle is a piece of solid that is mostly surface.

**The result.** Three things change. **Models** must describe many chemistries and their cross-interactions; biomolecular force fields and rigid water models are the workhorses, and interfaces with materials need special parameters. **Sizes** bring surface effects and structures that differ from the bulk: small clusters prefer **icosahedral** packing, and a 1000-atom particle has 39 % of its atoms at the surface. **Time scales** exceed direct simulation, so slow processes are reached through **enhanced sampling**, **coarse-grained models**, or continuum descriptions such as the **Helfrich** energy of membranes; where bonds form or break, **QM/MM** treats a small region quantum mechanically.

**How this note gets there.** It sets out the scales, then models, nanoclusters, membranes and the strategies for the time-scale problem, with three worked calculations.

## Scales

| system | atoms | typical step | processes of interest |
|---|---|---|---|
| small protein in water | $10^4$–$10^5$ | 2 fs (bonds to H constrained) | side-chain motion (ps–ns), loop motion (ns–μs), folding and binding (μs–s) |
| lipid bilayer patch | $10^5$–$10^6$ | 2 fs | lipid diffusion (ns), undulations (ns–μs), fusion, pore formation (μs–ms) |
| metal nanoparticle | $10^2$–$10^5$ | 1–5 fs | surface diffusion, melting, ligand adsorption, catalysis |

With one force evaluation per femtosecond step, a microsecond needs $10^9$ steps. Direct simulation therefore reaches microseconds for $10^5$ atoms on special-purpose or large parallel hardware, and slower processes must be sampled indirectly.

## Models

- **Biomolecular force fields** (AMBER, CHARMM, OPLS, GROMOS families) are class I force fields ([[force-fields-and-model-potentials]]) parameterized for amino acids, nucleic acids, lipids and sugars, consistently with a particular water model. They are used with constrained bonds to hydrogen ([[constraint-dynamics-shake-and-rattle]]), particle-mesh Ewald ([[particle-mesh-ewald-and-pppm]]), and canonical thermostats and barostats ([[thermostats]]).
- **Water** is usually a rigid three- or four-site model ([[water-box-simulation]]); ions are Lennard-Jones spheres with charges, parameterized for that water.
- **Cross-material interfaces.** For a peptide adsorbing on gold, a Lennard-Jones model of the metal with standard combining rules captures trends in adsorption, but it favours adsorption on hollow sites, whereas first-principles calculations prefer sites on top of surface atoms. Models parameterized on first-principles data, with virtual sites and a mobile dipole representing the metal's polarization, correct this. The general lesson: the cross terms between unlike materials are where generic force fields are least reliable.
- **Polarization.** Fixed charges include polarization only on average; induced dipoles or charges, or fluctuating charges, are needed when the environment changes strongly (ions crossing a membrane, interfaces).

## Nanoclusters

A cluster of a few hundred atoms is between molecule and solid: its properties depend on size, a large fraction of its atoms is at the surface, and its structure need not be a piece of the bulk crystal. For metals and rare gases, small clusters are often **icosahedral**: an icosahedron puts every surface atom on a close-packed face and gives the central region more nearest-neighbour contacts than an fcc fragment, at the cost of strain that grows with size. Larger clusters switch to decahedral and eventually fcc structures. Complete shells give **magic numbers** (13, 55, 147, ...), sizes of special stability. For semiconductors, dangling bonds reconstruct the surface and small clusters bear little resemblance to the bulk; electronic structure, not a pair potential, is then needed (periodic and cluster electronic structure in Part 4).

**Finding structures.** The number of local minima grows exponentially with size, so global optimization (basin hopping, genetic algorithms, simulated annealing) is used; the Lennard-Jones clusters are the standard test set.

## Membranes

Amphiphilic lipids self-assemble into bilayers whose long-wavelength shape fluctuations are described by the Helfrich energy, an integral of the squared mean curvature with bending modulus $\kappa$. For small height deviations $h(x,y)$ of a tensionless planar patch of area $A$,

$$
F=\frac{\kappa}{2A}\sum_{\mathbf k}k^4|\hat h(\mathbf k)|^2
\quad\Rightarrow\quad
\langle|\hat h(\mathbf k)|^2\rangle=\frac{Ak_BT}{\kappa k^4}
\label{helfrich}
$$

by equipartition (each mode is a harmonic degree of freedom). The $k^{-4}$ law is measured in simulations of membranes to extract $\kappa$. The mean-square height follows by summing over modes, $\langle h^2\rangle=A^{-1}\sum_{\mathbf k}k_BT/(\kappa k^4)$; with $\mathbf k=2\pi\mathbf n/L$ the sum is dominated by the longest wavelengths and gives

$$
\langle h^2\rangle\approx\frac{S_4}{16\pi^4}\frac{k_BTL^2}{\kappa},\qquad S_4=\sum_{\mathbf n\in\mathbb Z^2\setminus0}|\mathbf n|^{-4}=6.0268,
\label{h2}
$$

growing linearly with the patch area. Membrane simulations must therefore be large enough to contain the wavelengths of interest, and the box must be allowed to adjust its area (semi-isotropic pressure coupling).

## The time-scale problem

- **Enhanced sampling.** Umbrella sampling and free-energy perturbation compute free-energy differences along a chosen coordinate; parallel tempering exchanges configurations between replicas at different temperatures to cross barriers; metadynamics and related methods bias the system away from visited regions. Rare-event methods (transition path sampling, forward flux) sample reactive trajectories directly.
- **Coarse graining.** Groups of atoms become single beads with effective potentials, fitted for example by force matching, and dynamics is often stochastic (Langevin, dissipative particle dynamics). Time and length scales grow by orders of magnitude; chemical detail and dynamics become approximate.
- **Continuum and hybrid models.** Implicit solvent, reaction fields ([[reaction-field-and-spherical-truncation]]) and elastic membrane models replace molecular detail where it is not needed.
- **QM/MM.** When chemistry happens (enzyme catalysis, bond breaking at a surface), a small region is treated by electronic structure and the rest by a force field. The two couple through electrostatic embedding (the MM charges enter the QM Hamiltonian), van der Waals terms, and capping atoms or modified pseudopotentials where covalent bonds cross the boundary. Quantum-in-quantum embedding, such as the density-matrix embedding of [[dmet-embedding-hamiltonian]], is the electronic-structure analogue for strongly correlated fragments.

## Worked examples

!!! example "Surface atoms in fcc nanoparticles"
    Cuboctahedral fcc clusters with $k$ shells around a central atom have $N=(10k^3+15k^2+11k+3)/3$ atoms, of which $10k^2+2$ lie on the outer shell. Built explicitly, with "surface" meaning fewer than 12 nearest neighbours:

    | $k$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
    |---|---|---|---|---|---|---|---|---|
    | $N$ | 13 | 55 | 147 | 309 | 561 | 923 | 1415 | 2057 |
    | surface atoms | 12 | 42 | 92 | 162 | 252 | 362 | 492 | 642 |
    | surface fraction | 0.92 | 0.76 | 0.63 | 0.52 | 0.45 | 0.39 | 0.35 | 0.31 |

    The counts agree with the formulas. Extrapolating with them, the surface fraction is 0.38 at $10^3$ atoms, 0.19 at $10^4$, 0.093 at $10^5$ and 0.044 at $10^6$ (a gold particle about 30 nm across): it falls only as $N^{-1/3}$.

!!! example "Icosahedron versus fcc for Lennard-Jones clusters"
    Ideal Mackay icosahedra and cuboctahedra with nearest-neighbour distance $2^{1/6}\sigma$, relaxed to the nearest local minimum (BFGS, gradient below $3\times10^{-5}$):

    | $N$ | icosahedron $E/\varepsilon$ | cuboctahedron $E/\varepsilon$ | difference | published global minimum |
    |---|---|---|---|---|
    | 13 | −44.326801 | −40.884494 | 3.44 | −44.326801 |
    | 55 | −279.248470 | −268.276450 | 10.97 | −279.248470 |

    The icosahedra are lower by 8 % and 4 % of the binding energy, and they are the published global minima of these sizes to all six decimals. The advantage shrinks with size, consistent with the crossover to other structures in larger clusters.

!!! example "Membrane undulations"
    Summing Eq. [[#helfrich]] over the modes $\mathbf k=2\pi\mathbf n/L$ with $|\mathbf n|\le L/a$, $a=1$ nm, at $k_BT=1$:

    | $\kappa/k_BT$ | $L=10$ nm | $L=20$ nm | $L=50$ nm |
    |---|---|---|---|
    | 10 | 0.20 nm | 0.39 nm | 0.98 nm |
    | 20 | 0.14 nm | 0.28 nm | 0.70 nm |

    The direct sums agree with Eq. [[#h2]] to three digits, since the short-wavelength cutoff hardly matters for $k^{-4}$. The rms height grows linearly with $L$: for bending moduli of 10–20 $k_BT$, the order of magnitude for lipid bilayers, a 50 nm patch fluctuates by about a nanometre, a sizeable fraction of the 4–5 nm bilayer thickness.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 1.5 (biomolecular force fields, Table 1.2), Example 1.2 (peptide–gold potentials: Lennard-Jones metal parameters with combining rules, hollow-site versus on-top adsorption, polarizable and virtual-site models), Sec. 2.13 (fluid membranes, the Helfrich energy and the height spectrum, Eqs. (2.190)–(2.191)), Sec. 4.9 (parallel tempering), Ch. 9 (free energies and smarter Monte Carlo), Ch. 10 (rare events), Sec. 12.7 (coarse-grained potentials and force matching), Sec. 13.3 (QM/MM: embedding a quantum region in a classical one, capping atoms, electrostatic coupling; Fig. 13.1). Martin, *Electronic Structure: Basic Theory and Practical Methods* (Cambridge University Press, 2004), Sec. 2.9 (nanomaterials between molecules and condensed matter: size-dependent properties, surface fraction, magic numbers, semiconductor clusters and fullerenes). The published Lennard-Jones global minima are from the tables of the Cambridge Cluster Database (D. J. Wales and J. P. K. Doye, "Global optimization by basin-hopping and the lowest energy structures of Lennard-Jones clusters containing up to 110 atoms", *J. Phys. Chem. A* **101**, 5111–5116 (1997); DOI to verify). The scales table and step-count arithmetic are order-of-magnitude statements written here; the cluster counting formulas and the lattice sum $S_4$ are computed, not quoted. Calculations in `Claude outputs/part7_molecular_simulation_batch5b.py`, section X.
