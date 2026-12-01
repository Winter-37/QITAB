---
id: amdahls-law-and-parallel-speedup
title: Amdahl's law and the speedup of a partly parallel program
summary: If a fraction p of the run time is accelerated by a factor s, the whole program speeds up by S = 1/((1-p) + p/s), never more than 1/(1-p). With p = 0.30 even an infinite s gives only 1.43; with p = 0.99 and s = 100 the program runs 50 times faster. Half of the ideal speedup s/2 needs p = (s-2)/(s-1), which is 0.9899 for s = 100. The "peach" picture - sequential pit, data-parallel flesh - and the practical rule that a naive GPU port is usually bandwidth-limited to about 10×, while 100× needs more than 99.9 % of the time in well-tuned parallel code.
status: in-progress
kind: derivation
level: introductory
tags: [amdahls-law, speedup, parallel-fraction, strong-scaling, gpu, performance-model]
prerequisites: []
related: [cpu-and-gpu-design-philosophies, parallel-programming-models, cuda-memory-types-and-the-cgma-ratio]
key: amdahl
order: 20
date: 2026-11-27
---

## Introduction

A GPU accelerates only the data-parallel parts of a program; the rest runs as before. How much the whole program gains is then limited by the part that was not accelerated.

**The familiar picture.** Speeding up the slowest step of a calculation helps, but the other steps then take a larger share of the time.

**The result.** If a fraction $p$ of the run time is accelerated by a factor $s$, the program speeds up by $S=1/\big((1-p)+p/s\big)$, never by more than $1/(1-p)$: **Amdahl's law**. With $p=0.30$, even an infinite $s$ gives only 1.43; with $p=0.99$ and $s=100$ the program runs 50 times faster. Reaching half of the ideal speedup needs $p=(s-2)/(s-1)$, which is 0.9899 for $s=100$. In practice a naive GPU port is usually limited by memory bandwidth to about tenfold, and a hundredfold speedup needs more than 99.9% of the run time in well-tuned parallel code.

**How this note gets there.** It derives the formula and its limits, evaluates it for typical values, and discusses the practical rules that follow.

## Derivation

**Assumptions.** The original (sequential) run time is $t_0$. A fraction $p\in[0,1]$ of $t_0$ is spent in code that will be parallelized; the remaining $1-p$ is not changed. The parallel part runs $s$ times faster. Overheads of the parallel version (data transfer, launches, synchronization) are ignored, or counted in $1-p$.

The new run time is

$$
t_1 = (1-p)\,t_0 + \frac{p}{s}\,t_0 ,
$$

and the speedup of the whole program is

$$
S(p,s) = \frac{t_0}{t_1} = \frac{1}{(1-p)+p/s}.
\label{amdahl}
$$

**Limits.**

- $s\to\infty$: $S\to 1/(1-p)$. The sequential fraction alone sets an upper bound, however fast the parallel part becomes.
- $p\to1$: $S\to s$.
- $S$ is increasing in both $p$ and $s$; but for fixed $p$ the gain from raising $s$ saturates once $p/s\ll1-p$, i.e. once $s\gg p/(1-p)$.

**Half the ideal speedup.** Setting $S = s/2$ in Eq. [[#amdahl]]:

$$
(1-p)+\frac ps = \frac2s \quad\Longrightarrow\quad p = \frac{s-2}{s-1}.
\label{half}
$$

To get 50× out of a 100× faster parallel part, 98.99 % of the original time must be in that part.

## Worked example

!!! example "Published numbers, checked"

    | case | $p$ | $s$ | new time $t_1/t_0$ | $S$ |
    |---|---|---|---|---|
    | 30 % parallel | 0.30 | 100 | $0.70+0.003 = 0.703$ (29.7 % saved) | 1.42 |
    | 30 % parallel | 0.30 | $\infty$ | 0.700 | 1.43 |
    | 99 % parallel | 0.99 | 100 | $0.01+0.0099 = 0.0199$ | 50.25 |

    The last is usually rounded to 50×. A wider table from Eq. [[#amdahl]]:

    | $p$ | $s=10$ | $s=100$ | $s=1000$ | limit $1/(1-p)$ |
    |---|---|---|---|---|
    | 0.5 | 1.82 | 1.98 | 2.00 | 2 |
    | 0.9 | 5.26 | 9.17 | 9.91 | 10 |
    | 0.95 | 6.90 | 16.81 | 19.63 | 20 |
    | 0.99 | 9.17 | 50.25 | 90.99 | 100 |
    | 0.999 | 9.91 | 90.99 | 500.25 | 1000 |

    Read along a row: beyond $s\approx 10\,p/(1-p)$ a faster kernel buys almost nothing. Read down a column: at $s = 100$, going from 99 % to 99.9 % parallel nearly doubles the total speedup.

## Interpretation (the "peach")

An application can be pictured as a peach:

- **The pit**: sequential code. Often most of the *lines* of a program, but a small share of the *time* in large scientific applications. Hard to parallelize; CPUs do it well.
- **The flesh**: data-parallel code. Easy to parallelize, and where the time goes. Early GPGPU covered only a small part of it; CUDA is designed to cover much more.

Three practical statements follow from Eq. [[#amdahl]] and from bandwidth limits:

1. A data-parallel section can often be sped up about 10× in a few hours of work.
2. A straightforward port usually saturates DRAM bandwidth and stops near 10×. Going beyond needs transformations that move data traffic into on-chip memories ([[tiled-matrix-multiplication]]) and work around the limited size of those memories ([[resource-limits-and-occupancy]]).
3. Speedups above 100× were reached only after the algorithm was changed so that more than 99.9 % of the run time is parallel, and then tuned. A reported speedup also reflects how well the CPU baseline was written.

## Limitations

- Eq. [[#amdahl]] assumes a fixed problem size (strong scaling). When the problem grows with the machine, the sequential fraction usually shrinks (Gustafson's view).
- It ignores the cost the parallel version adds: host-device copies, kernel launches, synchronization. On a GPU these belong in $1-p$, and the PCIe transfer in particular can dominate small problems ([[cpu-and-gpu-design-philosophies]]).
- $s$ itself is not a free parameter: for a memory-bound kernel it is set by bandwidth, not by core count ([[cuda-memory-types-and-the-cgma-ratio]]).

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section A (the published values, the table, and Eq. [[#half]]).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Sec. 1.3, pp. 10-13, Fig. 1.4. The book states the numbers without the formula; Eqs. [[#amdahl]] and [[#half]] were written for this note.

Book items referred to in the text (Kirk and Hwu): Sec. 1.3.

The peach picture (Fig. 1.4), the speedup values and the three practical statements are from Kirk and Hwu, Sec. 1.3; Gustafson's view is not discussed there.
