---
id: resource-limits-and-occupancy
title: Registers and shared memory as limits on parallelism (occupancy)
summary: The number of blocks resident on an SM is the smallest of four limits - blocks per SM, threads per SM, registers per SM divided by registers per block, and shared memory per SM divided by shared memory per block - so using more fast memory per thread can reduce the threads available to hide latency. Classic G80 examples (10 registers per thread for full occupancy; 11 registers drop 768 resident threads to 512; 5 KB of shared memory per block allows 3 blocks; 16 × 16 tiles are bound by threads, not shared memory) are reproduced, then the same calculation for current GPUs with the compute-capability limits and the register counts reported by ptxas for the tiled kernel, cross-checked against NVIDIA's occupancy calculator.
status: in-progress
kind: theory
level: intermediate
tags: [cuda, occupancy, registers, shared-memory, resource-limits, streaming-multiprocessor, compute-capability, ptxas, launch-bounds]
prerequisites: [warps-and-latency-hiding, cuda-memory-types-and-the-cgma-ratio, tiled-matrix-multiplication]
related: [cuda-thread-hierarchy-and-indexing, cpu-and-gpu-design-philosophies]
key: blocks-per-sm
order: 100
date: 2026-11-27
---

## Introduction

Registers, shared memory and constant memory cut global-memory traffic, but each streaming multiprocessor (SM) has a fixed amount of each, shared among its resident blocks. The more a thread or block uses, the fewer threads fit, and the fewer warps are left to hide latency ([[warps-and-latency-hiding]]).

**The familiar picture.** Memory per job on a shared compute node: the more each job takes, the fewer jobs run at once.

**The result.** The number of blocks resident on an SM is the smallest of four limits: blocks per SM, threads per SM, registers per SM divided by registers per block, and shared memory per SM divided by shared memory per block. The fraction of the maximum number of resident warps that a kernel achieves is its **occupancy**. On the G80, one extra register per thread drops the resident threads from 768 to 512, so more fast memory per thread is not always better.

**How this note gets there.** It states the four limits and works the G80 examples, then repeats the calculation for current GPUs with their compute-capability limits and the register counts reported by the compiler, cross-checked against NVIDIA's occupancy calculator.

## The four limits

For a kernel launched with $T_b$ threads per block, using $r$ registers per thread and $s$ bytes of shared memory per block, on an SM with at most $B_{\max}$ resident blocks, $T_{\max}$ resident threads, $R$ registers and $S$ bytes of shared memory, the number of resident blocks per SM is

$$
n_b = \min\!\left( B_{\max},\; \left\lfloor\frac{T_{\max}}{T_b}\right\rfloor,\; \left\lfloor\frac{R}{r\,T_b}\right\rfloor,\; \left\lfloor\frac{S}{s}\right\rfloor \right),
\qquad \text{occupancy} = \frac{n_b\lceil T_b/32\rceil}{T_{\max}/32}.
\label{blocks-per-sm}
$$

Resources are given out in whole blocks, so exceeding a limit by one register can cost a whole block's worth of threads. (Real hardware also rounds register and shared-memory allocations up to a granularity, and on compute capability $\ge 8.0$ reserves 1 KB of shared memory per block for the system; NVIDIA's occupancy calculator includes both.)

## G80 examples

G80 SM: $B_{\max} = 8$, $T_{\max} = 768$, $R = 8192$ registers, $S = 16$ KB.

!!! example "Registers"

    Full occupancy (768 threads) leaves $\lfloor 8192/768\rfloor = 10$ registers per thread. With 256-thread blocks:

    | registers per thread | registers per block | $\lfloor 8192/(r\cdot256)\rfloor$ | resident threads |
    |---|---|---|---|
    | 10 | 2560 | 3 | 768 |
    | 11 | 2816 | 2 | 512 |
    | 16 | 4096 | 2 | 512 |

    One extra register removes a whole block: resident threads fall by a third, from 768 to 512, and the warps available for scheduling from 24 to 16.

!!! example "Shared memory"

    8 resident blocks need $s\le 16/8 = 2$ KB each. With $s = 5$ KB, $\lfloor16/5\rfloor = 3$ blocks.

    The tiled matrix product with $T = 16$ uses $2\times16\times16\times4$ B = 2 KB per block ([[tiled-matrix-multiplication]]), so shared memory would allow 8 blocks. The thread limit allows only $768/256 = 3$, so 3 blocks are resident and only 6 KB of the 16 KB is used: the binding limit is threads, not shared memory.

## Current hardware

The limits per compute capability (NVIDIA, CUDA Programming Guide):

| compute capability (example GPUs) | max resident blocks / SM | max resident warps / SM | max resident threads / SM | max shared memory / SM | max shared memory / block |
|---|---|---|---|---|---|
| 7.5 (Turing) | 16 | 32 | 1024 | 64 KB | 64 KB |
| 8.0 (A100) | 32 | 64 | 2048 | 164 KB | 163 KB |
| 8.6 (consumer Ampere) | 16 | 48 | 1536 | 100 KB | 99 KB |
| 8.9 (Ada) | 24 | 48 | 1536 | 100 KB | 99 KB |
| 9.0 (H100) | 32 | 64 | 2048 | 228 KB | 227 KB |
| 12.x (consumer Blackwell) | 24 | 48 | 1536 | 100 KB | 99 KB |

Common to all of these: warp size 32; at most 1024 threads per block (block dimensions $\le 1024\times1024\times64$); grid dimensions up to $2^{31}-1$ in x and 65 535 in y and z; 64 K 32-bit registers per SM; at most 255 registers per thread; 64 KB of constant memory. Shared memory above 48 KB per block must be requested explicitly (`cudaFuncSetAttribute` with `cudaFuncAttributeMaxDynamicSharedMemorySize`).

!!! example "The tiled kernel on compute capability 8.0 (computed for this note)"

    `ptxas -v` for `sm_80` (kernel compiled with clang 18 to PTX, assembled with ptxas 12.9; nvcc may allocate slightly differently): the tiled kernel uses 31-32 registers per thread and $2T^2\cdot4$ bytes of shared memory.

    | tile | threads per block | registers | shared memory | $B_{\max}$ | threads | registers | shared | blocks / SM | occupancy |
    |---|---|---|---|---|---|---|---|---|---|
    | 8 | 64 | 31 | 512 B | 32 | 32 | 33 | 109 | 32 | 100 % |
    | 16 | 256 | 32 | 2 KB | 32 | 8 | 8 | 54 | 8 | 100 % |
    | 32 | 1024 | 32 | 8 KB | 32 | 2 | 2 | 18 | 2 | 100 % |

    (Shared-memory column with the 1 KB per-block reservation.) Two variants for $T = 16$ show the limits biting: at 64 registers per thread the register file allows only 4 blocks (50 %); with 40 KB of shared memory per block, $4\times(40+1)$ KB = 164 KB allows 4 blocks (50 %). NVIDIA's header-only occupancy calculator (`cuda_occupancy.h`) gives the same block counts for all five cases and for $T = 16$ on compute capability 9.0.

    Unlike on G80, the $8\times8$ block is no longer limited by the block count, and $T = 32$ is allowed.

## Practice

- `nvcc --resource-usage` (or `-Xptxas -v`) prints registers, shared and local memory ("spill") per kernel.
- `__launch_bounds__(maxThreadsPerBlock, minBlocksPerSM)` on a kernel asks the compiler to limit registers so the stated occupancy is possible; forced too low, it spills registers to slow local memory.
- At run time, `cudaOccupancyMaxActiveBlocksPerMultiprocessor` evaluates Eq. [[#blocks-per-sm]] for the actual device, and Nsight Compute reports achieved occupancy.
- Higher occupancy is not always faster. A kernel that keeps more data per thread in registers (higher CGMA) can win at lower occupancy; measure.

## Limitations

- The four limits are per SM; the whole-GPU picture also needs enough blocks to give every SM work (at least a few blocks per SM, many more for load balance).
- Eq. [[#blocks-per-sm]] omits allocation granularity and the newer per-block limits (barriers, cluster launches); use the calculator for exact numbers.

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section F (all G80 and GT200 numbers, the compute-capability-8.0 table, and the cross-check against `cuda_occupancy.h` through `Claude outputs/occ_check.cpp`) and section H (register and shared-memory use from ptxas).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Sec. 5.4, pp. 90-92; Sec. 5.5, p. 92. Current limits: NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), Sec. 5.1, Tables 30-31 (consulted 2026-11-27). The occupancy formula is the book's reasoning written as one expression; the compute-capability-8.0 example was computed for this note.

Book items referred to in the text (Kirk and Hwu): Sec. 5.4; Sec. 5.1.
