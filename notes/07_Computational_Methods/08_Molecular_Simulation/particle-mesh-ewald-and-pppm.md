---
id: particle-mesh-ewald-and-pppm
title: Particle-mesh Ewald and PPPM - charge assignment to a mesh, the fast Fourier transform, influence functions, smooth PME with cardinal B-splines, accuracy versus mesh and order, and O(N log N) cost
summary: The reciprocal-space part of the Ewald sum needs the charge structure factor at thousands of wavevectors, N operations each. Mesh methods instead spread the charges onto a regular grid with a smooth assignment function, Fourier transform the grid with the FFT, multiply by an influence function, and interpolate the resulting potential or field back to the charges. The particle–particle particle–mesh (PPPM) method optimizes the influence function for its assignment function; smooth particle-mesh Ewald (SPME) uses cardinal B-splines of order p, which interpolate the complex exponentials of the structure factor and are differentiated analytically for the forces. The cost becomes O(N p³ + K³ log K), that is O(N log N). For 500 random charges the SPME energy error falls from 5×10⁻³ to 4×10⁻¹⁰ as the mesh is refined and the order raised; at the usual p = 6 and a spacing of about 0.3/κ the relative force error is 10⁻⁵.
status: in-progress
kind: algorithm
level: advanced
tags: [particle-mesh-ewald, smooth-pme, pppm, fast-fourier-transform, b-splines, charge-assignment, influence-function, long-range-interactions, ewald-summation, computational-cost, molecular-simulation]
prerequisites: [ewald-summation, fourier-transforms-and-the-dirac-delta]
related: [multiple-time-step-integration, neighbour-lists-and-cell-lists, reaction-field-and-spherical-truncation, polynomial-interpolation]
key: spme
order: 60
date: 2026-12-03
---

## Introduction

In the Ewald sum the reciprocal-space term costs one structure factor $S(\mathbf k)=\sum_iq_ie^{i\mathbf k\cdot\mathbf r_i}$ per wavevector, $N$ operations each, and at fixed accuracy the number of wavevectors grows with the volume. For $10^4$–$10^6$ charges, as in a solvated protein, this dominates the run.

**The familiar picture.** The fast Fourier transform (FFT) evaluates all $K^3$ Fourier coefficients of a function sampled on a $K\times K\times K$ grid in $O(K^3\log K)$ operations. Point charges are not on a grid, but the smooth Gaussian charges of [[ewald-summation]] can be represented on one.

**The result.** **Mesh Ewald** methods assign each charge to nearby grid points with a smooth weight function, transform the grid charge density by FFT, multiply by an **influence function** (the Coulomb Green's function times the Gaussian, corrected for the assignment), and transform back to get the potential on the grid, from which energies and forces follow by interpolation. **PPPM** optimizes the influence function; **smooth PME** uses **cardinal B-splines**, which interpolate $e^{i\mathbf k\cdot\mathbf r}$ accurately and are easy to differentiate. Real space is unchanged, and the cost becomes $O(N\log N)$.

**How this note gets there.** It describes the four steps of PPPM, derives the B-spline approximation behind SPME and its energy and force formulas, discusses accuracy and cost, and measures the errors against the exact reciprocal sum.

## Notation

- Cubic box of side $L$, mesh of $K$ points per side, spacing $h=L/K$, mesh points $\mathbf s=(s_x,s_y,s_z)$, $0\le s_\alpha<K$.
- $u_{i\alpha}=K\,r_{i\alpha}/L$: scaled fractional coordinates of charge $i$; $p$: order of the assignment (number of mesh points per direction that a charge touches).
- $\hat G(k)=\dfrac{4\pi}{k^2}e^{-k^2/4\kappa^2}$: the Ewald influence function, so that $V_{\rm recip}=\dfrac1{2V}\sum_{\mathbf k\ne0}\hat G(k)|S(\mathbf k)|^2$.
- $\mathcal F$: discrete Fourier transform on the mesh.

## The particle–mesh steps

1. **Assign** charges to the mesh: $\rho_s(\mathbf s)=h^{-3}\sum_iq_i\,W(\mathbf r_i-\mathbf sh)$, with $W$ a product of one-dimensional weights that sum to one, so charge is conserved. Order $p=1,2,3$ ("nearest grid point", "cloud in cell", "triangular-shaped cloud") puts each charge on 1, 2 or 3 points per direction. The weights are convolutions of box functions, with Fourier transform $\left[\sin(kh/2)/(kh/2)\right]^p$ per direction.
2. **Transform** the mesh density by FFT, giving $\hat\rho_s(\mathbf k)$ for the $K^3$ wavevectors of the mesh.
3. **Solve Poisson's equation** in reciprocal space by multiplying with an influence function, $\hat\phi(\mathbf k)=\hat G_{\rm opt}(\mathbf k)\hat\rho_s(\mathbf k)$, and transform back.
4. **Interpolate** the potential or field back to the charges with the same $W$. Using the same function for assignment and interpolation is what makes the pair forces equal and opposite on average.

The energy is $V_{\rm recip}\approx\frac1{2V}\sum_{\mathbf k\ne0}\hat G_{\rm opt}(\mathbf k)|\hat\rho_s(\mathbf k)|^2$. With the plain $\hat G$ the mesh result is distorted, because assignment smears each charge anisotropically and the finite mesh folds high wavevectors back into low ones (**aliasing**). The **optimal influence function** of PPPM minimizes the mean-square error for random charges; it divides $\hat G$ by the squared sum of the assignment function's transforms over all aliases $\mathbf k+2\pi\mathbf n'/h$. Forces can be obtained by finite differences on the mesh, by analytic differentiation of $W$, or by multiplying $\hat\phi$ by $i\mathbf k$ before transforming back ("ik-differentiation", three inverse transforms, the most accurate).

## Smooth PME: interpolating the exponentials

SPME starts from the structure factor itself. In one dimension, with $k=2\pi m/L$ and scaled coordinate $u=Kx/L$, the exponential $e^{2\pi imu/K}$ is approximated by a weighted sum of its values at mesh points:

$$
e^{2\pi imu/K}\approx b(m)\sum_{s=0}^{K-1}\sum_{n}M_p(u-s-nK)\,e^{2\pi ims/K},
\qquad
b(m)=\frac{e^{2\pi i(p-1)m/K}}{\sum_{s=0}^{p-2}M_p(s+1)\,e^{2\pi ims/K}} ,
\label{euler}
$$

where $M_p$ is the **cardinal B-spline** of order $p$ (Euler exponential splines). It is defined by $M_1(u)=1$ for $0\le u<1$ and zero otherwise, and

$$
M_p(u)=\frac{u}{p-1}M_{p-1}(u)+\frac{p-u}{p-1}M_{p-1}(u-1),\qquad
\frac{dM_p}{du}=M_{p-1}(u)-M_{p-1}(u-1).
\label{bspline}
$$

$M_p$ is $p-2$ times continuously differentiable, is non-zero on $(0,p)$, and $\sum_sM_p(u-s)=1$. Each charge therefore touches $p$ mesh points per direction, $p^3$ in all. The sum over $n$ handles periodicity. The factor $b(m)$ makes the interpolation exact at mesh points.

Multiplying the three directions and summing over charges,

$$
S(\mathbf m)\approx b_1(m_1)b_2(m_2)b_3(m_3)\,\mathcal F[Q](\mathbf m),\qquad
Q(\mathbf s)=\sum_iq_i\prod_{\alpha=1}^3\sum_nM_p(u_{i\alpha}-s_\alpha-nK),
\label{qmesh}
$$

so the structure factor at every mesh wavevector comes from one FFT of the spread charges $Q$. Inserting into the Ewald reciprocal energy,

$$
V_{\rm recip}\approx\frac1{2V}\sum_{\mathbf m\ne0}\hat G(k_{\mathbf m})\,B(\mathbf m)\,\left|\mathcal F[Q](\mathbf m)\right|^2,\qquad
B(\mathbf m)=\prod_\alpha|b_\alpha(m_\alpha)|^2 .
\label{spme}
$$

**Forces.** $V_{\rm recip}$ depends on the positions only through $Q$. With $\Theta=\mathcal F^{-1}[\hat GB\,\mathcal F[Q]]$, the convolution of the influence function with the mesh charges, $\partial V/\partial Q(\mathbf s)=\Theta(\mathbf s)$ (up to the FFT normalization), and

$$
\mathbf f_i=-\sum_{\mathbf s}\frac{\partial Q(\mathbf s)}{\partial\mathbf r_i}\,\Theta(\mathbf s),
\qquad
\frac{\partial Q}{\partial r_{i\alpha}}=q_i\frac{K}{L}M'_p(u_{i\alpha}-s_\alpha)\prod_{\beta\ne\alpha}M_p(u_{i\beta}-s_\beta).
\label{spmeforce}
$$

These are exact derivatives of the approximate energy, so dynamics conserves energy. The sum of forces is not exactly zero, because the interpolation is not translation invariant at the mesh scale; the residual is of the order of the interpolation error.

## Accuracy and cost

- **Accuracy.** The interpolation error falls roughly as $(h\kappa)^p$: halving the mesh spacing gains about $2^p$, and raising $p$ gains more at fine meshes. Typical choices are $p=3$ or 5 for PPPM with ik-differentiation and $p=6$ for SPME with analytic differentiation, with the mesh refined until the force error is below the real-space error.
- **Cost.** Spreading and interpolation: $O(Np^3)$. Three or four FFTs: $O(K^3\log K)$, with $K^3\propto V\propto N$ at fixed density and spacing. Total $O(N\log N)$; the real space remains $O(N)$ with cell lists. With $\kappa$ fixed by the real-space cutoff, the exact reciprocal sum is $O(N^2)$.
- **Crossover.** Published comparisons place the point where mesh methods become cheaper than optimized Ewald sums between a few hundred and about $10^4$ charges, depending on implementation; for more than about 500 charges a timing comparison is worthwhile.
- **Parallel and multiple time step.** The reciprocal part is smooth and expensive, a natural slow force in [[multiple-time-step-integration]]; on parallel machines the FFT's global communication is the bottleneck.

## Worked examples

!!! example "SPME against the exact reciprocal sum"
    500 random charges ±1 in a box of $L=16$, $\kappa=0.6$ (so $\kappa r_c=4.5$ for $r_c=7.5$). Exact reciprocal sum with $k_{\max}=7.2$ (12 862 half-space vectors): $V_{\rm recip}=149.1378278573$, rms force component 0.4355. SPME with Eqs. [[#spme]] and [[#spmeforce]]:

    | $K$ | $h\kappa$ | $p=4$ energy | $p=4$ force | $p=6$ energy | $p=6$ force | $p=8$ energy | $p=8$ force |
    |---|---|---|---|---|---|---|---|
    | 16 | 0.60 | 5.1e-3 | 8.7e-3 | 9.6e-4 | 1.7e-3 | 3.7e-4 | 6.8e-4 |
    | 24 | 0.40 | 7.9e-4 | 1.8e-3 | 3.9e-5 | 8.9e-5 | 4.1e-6 | 9.5e-6 |
    | 32 | 0.30 | 2.3e-4 | 6.7e-4 | 5.1e-6 | 1.5e-5 | 2.1e-7 | 6.4e-7 |
    | 48 | 0.20 | 3.9e-5 | 1.7e-4 | 3.1e-7 | 1.4e-6 | 4.4e-9 | 2.1e-8 |
    | 64 | 0.15 | 1.3e-5 | 6.8e-5 | 5.6e-8 | 2.9e-7 | 4.0e-10 | 2.2e-9 |

    (relative energy error and rms force error relative to the rms force). Halving $h$ from 0.6/κ to 0.3/κ reduces the energy error by factors of 22, 190 and 1800 for $p=4$, 6 and 8, roughly $2^{p}$ or better. At $K=32$, $p=6$ the sum of all SPME forces is $1.3\times10^{-4}$ per component, of the order of the force error, not zero.

!!! example "Operation counts"
    At fixed density ($500/16^3$), fixed $\kappa$ and $k_{\max}$, and fixed mesh spacing $h=0.5$ with $p=6$:

    | $N$ | $L$ | half-space $\mathbf k$ | Ewald $N\cdot N_k$ | SPME $Np^3+K^3\log_2K^3$ |
    |---|---|---|---|---|
    | 500 | 16.0 | 12 908 | 6.5e6 | 6.0e5 |
    | 2000 | 25.4 | 51 634 | 1.0e8 | 2.7e6 |
    | 8000 | 40.3 | 206 536 | 1.7e9 | 1.2e7 |
    | 32 000 | 64.0 | 826 145 | 2.6e10 | 5.1e7 |

    The Ewald count grows by 16 for every factor 4 in $N$ ($N^2$), the SPME count by 4.3–4.5 ($N\log N$). These are operation counts, not timings; constant factors differ between the two methods.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 6.3 (PPPM: mesh charge density, Eq. (6.27); assignment functions and their transform, Eq. (6.28); triangular-shaped cloud, Eqs. (6.29)–(6.30), Fig. 6.3; mesh transform, Eq. (6.31); energy with an influence function, Eqs. (6.32)–(6.33); the three ways to get forces, Eqs. (6.35)–(6.37); optimal influence functions, Eqs. (6.38)–(6.41); PME with Lagrange interpolation; SPME with cardinal B-splines, Eqs. (6.42)–(6.49)), Sec. 6.10 (crossover estimates between Ewald and mesh methods; recommended orders). Essmann et al. (1995), the original SPME paper, is cited by A&T but not in the library: the force formula Eq. [[#spmeforce]] and the remark on momentum conservation are written here from the energy expression and checked numerically. Calculations in `Claude outputs/part7_molecular_simulation_batch4b.py`, section H, with `spme_recip` and `bspline_M` in `Claude outputs/md_lib.py`.
