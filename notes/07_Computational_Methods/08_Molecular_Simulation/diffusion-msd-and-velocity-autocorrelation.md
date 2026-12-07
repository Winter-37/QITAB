---
id: diffusion-msd-and-velocity-autocorrelation
title: Diffusion from simulation - mean-square displacement and the Einstein relation, the velocity autocorrelation function and Green–Kubo, time origins and unwrapped coordinates, and the 1/L finite-size correction
summary: The self-diffusion coefficient follows from a trajectory in two equivalent ways, the long-time slope of the mean-square displacement divided by 6 and the time integral of the velocity autocorrelation function divided by 3. In practice the MSD is computed from unwrapped coordinates, averaged over many time origins and fitted in the linear regime; the VACF integral must be continued until it plateaus. In the Lennard-Jones liquid near the triple point the VACF turns negative after 0.14τ (an atom rebounds from its cage) and both routes give D = 0.031 for 500 atoms. Periodic boundaries slow diffusion through hydrodynamic self-interaction, D(L) = D∞ − 2.837297 k_BT/(6πηL): runs with 108 to 864 atoms show D rising by 12 % and extrapolate to D∞ = 0.0354, implying a shear viscosity η* ≈ 3.2.
status: in-progress
kind: algorithm
level: intermediate
tags: [diffusion-coefficient, mean-square-displacement, einstein-relation, velocity-autocorrelation-function, green-kubo, time-correlation-functions, finite-size-effects, hydrodynamics, shear-viscosity, lennard-jones-liquid, trajectory-analysis, molecular-dynamics]
prerequisites: [ergodicity-and-time-correlation-functions, molecular-dynamics-integrators, periodic-boundary-conditions-and-cutoffs]
related: [thermostats, block-averaging-and-statistical-errors, radial-distribution-function-and-structure]
key: msd
order: 95
date: 2026-12-03
---

## Introduction

Diffusion coefficients are the simplest transport properties a simulation can predict and among the most often compared with experiment (NMR, tracer measurements). They are also a common place for errors: wrapped coordinates, fits outside the linear regime, thermostats that damp the motion, and boxes too small for the hydrodynamics.

**The familiar picture.** [[ergodicity-and-time-correlation-functions]] derived the **Einstein relation**, $\langle|\Delta\mathbf r(t)|^2\rangle\to6Dt$, and the **Green–Kubo** formula, $D=\tfrac13\int_0^\infty\langle\mathbf v(0)\cdot\mathbf v(t)\rangle dt$, and showed that they are equivalent. This note is about computing them from a finite trajectory.

**The result.** The **mean-square displacement (MSD)** is ballistic ($\propto t^2$) at short times and linear at long times; $D$ is one sixth of the long-time slope. The **velocity autocorrelation function (VACF)** of a dense liquid decays within a fraction of a time unit, turns negative as atoms rebound from their neighbours, and its running integral reaches the same $D$. Both need **unwrapped coordinates** or velocities and averaging over **time origins**. In a periodic box, **hydrodynamic self-interaction** lowers $D$ by an amount proportional to $1/L$.

**How this note gets there.** It writes the estimators, the regimes of the MSD and the features of the VACF, gives the finite-size correction, and computes all of it for the Lennard-Jones liquid with four system sizes.

## Notation

- $\mathbf r_i(t)$: **unwrapped** position (not folded back into the box); $\Delta\mathbf r_i(t)=\mathbf r_i(t_0+t)-\mathbf r_i(t_0)$.
- $C(t)=\langle\mathbf v_i(t_0)\cdot\mathbf v_i(t_0+t)\rangle$: VACF, averaged over atoms and origins $t_0$; $C(0)=3k_BT/m$.
- $D$: self-diffusion coefficient; $D_L$ in a box of side $L$, $D_\infty$ for an infinite system; $\eta$: shear viscosity.

## Estimators

Averaging over atoms and over time origins $t_0$,

$$
\mathrm{MSD}(t)=\frac1{N}\sum_i\left\langle|\mathbf r_i(t_0+t)-\mathbf r_i(t_0)|^2\right\rangle_{t_0},\qquad
D=\lim_{t\to\infty}\frac{1}{6}\frac{d\,\mathrm{MSD}}{dt},
\label{msd}
$$

$$
D=\frac13\int_0^\infty C(t)\,dt,\qquad C(t)=\frac1N\sum_i\left\langle\mathbf v_i(t_0)\cdot\mathbf v_i(t_0+t)\right\rangle_{t_0}.
\label{vacf}
$$

- **Unwrapped coordinates.** If positions are folded into the box, an atom crossing a face jumps by $L$ and the MSD saturates at about $L^2/4$. Keep unwrapped positions (integrate without folding, or undo the folding with the image counter); the minimum image is used only for forces.
- **Time origins.** Every stored frame can serve as an origin; successive origins are correlated, so spacing them by a fraction of the correlation time loses little. The cost of a direct calculation is (number of origins) × (number of lags); the fast Fourier transform computes all lags at once after padding the series with zeros.
- **Fit range.** Use the slope, not $\mathrm{MSD}/6t$: the ballistic start adds a constant offset that $\mathrm{MSD}/6t$ removes only slowly. Fit where the local slope is constant and the statistics are good, roughly from a few velocity correlation times to a small fraction of the run length.
- **Short times.** $\mathrm{MSD}\approx(3k_BT/m)t^2$ (free flight), and $C(t)\approx C(0)(1-\tfrac12\omega_E^2t^2)$, with the Einstein frequency $\omega_E$ ([[ergodicity-and-time-correlation-functions#einsteinfreq]]).
- **Long times.** In a liquid $C(t)$ has a slowly decaying $t^{-3/2}$ tail from hydrodynamic vortex flow; its contribution to the integral is small in dense liquids but can be significant at lower density.
- **Thermostats.** Stochastic thermostats with large rates reduce $D$ ([[thermostats]]); use microcanonical dynamics or weak global coupling for transport.

## Finite-size correction

A diffusing atom drags fluid with it, and in a periodic system it also drags its own images. Treating the images as a periodic array of point forces in a viscous fluid gives the correction

$$
D_\infty=D_L+\frac{\xi\,k_BT}{6\pi\eta L},\qquad\xi=2.837297 \ \ (\text{cubic box}),
\label{yh}
$$

where $\xi$ is a lattice sum: $-\xi/L$ is the Ewald potential at a site of a simple cubic lattice of unit charges in a neutralizing background, due to all the other sites ([[ewald-summation]]; computed there as twice the energy per ion, it gives $\xi=2.8372975$). The correction is independent of the size of the diffusing particle and decreases only as $1/L$, so it is often 10 % or more for a few hundred atoms. Plotting $D_L$ against $1/L$ gives $D_\infty$ from the intercept and $\eta$ from the slope. The shear viscosity itself shows no such size dependence.

## Worked examples

!!! example "MSD and VACF in the Lennard-Jones liquid"
    $\rho^*=0.8442$, force-shifted Lennard-Jones ($r_c=2.5\sigma$), microcanonical runs of $200\tau$ at total energy $E/N=-3.48$ ($T_{\rm kin}\approx0.72$); positions stored every $0.05\tau$, origins every $0.25\tau$.

    MSD (in $\sigma^2$) for 864 atoms:

    | $t/\tau$ | 0.05 | 0.5 | 1 | 2 | 5 | 10 |
    |---|---|---|---|---|---|---|
    | MSD | 0.0051 | 0.118 | 0.218 | 0.412 | 0.989 | 1.950 |

    At $0.05\tau$ the free-flight value $3T t^2=0.0054$ is almost reached. From $2\tau$ on the MSD grows linearly; the slope between 2 and $8\tau$ gives $D=0.0320$.

    VACF for 500 atoms (velocities every $0.01\tau$, origins every $0.1\tau$): $C(0)=2.154$ against $3T_{\rm kin}=2.158$. $C$ crosses zero at $0.14\tau$ and has a minimum of $-0.271$ (−13 % of $C(0)$) at $0.19\tau$: the atom has hit its cage of neighbours and is moving back. The running integral $\tfrac13\int_0^tC\,dt'$ is 0.0425, 0.0348, 0.0319, 0.0313, 0.0317, 0.0313 at $t=0.25$, 0.5, 1, 2, 3, $4\tau$: it overshoots, then settles at 0.031–0.032, in agreement with the MSD slope for the same size, $D=0.0314(4)$. The curvature of $C$ at $t=0$ gives $\omega_E\approx15.3$, close to the 16.4 obtained from the mean-square force in [[molecular-dynamics-integrators]] (for 256 atoms at a slightly higher temperature).

!!! example "System-size dependence"
    $D_L$ from the MSD slope (2–$8\tau$), errors from the scatter of $50\tau$ quarter-runs (8, 4, 2 and 1 independent runs of $200\tau$):

    | $N$ | $L/\sigma$ | $T_{\rm kin}$ | $D_L$ | $D_\infty-D_L$ |
    |---|---|---|---|---|
    | 108 | 5.039 | 0.726 | 0.0287(3) | 0.0067 (19 %) |
    | 256 | 6.718 | 0.721 | 0.0304(3) | 0.0049 (14 %) |
    | 500 | 8.398 | 0.719 | 0.0314(4) | 0.0040 (11 %) |
    | 864 | 10.078 | 0.719 | 0.0320(3) | 0.0034 (9.5 %) |

    A weighted fit of $D_L=D_\infty+b/L$ gives $D_\infty=0.0354(6)$ and $b=-0.033(4)$. With Eq. [[#yh]] the slope implies $\eta^*=-\xi T/(6\pi b)=3.2$ (2.9–3.7 within one standard error of $b$). Even 864 atoms underestimate $D_\infty$ by about 10 %. The smallest system is also 1 % hotter at the same energy per atom, which raises its $D_L$ slightly and makes the fitted slope, if anything, an underestimate.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 2.7 (time correlation functions and transport coefficients; Einstein and Green–Kubo forms), Sec. 8.3 (computing correlation functions: time origins, Eq. (8.5); storage of origins; the FFT method with zero padding, Eq. (8.6)), Sec. 8.5.4 (long-time tails; slope of the MSD rather than division by time, Eq. (8.45); routes (a)–(d) to $D$). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 10.7 (diffusion: Fick's law, the Einstein relation, Eqs. (10.21)–(10.32), the VACF, Eqs. (10.33)–(10.36), Fig. 10.1). The finite-size correction Eq. [[#yh]] is I.-C. Yeh and G. Hummer, "System-size dependence of diffusion coefficients and viscosities from molecular dynamics simulations with periodic boundary conditions", *J. Phys. Chem. B* **108**, 15873–15879 (2004) (DOI to verify), not in the library; the formula, the constant and the size independence of the viscosity are as stated in its abstract. The value of $\xi$ as a simple-cubic Ewald lattice sum is checked numerically here (section M of the script). Calculations in `Claude outputs/part7_molecular_simulation_batch4c.py`, sections P and M.
