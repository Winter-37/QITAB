---
id: parallel-programming-models
title: Data parallelism and parallel programming models (MPI, OpenMP, CUDA, OpenCL)
summary: Data parallelism - many operations on a data structure that can safely run at the same time - is what GPUs exploit; a W × W matrix product has W² independent dot products of W multiply-adds each. CUDA is single-program multiple-data (SPMD), which is not SIMD - threads run the same program but need not run the same instruction at the same time. The main models compared - MPI (distributed memory, explicit messages, scales to clusters), OpenMP (shared memory, compiler-managed loops, limited by thread overhead and cache coherence), CUDA (shared memory inside a block, cheap threads, no coherence across blocks) and OpenCL (the vendor-neutral standard with the same concepts) - and how they are combined in practice.
status: in-progress
kind: comparison
level: introductory
tags: [data-parallelism, spmd, simd, mpi, openmp, cuda, opencl, programming-model, task-parallelism]
prerequisites: [cpu-and-gpu-design-philosophies]
related: [amdahls-law-and-parallel-speedup, cuda-program-structure, barrier-synchronization-and-transparent-scalability]
order: 30
date: 2026-11-27
---

## Introduction

A parallel program needs two decisions: what work can run at the same time, and how the workers share data. The first is a property of the problem, the second of the programming model.

**The familiar picture.** Running independent calculations, such as the points of a potential energy surface scan, on separate cores or nodes.

**The result.** **Data parallelism**, many operations on a data structure that can safely run at the same time, is what GPUs exploit: a $W\times W$ matrix product contains $W^2$ independent dot products of $W$ multiply-adds each. CUDA is **single-program multiple-data** (SPMD), which is not SIMD: threads run the same program but need not execute the same instruction at the same time. **MPI** uses distributed memory and explicit messages and scales to clusters. **OpenMP** parallelizes loops in shared memory and is limited by thread overhead and cache coherence. **CUDA** has cheap threads and shared memory inside a block but no coherence across blocks, and **OpenCL** is the vendor-neutral standard with the same concepts. Large codes combine several of them.

**How this note gets there.** It defines data parallelism with the matrix product as example, distinguishes SPMD from SIMD, and compares the four models and how they are combined in practice.

## Data parallelism

**Definition.** A computation is data parallel when many arithmetic operations on a data structure can be performed simultaneously without changing the result: no operation needs the result of another in the same step.

**Example: the matrix product.** For $\mathbf P = \mathbf M\mathbf N$ with $W\times W$ matrices,

$$
P_{rc} = \sum_{k=0}^{W-1} M_{rk}\,N_{kc}, \qquad r,c = 0,\dots,W-1 .
\label{matmul}
$$

The $W^2$ dot products are independent of one another; each is $W$ multiplications and $W$ additions. For $W = 1000$ that is $10^6$ independent tasks of 2000 operations. Within one dot product the sum is a reduction, which is parallel too but needs cooperation (not treated here).

Physical simulations are rich in data parallelism for the same reason: pixels of an image, grid points of a field, or particles in a time step are updated independently within a step and reconciled at the end of it.

**Task parallelism**, by contrast, runs *different* operations at the same time (I/O alongside computation, two independent stages of an algorithm). Multicore CPUs often exploit coarse task parallelism; GPUs need fine-grained data parallelism, thousands of identical tasks ([[cpu-and-gpu-design-philosophies]]).

## SPMD is not SIMD

- **SIMD** (single instruction, multiple data): all processing units execute *the same instruction* at the same instant on different data (vector units, AVX).
- **SPMD** (single program, multiple data): all units run *the same program* on different parts of the data, but each follows its own path through it and need not be at the same instruction.

A CUDA kernel is SPMD: every thread runs the kernel function, and threads can branch differently (footnote 4). The hardware *implements* it by issuing one instruction for a group of 32 threads at a time (a warp), so divergent branches cost time ([[warps-and-latency-hiding]]). Correctness never depends on that grouping; performance does.

## The models compared

| | MPI | OpenMP | CUDA | OpenCL |
|---|---|---|---|---|
| memory | distributed: no shared memory between nodes | shared by all threads | separate host and device memories; shared memory within a thread block | as CUDA (local memory = CUDA shared memory) |
| communication | explicit messages | reads and writes to shared variables | `cudaMemcpy` between host and device; shared memory and barriers within a block | as CUDA, through API calls |
| who manages parallelism | programmer | mostly the compiler (directives on loops) | programmer (kernels, launch configuration) | programmer, more API boilerplate |
| scales to | more than 100 000 nodes | a few hundred cores (thread overhead, cache-coherence hardware) | all SMs of a GPU; no coherence needed across blocks | as CUDA, across vendors |
| cost of porting | high: data must be partitioned and moved by hand | low | moderate | higher than CUDA (in 2010) |

The usual arguments:

- **MPI** succeeds on clusters, but porting is expensive because nothing is shared. CUDA provides shared memory *within* a block, which removes much of that difficulty for the GPU part; host-device transfers resemble one-sided message passing.
- **OpenMP** is as easy as CUDA to program because memory is shared, but its thread management and the need for cache coherence limit scaling. CUDA reaches much higher thread counts by keeping threads cheap and *not* providing coherence between blocks. The price: CUDA suits a narrower range of applications than OpenMP.
- **OpenCL** standardizes the same ideas across vendors. In 2010 it was lower level and slower than CUDA; its concepts map one to one onto CUDA's, so learning CUDA first transfers directly.

In practice the models are combined: MPI between nodes, OpenMP or threads across the cores of a node, CUDA (or a directive model) on each GPU. Three goals for parallel code apply to all of them: high performance, correct and debuggable behaviour, and scalability to future hardware with more parallelism.

!!! note "Since 2010"

    Since 2010 directive-based GPU offload has become common (OpenACC, and OpenMP 4.5+ `target` regions), as have portability layers (Kokkos, SYCL, HIP for AMD GPUs). All expose the same concepts: a grid of independent work items, groups that share fast memory and synchronize, and explicit host-device data movement. In Python, CuPy and Numba expose CUDA kernels with the same grid/block indexing described in [[cuda-thread-hierarchy-and-indexing]].

## Limitations

- The table describes the programming models, not hardware limits: MPI and CUDA are routinely combined on GPU clusters.
- The OpenMP scaling figure is a 2010 statement about shared-memory machines; it is not a hard limit.

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Secs. 1.4-1.5, pp. 13-16; Sec. 3.1, pp. 39-41, Fig. 3.1; Sec. 3.5, p. 51 (footnote 4 on SPMD and SIMD). The "Beyond the book" box is general background, not from PMPP.

Book items referred to in the text (Kirk and Hwu): Sec. 3.5; Sec. 1.4; Ch. 11; Sec. 1.5.

The arguments comparing the models and the goals for parallel code are Kirk and Hwu's (Secs. 1.4, 3.1).
