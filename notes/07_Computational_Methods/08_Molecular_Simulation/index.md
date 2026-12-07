How to simulate many classical particles: the model potential, the integration of Newton's equations, periodic boundaries and cutoffs, long-range electrostatics, temperature and pressure control, the analysis of trajectories, and Monte Carlo sampling. The sources are Allen and Tildesley, *Computer Simulation of Liquids*, and the Delft notes of Vlugt, van der Eerden, Dijkstra, Smit and Frenkel.

## What this chapter is about

Statistical mechanics (Part 1, Chapter 4) says which averages over microstates give thermodynamics and transport. Molecular simulation computes those averages for a model of thousands to millions of atoms:

- **molecular dynamics** follows the trajectory of the model in time and takes time averages;
- **Monte Carlo** generates configurations with the probabilities of an ensemble and takes ensemble averages.

Both need a potential-energy function cheap enough to evaluate millions of times, a way to represent a bulk system with few particles, and honest error bars.

## Why it matters

- **Liquids, solutions and soft matter** have no small unit cell and no simple analytic theory; simulation is the main computational tool for their structure, thermodynamics and dynamics.
- **Biomolecules and materials** (final sections of this chapter) are simulated with force fields parameterized from electronic-structure calculations of Part 4.
- **Ab initio molecular dynamics** uses the same integrators, thermostats and analysis with forces from electronic structure ([[velocity-verlet-and-symplectic-integration]], [[born-oppenheimer-approximation]]).

## The main ideas, in order

1. **Model potentials:** many-body expansion, effective pair potentials, Lennard-Jones and reduced units, molecular force fields.
2. **Integrators:** the Verlet family as one algorithm, Liouville-operator splitting, the Gear predictor–corrector, time-step checks.
3. **Constraints** (SHAKE, RATTLE) and **multiple time steps** (r-RESPA) for the fastest motions.
4. **Periodic boundaries and cutoffs:** minimum image, truncated, shifted and force-shifted potentials, tail corrections.
5. **Neighbour lists and cell lists**, which make the force calculation proportional to $N$.
6. **Long-range electrostatics:** Ewald summation, particle-mesh methods, truncation with neutralization and reaction fields.
7. **Ensembles and analysis:** thermostats and barostats; structure, diffusion and statistical errors from trajectories.
8. **Monte Carlo:** importance sampling, Metropolis and detailed balance, NPT and grand canonical moves.
9. **Complete applications:** liquid argon against experiment, a box of rigid water, and size scales and models for nanoparticles, clusters and membranes.

## How to read it

**Path.**

1. [[force-fields-and-model-potentials]]
2. [[molecular-dynamics-integrators]]
3. [[constraint-dynamics-shake-and-rattle]]
4. [[multiple-time-step-integration]]
5. [[periodic-boundary-conditions-and-cutoffs]]
6. [[neighbour-lists-and-cell-lists]]
7. [[ewald-summation]]
8. [[particle-mesh-ewald-and-pppm]]
9. [[reaction-field-and-spherical-truncation]]
10. [[thermostats]]
11. [[barostats]]
12. [[radial-distribution-function-and-structure]]
13. [[diffusion-msd-and-velocity-autocorrelation]]
14. [[block-averaging-and-statistical-errors]]
15. [[monte-carlo-integration-and-importance-sampling]]
16. [[metropolis-algorithm-and-detailed-balance]]
17. [[npt-and-grand-canonical-monte-carlo]]
18. [[lennard-jones-argon-simulation]]
19. [[water-box-simulation]]
20. [[molecular-simulation-of-nano-and-bio-systems]]

**Needs.** Lagrangian and Hamiltonian mechanics and the Liouville operator (Part 1, Chapter 1); ensembles, fluctuations and time-correlation functions (Part 1, Chapter 4); velocity Verlet and ODE integrators (Part 0, Chapter 8); the Born–Oppenheimer surface and intermolecular interactions (Part 4, Chapters 1, 14 and 17).

**Leads to.** Ab initio molecular dynamics and the simulation of reactive and quantum systems; force-field parameterization from electronic structure; periodic electronic structure (Part 4, Chapter 23, planned), which shares the Ewald method.

**Planned sections:** none at present.
