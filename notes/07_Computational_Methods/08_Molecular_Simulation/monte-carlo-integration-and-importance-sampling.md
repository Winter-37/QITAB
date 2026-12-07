---
id: monte-carlo-integration-and-importance-sampling
title: Monte Carlo integration and importance sampling - hit-and-miss and sample-mean estimates, their variances, sampling from a non-uniform density, and why uniform sampling of a liquid's configuration space fails
summary: Monte Carlo integration estimates an integral as the average of the integrand at random points, with a statistical error that falls as n^(-1/2) whatever the dimension. Hit-and-miss counting is the simplest estimator and the noisiest; the sample-mean estimator has lower variance. Drawing the points from a density ρ(x) and averaging f/ρ is unbiased for any ρ that covers the integrand, and its variance vanishes when ρ is proportional to |f|: this is importance sampling. Too narrow a density makes the variance worse, even infinite. For a dense liquid the Boltzmann factor is negligible almost everywhere in configuration space, so uniform sampling of the configuration integral fails beyond a handful of atoms; sampling from the Boltzmann distribution itself, which requires a Markov chain, is the way out. Worked examples: the volume example of Allen and Tildesley, a Gaussian tail probability with three sampling densities, and the effective sample size of uniformly sampled Lennard-Jones configurations.
status: in-progress
kind: theory
level: introductory
tags: [monte-carlo-integration, importance-sampling, hit-and-miss, sample-mean, variance-reduction, effective-sample-size, configuration-integral, curse-of-dimensionality, statistical-error, monte-carlo]
prerequisites: [probability-and-random-variables, statistical-ensembles-and-partition-functions, block-averaging-and-statistical-errors]
related: [metropolis-algorithm-and-detailed-balance, gaussian-quadrature, error-analysis-and-propagation-of-uncertainty]
key: isamp
order: 110
date: 2026-12-03
---

## Introduction

Ensemble averages in statistical mechanics are integrals over $3N$ coordinates. A quadrature grid with only 10 points per coordinate needs $10^{3N}$ evaluations, which for 100 atoms is $10^{300}$. **Monte Carlo** methods replace the grid by random points. Their error decreases as $n^{-1/2}$ with the number of points, independently of the dimension, which is slow in one dimension and unbeatable in three hundred.

**The familiar picture.** Estimating the area of a pond by throwing stones at random into a field of known area and counting the splashes; or estimating an average height by measuring a random sample of people instead of everyone.

**The result.** An integral $\int f\,dx$ is the mean of $f(x)/\rho(x)$ over points drawn from a density $\rho$. The **sample-mean** estimator with uniform $\rho$ is better than counting hits. The error depends on the variance of $f/\rho$, which is small when $\rho$ follows $|f|$: **importance sampling**. For the configuration integral of a liquid the integrand is concentrated in an exponentially small part of configuration space, so the only workable choice is $\rho\propto e^{-\beta U}$, which leads to the Metropolis algorithm.

**How this note gets there.** It defines the two basic estimators and their variances, derives the importance-sampling estimator and its optimal density, shows why uniform sampling of a liquid fails, and checks each statement numerically.

## Notation

- $F=\int_\Omega f(\mathbf x)\,d\mathbf x$: the integral; $|\Omega|$: volume of the sampling region.
- $\rho(\mathbf x)$: sampling density, $\int\rho=1$; $\mathbf x_1,\dots,\mathbf x_n$: independent samples.
- $\langle\cdot\rangle_\rho$: expectation over $\rho$; $\sigma^2$: variance of a single sample.

## Hit and miss, and sample mean

**Hit and miss.** To find the volume $F$ of a region enclosed in a box of volume $V_0$, draw $n$ uniform points in the box and count the $n_{\rm hit}$ inside: $F\approx V_0n_{\rm hit}/n$. Each point is a Bernoulli trial with probability $p=F/V_0$, so

$$
\sigma_{\rm hit}=V_0\sqrt{p(1-p)},\qquad \text{error}=\sigma_{\rm hit}/\sqrt n .
\label{hit}
$$

**Sample mean.** Write the volume as the integral of a height function $f$ over a base region $A_0$ and average $f$ at uniform points: $F\approx A_0\,\overline{f}$, with single-sample standard deviation

$$
\sigma_{\rm sm}=A_0\sqrt{\langle f^2\rangle-\langle f\rangle^2}.
\label{sm}
$$

It is always at least as good as hit and miss for the same problem, because it integrates one direction exactly instead of sampling it.

## Importance sampling

For any density $\rho$ that is positive wherever $f\ne0$,

$$
F=\int\frac{f(\mathbf x)}{\rho(\mathbf x)}\rho(\mathbf x)\,d\mathbf x=\left\langle\frac f\rho\right\rangle_\rho\approx\frac1n\sum_{k=1}^n\frac{f(\mathbf x_k)}{\rho(\mathbf x_k)},\qquad \mathbf x_k\sim\rho ,
\label{isamp}
$$

an unbiased estimator with variance $\sigma^2_\rho=\int f^2/\rho\,d\mathbf x-F^2$. Minimizing over normalized $\rho$ with a Lagrange multiplier gives $\rho^*=|f|/\int|f|$. For positive $f$ the variance is then zero: every sample gives exactly $F$. The optimal density needs $F$ itself, so it is never available, but any $\rho$ that roughly follows $f$ reduces the variance. The danger is a density that falls off faster than $f$: where $\rho\ll f$ the weights $f/\rho$ are huge but rarely sampled, the variance can be infinite, and the sample estimate of the error is then meaningless.

## Ensemble averages and the configuration integral

A canonical average is a ratio of two integrals over configuration space,

$$
\langle A\rangle=\frac{\int A(\mathbf r^N)e^{-\beta U(\mathbf r^N)}d\mathbf r^N}{\int e^{-\beta U(\mathbf r^N)}d\mathbf r^N}.
\label{ratio}
$$

Sampling configurations uniformly, both integrals are averages of Boltzmann weights $w_k=e^{-\beta U_k}$. The **effective sample size** $n_{\rm eff}=(\sum_kw_k)^2/\sum_kw_k^2$ counts how many samples effectively contribute; it equals $n$ for equal weights and 1 when a single sample dominates. In a dense liquid a random configuration almost always contains overlapping atoms, $\beta U$ is enormous, and $n_{\rm eff}$ collapses to 1 already for a few atoms. Choosing $\rho\propto e^{-\beta U}$ instead turns Eq. [[#ratio]] into a plain average, $\langle A\rangle\approx\frac1n\sum_kA(\mathbf r_k)$, with the normalization (the partition function) never needed. Generating configurations with that density is the problem solved by Markov chains ([[metropolis-algorithm-and-detailed-balance]]). The price is that the partition function, and hence free energies, are not obtained directly.

## Worked examples

!!! example "A volume by hit and miss and by sample mean"
    The solid bounded by the coordinate planes, $z=1+y$ and $2x+y=2$ has volume $5/3$. With $n=10^6$ points:

    - **Hit and miss** in the box $1\times2\times3$ ($V_0=6$, $p=5/18$): $1.66705\pm0.00269$; Eq. [[#hit]] gives $\sigma_{\rm hit}=2.687$.
    - **Sample mean** over the rectangle $1\times2$ ($A_0=2$, $f=1+y$ inside the triangle and 0 outside, $\langle f\rangle=5/6$, $\langle f^2\rangle=3/2$): $1.66493\pm0.00179$; Eq. [[#sm]] gives $\sigma_{\rm sm}=1.795$.

    The variance ratio is 2.24: the sample-mean estimate needs 2.2 times fewer points for the same error. Both errors scale as $n^{-1/2}$.

!!! example "A rare event: P(X > 4) for a standard normal variable"
    Exact value $3.167124\times10^{-5}$; $n=10^5$ samples per method. Importance densities are shifted exponentials $\rho(y)=\lambda e^{-\lambda(y-4)}$ on $y>4$, weights $\phi(y)/\rho(y)$:

    | method | estimate | standard error | single-sample sd / exact value | variance reduction |
    |---|---|---|---|---|
    | direct sampling (count $X>4$) | $4.0\times10^{-5}$ (4 hits) | $1.8\times10^{-5}$ | 178 | 1 |
    | $\lambda=4$ (matched to the tail slope) | $3.16715\times10^{-5}$ | $1.0\times10^{-8}$ | 0.10 | $3.1\times10^6$ |
    | $\lambda=1$ (too wide) | $3.1577\times10^{-5}$ | $1.2\times10^{-7}$ | 1.2 | $2.2\times10^4$ |
    | $\lambda=20$ (too narrow) | $3.14\times10^{-5}$ | $2.4\times10^{-6}$ | 24 | 57 |

    With $\lambda=4$ the density follows $\phi(y)\approx\phi(4)e^{-4(y-4)}$ near the threshold, and three million times fewer samples are needed. With $\lambda=20$ the weights grow like $e^{(\lambda-4)(y-4)-(y-4)^2/2}$ in the rarely sampled far tail; the estimator is barely better than counting, and its quoted error cannot be trusted.

!!! example "Uniform sampling of a dense liquid"
    $N$ Lennard-Jones atoms placed uniformly at random in a periodic box at $\rho^*=0.8442$, $\beta=1/0.722$, force-shifted potential ($r_c=2.5\sigma$):

    | $N$ | samples | min $\beta U$ | median $\beta U$ | fraction with no pair closer than $0.8\sigma$ | $n_{\rm eff}$ |
    |---|---|---|---|---|---|
    | 2 | 200 000 | −1.3 | 8.0e2 | 0.20 | 3205 |
    | 4 | 200 000 | −4.5 | 3.1e4 | 0.015 | 1.5 |
    | 8 | 200 000 | 39 | 7.6e5 | 1.1e-4 | 1.0 |
    | 16 | 200 000 | 1344 | 1.5e7 | 0 | 1.0 |
    | 32 | 50 000 | 18 008 | 2.7e8 | 0 | 1.0 |
    | 64 | 50 000 | 341 154 | 4.6e9 | 0 | 1.0 |

    Already for 4 atoms a single configuration carries almost all the weight; from 8 atoms on, none of $2\times10^5$ random configurations is free of severe overlaps, while an equilibrium liquid has $\beta U/N\approx-6$. The fraction of overlap-free configurations falls roughly geometrically with $N$, so the number of samples needed grows exponentially.

## Source

Allen and Tildesley, *Computer Simulation of Liquids* (2nd ed., Oxford University Press, 2017), Sec. 4.1 (origins of the method), Sec. 4.2.1 (hit and miss, Eq. (4.2), with the volume of Fig. 4.1, Eq. (4.1), and Code 4.1), Sec. 4.2.2 (sample mean, Eqs. (4.3)–(4.7), Code 4.2), Sec. 4.2.3 (why the configuration integral cannot be evaluated by uniform sampling, Eqs. (4.8)–(4.9)), Sec. 4.3 (importance sampling, Eqs. (4.10)–(4.11)). Vlugt, van der Eerden, Dijkstra, Smit and Frenkel, *Introduction to Molecular Simulation and Statistical Thermodynamics* (Delft, 2008), Sec. 5.5.1 (random sampling), Sec. 5.5.2 (importance sampling). The variance formulas Eqs. [[#hit]] and [[#sm]], the optimal density and the effective sample size are written here. Calculations in `Claude outputs/part7_molecular_simulation_batch5a.py`, section Q.
