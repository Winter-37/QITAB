---
id: block-averaging-and-statistical-errors
title: Block averaging and statistical errors - correlated samples and the statistical inefficiency, block averages, the Flyvbjerg–Petersen blocking transformation, integrated autocorrelation times, equilibration and independent runs
summary: Successive samples of a simulation are correlated, so the naive error of a mean, σ/√n, is too small by the square root of the statistical inefficiency s = 1 + 2Σρ_k. Block averaging estimates s without computing the correlation function: the variance of the means of blocks of length m, times m, rises with m and levels off at sσ² once blocks are longer than the correlation time. The Flyvbjerg–Petersen transformation doubles the block length repeatedly and gives each estimate with its own error, ±√(2/(n_blk − 1)). For a first-order autoregressive series with known s = 39 the plateau reproduces it, and over 200 replicas the blocking error matches the true spread of the means; integrating the autocorrelation function needs a window, because its tail is noise. For the Lennard-Jones liquid the kinetic temperature and potential energy have s ≈ 21 at a 0.005τ sampling interval.
status: in-progress
kind: algorithm
level: introductory
tags: [statistical-error, block-averaging, statistical-inefficiency, flyvbjerg-petersen, autocorrelation-time, correlated-data, autoregressive-process, equilibration, error-bars, molecular-dynamics, monte-carlo]
prerequisites: [diffusion-msd-and-velocity-autocorrelation, error-analysis-and-propagation-of-uncertainty, ergodicity-and-time-correlation-functions]
related: [probability-and-random-variables, thermostats, radial-distribution-function-and-structure, metropolis-algorithm-and-detailed-balance]
key: sblock
order: 100
date: 2026-12-03
---

## Introduction

Every number from a simulation is an average over a finite run and needs an error bar. Molecular dynamics stores configurations a few steps apart and Monte Carlo moves one particle at a time, so consecutive samples are nearly identical. A run of $10^5$ samples may contain only a few thousand independent ones.

**The familiar picture.** For $n$ independent measurements with standard deviation $\sigma$, the standard error of the mean is $\sigma/\sqrt n$ ([[error-analysis-and-propagation-of-uncertainty]]). [[ergodicity-and-time-correlation-functions#statineff]] showed that correlations multiply the variance of the mean by $2\tau_{\rm int}$, a sum over the autocorrelation function.

**The result.** The factor is the **statistical inefficiency** $s$: the number of samples per independent sample. **Block averaging** finds it without the correlation function: average the data in blocks of increasing length, and once blocks are longer than the correlation time their means are independent, so the variance of block means falls as $1/(\text{block length})$ with the right prefactor. The **Flyvbjerg–Petersen blocking transformation** organizes this into repeated pairing of neighbouring values and gives an error for every estimate. Discarding the **equilibration** period and comparing **independent runs** complete the analysis.

**How this note gets there.** It derives the variance of a correlated mean and $s$ for a model process, defines block averages and the blocking transformation, discusses the alternative through the autocorrelation function, and tests everything on a series of known $s$ and on molecular-dynamics data.

## Notation

- $A_1,\dots,A_n$: stored samples, $\bar A=\frac1n\sum_tA_t$; $\sigma^2(A)$: variance of a single sample.
- $\rho_k=\langle\delta A_t\,\delta A_{t+k}\rangle/\sigma^2(A)$: normalized autocorrelation at lag $k$.
- $s$: statistical inefficiency; $m$: block length; $n_{\rm blk}=n/m$: number of blocks; $\bar A_b$: mean of block $b$.

## The variance of a correlated mean

Expanding the square,

$$
\mathrm{Var}(\bar A)=\frac1{n^2}\sum_{t,t'}\langle\delta A_t\,\delta A_{t'}\rangle=\frac{\sigma^2(A)}n\left[1+2\sum_{k=1}^{n-1}\left(1-\frac kn\right)\rho_k\right]
\;\xrightarrow{\,n\gg k_{\rm corr}\,}\;\frac{\sigma^2(A)}{n}\,s,\qquad s=1+2\sum_{k\ge1}\rho_k .
\label{sdef}
$$

$s=2\tau_{\rm int}$ in units of the sampling interval. The run contains about $n/s$ independent samples; sampling more often than every $s$ steps adds storage, not information.

**A model with known $s$.** The first-order autoregressive process $A_t=\phi A_{t-1}+\sqrt{1-\phi^2}\,\zeta_t$, with independent standard normal $\zeta_t$, has unit variance and $\rho_k=\phi^{|k|}$. Then

$$
s=1+2\sum_{k\ge1}\phi^k=\frac{1+\phi}{1-\phi}.
\label{ar1}
$$

For $\phi=0.95$, $s=39$. Many simulation observables decay roughly like this, with $\phi=e^{-\Delta t/\tau}$.

## Block averages

Divide the run into $n_{\rm blk}$ blocks of length $m$ and compute the block means $\bar A_b$. Their sample variance $\sigma^2(\bar A_{\rm blk})$ estimates $\mathrm{Var}$ of a mean over $m$ samples, so by Eq. [[#sdef]]

$$
s(m)=\frac{m\,\sigma^2(\bar A_{\rm blk})}{\sigma^2(A)}\;\xrightarrow{\,m\to\infty\,}\;s .
\label{sblock}
$$

For $m$ much shorter than the correlation time, $s(m)\approx m$ (block means are as noisy as single samples); for long blocks it reaches the plateau. From the finite-$n$ form of Eq. [[#sdef]], the approach is $s(m)\approx s-c/m$, so a plot against $1/m$ is linear near the intercept. The plateau is visible only if there are still many blocks when $m$ exceeds the correlation time: a run must be many correlation times long to give a reliable error at all.

## The blocking transformation

Flyvbjerg and Petersen replace the data by the means of neighbouring pairs, $A'_t=\tfrac12(A_{2t-1}+A_{2t})$, which halves the number of values and leaves the mean and $\mathrm{Var}(\bar A)$ unchanged. At each level the naive estimate

$$
\sigma^2(\bar A)\gtrsim\frac{1}{n'(n'-1)}\sum_{t=1}^{n'}\left(A'_t-\bar A\right)^2
\label{fp}
$$

is a lower bound that rises with the level and reaches a plateau, the error of the mean. Each estimate carries its own relative error $\pm\sqrt{2/(n'-1)}$ (the error of a variance estimated from $n'$ Gaussian values), so the plateau must be judged before the last few levels, where few blocks remain and the estimates become noisy. The procedure is automatic: repeat until two values are left and read the plateau.

## Other routes and practical points

- **Integrated autocorrelation.** Eq. [[#sdef]] can be evaluated directly from an estimated $\rho_k$. The sum must be cut off at a window $W$: too short misses part of the correlation, too long adds the noise of the tail, whose terms are each $O(n^{-1/2})$ and do not decrease with $k$. A common rule is to stop where the running sum stops increasing or after a few times the estimated correlation time.
- **Equilibration.** The initial transient is not part of the equilibrium average. Discard it; block averages plotted against time show whether early blocks deviate systematically.
- **Independent runs.** Several runs from independent starting states give an error estimate without any assumption on correlations, and they reveal slow processes that a single run would hide.
- **Derived quantities.** Fluctuation formulas (heat capacity, compressibility) and ratios need error propagation or blocking of the derived quantity itself; jackknife resampling over blocks handles nonlinear functions.
- **Comparing algorithms.** The cost of a result is (cost per step) × $s$: a cheaper algorithm with larger $s$ may be worse.

## Worked examples

!!! example "A series with known statistical inefficiency"
    AR(1) with $\phi=0.95$, $n=2^{18}$ values, $s=39$ exactly. Sample mean $-0.0020$, variance 0.996; naive error $\sigma/\sqrt n=0.00195$; true error $\sqrt{s/n}=0.0122$. Flyvbjerg–Petersen levels:

    | block length $m$ | 1 | 4 | 16 | 64 | 256 | 512 | 1024 | 2048 | 4096 | 8192 | 16384 |
    |---|---|---|---|---|---|---|---|---|---|---|---|
    | blocks | 262144 | 65536 | 16384 | 4096 | 1024 | 512 | 256 | 128 | 64 | 32 | 16 |
    | $\sigma(\bar A)$ | 0.00195 | 0.00378 | 0.00686 | 0.0103 | 0.0117 | 0.0119 | 0.0121(5) | 0.0131(8) | 0.0130(12) | 0.0147(19) | 0.0171(31) |
    | implied $s$ | 1.0 | 3.8 | 12.4 | 27.7 | 35.8 | 37.4 | 38.2 | 45 | 44 | 57 | 77 |

    The estimates rise and level off at 0.012 for $m\approx500$–$1000$, $s\approx38$. Beyond that the values scatter within their growing error bars. The integrated autocorrelation gives $1+2\sum_{k\le W}\rho_k=16.2$, 34.4, 39.0, 40.1, 40.3 for $W=10$, 40, 100, 200, 400: correct once $W$ is several correlation times, slowly drifting with noise beyond.

    **Is the error bar right?** For 200 independent series of $2^{14}$ values, the blocking estimate (the largest value among levels with at least 32 blocks) averages 0.0487 (median 0.0485), against the true error $\sqrt{39/2^{14}}=0.0488$ and the actual standard deviation of the 200 means, 0.0468. The naive error would be 0.0078, six times too small. 69 % of the means lie within one estimated standard error of zero, close to the 68 % expected for Gaussian errors.

!!! example "Molecular-dynamics observables"
    256 Lennard-Jones atoms, microcanonical run of $40\,000$ steps ($200\tau$, sampled every $0.005\tau$), $\langle T_{\rm kin}\rangle=0.7208$, $\langle U\rangle/N=-4.5570$:

    | block length (steps) | 1 | 4 | 16 | 64 | 256 | 512 | 1024 | 2048 |
    |---|---|---|---|---|---|---|---|---|
    | $s$ for $T_{\rm kin}$ | 1.0 | 3.8 | 10.2 | 14.4 | 20.9 | 21.7 | 20.4 | 23.4 |

    The error of $\langle T_{\rm kin}\rangle$ is $5.5\times10^{-4}$ ($s\approx21$, plateau from about $1.3\tau$), 4.6 times the naive $1.2\times10^{-4}$. $U/N$ gives the same $s$ at every level, because in the microcanonical ensemble $U=E-K$ is perfectly anticorrelated with $K$. The integrated autocorrelation reaches 20.9 at a window of $0.5\tau$ and then falls to 12.7 at $10\tau$ as noise accumulates, the failure mode described above.

    **Independent runs.** For 256 atoms, 4 independent runs give means of $U/N$ with a standard deviation of 0.00085, matching each run's blocking error, 0.00080–0.00089. For 108 atoms, 8 runs scatter by 0.0025 against blocking errors of 0.0012–0.0015: the single-run blocking error is too small by a factor of about 2 in the smaller system. The cause is not identified, but only the comparison of independent runs reveals it.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 8.4 (sources of error; Gaussian statistics, Eq. (8.10); the variance of a run average, Eqs. (8.11)–(8.13); block averages and the statistical inefficiency, Eqs. (8.14)–(8.17); their example with $s\approx12$ for $T_k$ in an $N=108$ Lennard-Jones liquid at a different state point, Fig. 8.2; the correlation-time form, Eqs. (8.18)–(8.23), and the plot against $1/\tau_{\rm blk}$; the first-order autoregressive model; the Flyvbjerg–Petersen blocking transformation, Eqs. (8.24)–(8.25), with relative error $\sqrt{2/(n_{\rm blk}-1)}$; Code 8.5). The finite-$n$ form of Eq. [[#sdef]] and the AR(1) result Eq. [[#ar1]] are derived here. Calculations in `Claude outputs/part7_molecular_simulation_batch4c.py`, sections P and N.
