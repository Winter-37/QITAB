---
id: warps-and-latency-hiding
title: Thread assignment to SMs, warps, and latency hiding
summary: The runtime hands blocks, whole, to streaming multiprocessors, up to per-SM limits on blocks and threads (G80 - 8 blocks, 768 threads; GT200 - 8 blocks, 1024 threads), and queues the rest. Inside an SM a block is split into warps of 32 threads with consecutive linear ids; the warp is the unit of scheduling. When a warp waits on a long-latency operation, the SM issues from another ready warp at no cost, so enough resident warps keep the arithmetic units busy without big caches. A simple issue model gives the number of warps needed, N ≥ 1 + L/c. A published block-size exercise (8×8, 16×16 or 32×32 on GT200) is worked, with a slip corrected - 1024/64 = 16, not 12.
status: in-progress
kind: theory
level: intermediate
tags: [cuda, streaming-multiprocessor, warp, warp-scheduling, latency-hiding, block-size, simt, occupancy, gt200, g80]
prerequisites: [cuda-thread-hierarchy-and-indexing, barrier-synchronization-and-transparent-scalability]
related: [cpu-and-gpu-design-philosophies, resource-limits-and-occupancy, cuda-memory-types-and-the-cgma-ratio]
key: warps-needed
order: 70
date: 2026-11-27
---

## Introduction

The programming model says nothing about when a thread runs. The hardware decides, and its choices explain why GPUs need so many threads and why block size matters. Warps are not part of the CUDA language, but every performance argument relies on them.

**The familiar picture.** A CPU hides memory latency with large caches and out-of-order execution.

**The result.** The runtime hands blocks, whole, to **streaming multiprocessors** (SMs), up to per-SM limits on blocks and threads, and queues the rest. Inside an SM a block is split into **warps** of 32 threads with consecutive linear indices, and the warp is the unit of scheduling. When a warp waits on a long-latency operation, the SM issues instructions from another ready warp at no cost. Enough resident warps therefore keep the arithmetic units busy without big caches. A simple issue model gives the number of warps needed, $N\ge1+L/c$ for a latency of $L$ cycles and $c$ cycles of work per instruction.

**How this note gets there.** It describes block assignment and warp formation, derives the latency-hiding condition, and works a block-size exercise, correcting a slip in the published answer.

## Blocks to SMs

When a kernel is launched, the runtime creates the grid and assigns it to the SMs **block by block**:

- A block is assigned to one SM as a whole and stays there until all its threads finish (this is what keeps barrier waits short; [[barrier-synchronization-and-transparent-scalability]]).
- Each SM holds several blocks at once, up to limits on the number of blocks, threads, registers and shared memory. If any resource is short, fewer blocks are assigned ([[resource-limits-and-occupancy]]).
- Blocks beyond what fits wait in a list; a new block is assigned when a resident one finishes. Most grids have far more blocks than fit at once.

Limits of the 2010 hardware:

| | SMs | blocks per SM | threads per SM | resident threads per chip | blocks per chip at once |
|---|---|---|---|---|---|
| G80 | 16 | 8 | 768 | 12 288 | 128 |
| GT200 | 30 | 8 | 1024 | 30 720 | 240 |

A GT200 SM can hold 4 blocks of 256 threads or 8 blocks of 128, but not 16 blocks of 64 (only 8 blocks allowed).

## Warps

Inside an SM, each block is divided into **warps** of 32 threads with consecutive linear ids $\ell = t_x + t_yB_x + t_zB_xB_y$ ([[cuda-thread-hierarchy-and-indexing]]): threads 0-31 form warp 0, 32-63 warp 1, and so on. The warp is the unit the SM schedules: one instruction is issued for all 32 threads of a warp together.

Number of resident warps for $n_b$ blocks of $T_b$ threads:

$$
N_w = n_b \left\lceil \frac{T_b}{32}\right\rceil .
$$

An example: blocks of 256 threads are 8 warps each; 3 such blocks on a G80 SM make 24 warps, the G80 maximum (768/32). GT200 allows 32 warps per SM. A block whose size is not a multiple of 32 wastes the unused lanes of its last warp.

## Latency hiding

A G80 or GT200 SM has 8 SPs but holds 24 or 32 warps. The reason: when the next instruction of a warp needs the result of a long-latency operation (a global-memory load costs hundreds of cycles, [[cuda-memory-types-and-the-cgma-ratio]]), that warp is not selected. The scheduler picks another resident warp whose operands are ready, by a priority rule. Switching costs nothing, because every resident warp keeps its registers in the SM ("zero-overhead thread scheduling"). The same mechanism covers pipelined arithmetic latency and branches.

This is why GPUs spend little chip area on caches and branch prediction: latency is tolerated by parallelism rather than reduced ([[cpu-and-gpu-design-philosophies]]).

**How many warps are enough? (a simple model.)** Suppose each warp, after a long-latency load of $L$ cycles, has $c$ cycles' worth of independent instructions to issue before it needs the next load, and the SM can issue from one warp per cycle. While one warp waits $L$ cycles, the others must fill those cycles, so the SM never idles if

$$
(N_w - 1)\,c \ge L \quad\Longleftrightarrow\quad N_w \ge 1 + \frac{L}{c}.
\label{warps-needed}
$$

With $L = 400$ cycles and $c = 20$, $N_w\ge 21$; with $c = 4$ (a load for almost every arithmetic instruction, as in the naive matrix product), $N_w \ge 101$, far more than any SM holds. Then no amount of scheduling hides the latency, and the remedy is to raise $c$: more arithmetic per load ([[tiled-matrix-multiplication]]), or more independent loads in flight per thread. The model ignores bandwidth limits and the details of issue, but it shows the trade-off.

## Worked example: block size for matrix multiplication on GT200

!!! example "8×8, 16×16 or 32×32 blocks? (registers and shared memory ignored)"

    GT200: at most 8 blocks, 1024 threads per SM, 512 threads per block.

    | block | threads | blocks per SM | threads per SM | warps per SM | verdict |
    |---|---|---|---|---|---|
    | 8×8 | 64 | $\min(8, 1024/64 = 16) = 8$ | 512 | 16 | half the thread capacity: block limit binds |
    | 16×16 | 256 | $\min(8, 1024/256 = 4) = 4$ | 1024 | 32 | full: best choice |
    | 32×32 | 1024 | — | — | — | cannot launch: 1024 > 512 per block |

    **Book slip.** The text says that with 8×8 blocks "we will need 1024/64 = 12 blocks to fully occupy an SM". $1024/64 = 16$; 12 is the G80 figure $768/64$. The conclusion (only 512 threads per SM, because of the 8-block limit) is unaffected.

    On a current GPU (compute capability 8.0: 32 blocks, 2048 threads, 1024 per block) all three shapes reach full occupancy if registers and shared memory allow: 32 blocks of 64, 8 of 256, or 2 of 1024 ([[resource-limits-and-occupancy]]).

!!! example "A 1024 × 1024 product with 1024 blocks, one element per thread"

    $1024^2/1024 = 1024$ elements per block, hence 1024 threads per block, which exceeds the G80 limit of 512. As stated the claim is impossible on G80. (On current GPUs a $32\times32$ block of 1024 threads is allowed, so the same launch is legal today.)

!!! note "SIMT and divergence"

    Because a warp issues one instruction for 32 threads, threads of one warp that take different branches of an `if` are executed one path after the other, with the inactive lanes masked: control divergence costs time but not correctness (planned for this chapter). Since compute capability 7.0 each thread has its own program counter, so divergent paths may also interleave; correctness must never depend on warp lock step ([[barrier-synchronization-and-transparent-scalability]]). Current SMs are split into four sub-partitions, each with its own warp scheduler, so the "one issue per cycle" of the model above is per sub-partition.

## Limitations

- Warp size (32) and per-SM limits are implementation properties. Query them (`cudaGetDeviceProperties`, `deviceQuery`) instead of hard-coding.
- Occupancy (resident warps / maximum) is a means, not the goal: a kernel with high arithmetic per load can be fast at modest occupancy, and a bandwidth-bound kernel stays bandwidth-bound at 100 %.

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section F (limits, warp counts, the block-size table, the slip).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Secs. 4.4-4.6, pp. 70-74, Figs. 4.9-4.10; Exercise 4.1, p. 74. Eq. [[#warps-needed]] is a simple issue model added for this note; current limits from NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), Sec. 5.1 (consulted 2026-11-27).

Book items referred to in the text (Kirk and Hwu): Fig. 4.9; Fig. 4.10; Sec. 4.5; Sec. 4.5; Sec. 6.1; Exercise 4.1.

The limits, the 256-thread example and the block-size exercise (Exercise 4.1) are Kirk and Hwu's; the issue model is not from that book.
