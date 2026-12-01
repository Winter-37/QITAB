---
id: barrier-synchronization-and-transparent-scalability
title: Barrier synchronization and transparent scalability
summary: __syncthreads() holds every thread of a block until all of them reach it; it must be reached by all threads of the block or by none, so a barrier inside a branch that only some threads take is an error. Because threads of different blocks can never wait for each other, blocks may run in any order and on any number of SMs - the same binary runs, faster or slower, on small and large GPUs. The only grid-wide barrier is the end of a kernel. A published exercise (an in-place tile transpose through shared memory without a barrier) is analysed - on lock-step warps it is correct only for BLOCK_SIZE ≤ 5, one warp per block - and fixed.
status: in-progress
kind: theory
level: intermediate
tags: [cuda, __syncthreads, barrier, synchronization, race-condition, transparent-scalability, thread-block, shared-memory, deadlock]
prerequisites: [cuda-thread-hierarchy-and-indexing]
related: [warps-and-latency-hiding, tiled-matrix-multiplication, parallel-programming-models]
order: 60
date: 2026-11-27
---

## Introduction

Threads in a block often work in phases: first all of them load data into shared memory, then all of them use it. The second phase must not start in any thread before the first has finished in every thread.

**The familiar picture.** A barrier in OpenMP or MPI: every worker waits until all have arrived.

**The result.** `__syncthreads()` holds every thread of a block until all of them reach it. It must be reached by all threads of the block or by none, so a barrier inside a branch that only some threads take is an error. Threads of different blocks can never wait for each other. Blocks may therefore run in any order and on any number of streaming multiprocessors, and the same binary runs, faster or slower, on small and large GPUs: **transparent scalability**. The only grid-wide barrier is the end of a kernel.

**How this note gets there.** It defines the barrier and its rules, explains why there is no barrier across blocks and what that buys, and analyses an in-place tile transpose that omits the barrier, which is correct only for very small blocks.

## The barrier

`__syncthreads()` called in a kernel holds the calling thread until **every thread of its block** has reached the same call. Afterwards, all writes to shared (and global) memory made by the block's threads before the barrier are visible to all threads of the block.

**Rule.** A `__syncthreads()` must be executed by all threads of the block or by none.

- Inside `if (cond) { ...; __syncthreads(); }`, `cond` must have the same value in every thread of the block.
- In `if (c) { __syncthreads(); } else { __syncthreads(); }` the two calls are *different* barriers. If some threads take each branch, each group waits at its own barrier for threads that never arrive: the block hangs (the classic description; on current hardware the behaviour is undefined).

An analogy: four friends drive to a mall and shop in different stores in parallel; the car leaves only when all four are back.

**Hardware support.** To keep waiting times short, the runtime assigns all threads of a block to the same SM at the same time, as a unit ([[warps-and-latency-hiding]]). A block is never half-resident.

## No barrier between blocks: transparent scalability

There is no way for a thread to wait for a thread of another block. The runtime may therefore execute blocks in **any order**, concurrently or one after another:

- a small GPU runs, say, 2 blocks at a time; a large one runs 4, or 100;
- the same compiled kernel gives the same result on both, only faster on the larger one.

This is **transparent scalability**: the programmer exposes parallelism as many independent blocks, and the hardware decides how much of it to run at once. The price is a programming rule:

- **The only safe grid-wide synchronization is the end of a kernel.** Work that needs a global barrier is split into two kernels; the second launch starts after the first grid has finished. Data pass between them in global memory (for example a `__device__` global variable, which persists across launches; [[cuda-memory-types-and-the-cgma-ratio]]).
- Waiting on a flag set by another block (a hand-written spin lock across blocks) can deadlock, since the other block may not be resident until the waiting block finishes.

## Worked example: a race in shared memory

The exercise transposes each `BLOCK_SIZE` × `BLOCK_SIZE` tile of a matrix in place, with `BLOCK_SIZE` known at compile time and between 1 and 20:

```cuda
__global__ void BlockTranspose(float* A_elements, int A_width, int A_height)
{
    __shared__ float blockA[BLOCK_SIZE][BLOCK_SIZE];
    int baseIdx  = blockIdx.x * BLOCK_SIZE + threadIdx.x;
    baseIdx     += (blockIdx.y * BLOCK_SIZE + threadIdx.y) * A_width;
    blockA[threadIdx.y][threadIdx.x] = A_elements[baseIdx];      // S1: write own slot
    A_elements[baseIdx] = blockA[threadIdx.x][threadIdx.y];      // S2: read partner's slot
}
```

**Analysis.** Thread $(t_x,t_y)$ reads in S2 the slot that thread $(t_y,t_x)$ writes in S1. Nothing orders the partner's S1 before this thread's S2: a **read-after-write race**.

- When does it work anyway? If S1 completes in *all* threads before S2 starts in any. On hardware that executes each warp of 32 threads in lock step (G80, GT200), the whole block is one warp when $B^2\le32$ ($B$ = BLOCK_SIZE), i.e. for $B\le 5$. Then S1 runs for every thread before S2 runs for any.
- For BLOCK_SIZE $\ge 6$ the block has two or more warps. If one warp runs S1 and S2 before another warp has run S1, the first warp reads uninitialized slots. Whether that happens depends on scheduling; the result is not guaranteed.

Every BLOCK_SIZE in the range satisfies the thread limit ($20^2 = 400\le512$), so the restriction comes from the race alone.

**Fix.** Put `__syncthreads();` between S1 and S2. Then the kernel is correct for every BLOCK_SIZE. In-place writing to `A_elements` is safe: each thread writes only the global element it read itself.

!!! example "Emulated schedules (computed for this note)"

    The kernel was emulated with lock-step warps of 32 consecutive linear thread ids, under (a) a worst-case order (each warp runs S1 and S2 before the next warp starts, last warp first) and (b) 50 random interleavings of warps. It transposed every tile correctly for BLOCK_SIZE = 1, 2, 3, 4, 5 and failed for every BLOCK_SIZE from 6 to 20.

!!! warning "Do not rely on lock-step warps"

    Since compute capability 7.0 (Volta), threads of a warp are scheduled independently and may diverge and reconverge at any point. Code that relies on implicit warp-level synchronization, like the BLOCK_SIZE $\le 5$ case above, is not guaranteed to work; use `__syncthreads()` (block) or `__syncwarp()` (warp). Grid-wide synchronization inside one kernel is available only through cooperative launches (`cudaLaunchCooperativeKernel` with `cooperative_groups::this_grid().sync()`), which require all blocks to be resident at once.

## Limitations

- A barrier costs time: all threads of the block wait for the slowest one. Few barriers per phase of real work is the goal.
- Barriers order memory within a block only. Cooperation between blocks during a kernel needs atomic operations (introduced with the Tesla architecture) and care.

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section G (the transpose race), and section D (the same effect for the two barriers of the tiled matrix product).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Sec. 4.3, pp. 68-70, Fig. 4.8; Sec. 4.6, p. 74; Exercises 4.2-4.3, p. 75; Sec. 5.2, p. 82 (global variables across kernel launches). The analysis of the exercise and the "Beyond the book" box were written for this note (NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), independent thread scheduling and cooperative groups, consulted 2026-11-27).

Book items referred to in the text (Kirk and Hwu): Fig. 4.8; Exercises 4.2 and 4.3; Exercise 4.3; Sec. 2.2.

The analogy, the transpose exercise (Exercises 4.2-4.3) and the description of divergent barriers are Kirk and Hwu's.
