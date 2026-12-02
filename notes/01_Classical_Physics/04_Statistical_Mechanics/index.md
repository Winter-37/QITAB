The general theory that connects microscopic states to thermodynamics and to time-dependent behaviour: ensembles and partition functions, fluctuations and response functions, ergodicity and time-correlation functions. The sources are Allen and Tildesley, *Computer Simulation of Liquids*, Chapter 2, and the Delft notes of Vlugt, van der Eerden, Dijkstra, Smit and Frenkel.

## What this chapter is about

A macroscopic system is described by a handful of variables, yet its energy levels or its potential-energy surface involve astronomically many coordinates. This chapter states how averages over microstates give thermodynamics, and what else the microstates contain:

- which probability distribution over microstates corresponds to which macroscopic conditions (ensembles);
- how free energies, entropies and pressures follow from a single normalizing sum, the partition function;
- why fluctuations are tiny in macroscopic systems, and how their size measures heat capacities and compressibilities;
- when following one system in time is equivalent to averaging over an ensemble, and how correlations in time give transport coefficients and spectra.

## Why it matters

- **Computational thermochemistry** turns electronic energies and harmonic frequencies into enthalpies and free energies through molecular partition functions (Part 4, Chapter 17).
- **Molecular dynamics and Monte Carlo** sample particular ensembles; their averages, fluctuation formulas, transport coefficients and error bars all rest on this chapter (Part 7).
- **Response theory** in quantum chemistry has the same fluctuation–response structure as the classical formulas here (Part 4, Chapter 16).

## The main ideas, in order

1. **Ensembles** and the microcanonical postulate; the canonical distribution from a heat bath; thermodynamics from $Q$.
2. **Other ensembles** (isothermal–isobaric, grand canonical), their equivalence for large $N$, and the classical limit with the thermal wavelength and the configuration integral.
3. **Equipartition and the virial:** kinetic temperature and the pressure used in simulations.
4. **Fluctuation–response relations:** $C_V$, $\beta_T$, $C_P$ from variances; the $N^{-1/2}$ law; the ensemble dependence of fluctuations.
5. **Ergodicity:** time versus ensemble averages and how the equivalence fails.
6. **Time-correlation functions,** their properties, the Einstein frequency, Green–Kubo and Einstein relations, and the statistical error of time averages.

## How to read it

**Path.**

1. [[statistical-ensembles-and-partition-functions]]
2. [[fluctuations-and-response-functions]]
3. [[ergodicity-and-time-correlation-functions]]

**Needs.** Hamiltonian mechanics, phase space and Liouville's theorem (Chapter 1); probability (Part 0, Chapter 8); Fourier transforms for the spectra (Part 0, Chapter 4).

**Leads to.** Molecular simulation (Part 7), computational thermochemistry (Part 4, Chapter 17), and the quantum statistical mechanics of density operators (Part 2, Chapter 3).

**Planned sections:** Ideal gas, rotational and vibrational partition functions; Quantum statistics (Fermi–Dirac and Bose–Einstein); Free energy and chemical equilibrium.
