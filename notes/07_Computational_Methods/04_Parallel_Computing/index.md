Parallel programming for GPUs, from why the hardware looks as it does to a tiled matrix product in shared memory: the CUDA model of threads, blocks and grids, barrier synchronization, warps and latency hiding, the memory hierarchy, and the resource limits that decide how many threads an SM can run.

## What this chapter is about

A modern GPU finishes far more arithmetic per second than a CPU, but only for programs written in a particular way:

- the work is split into thousands of independent, identical pieces (data parallelism);
- each piece is a thread; threads are grouped into blocks that can share fast on-chip memory and synchronize;
- data are moved to the device once, and reused from registers and shared memory as much as possible, because global memory bandwidth, not arithmetic, is usually the limit.

This chapter develops that model with CUDA, following the first five chapters of Kirk and Hwu's *Programming Massively Parallel Processors*. The running example is the matrix product, taken from a CPU triple loop to a one-block kernel, a multi-block kernel and finally a tiled shared-memory kernel, with the cost of each counted exactly.

## Why it matters

Most of the arithmetic in electronic structure is dense linear algebra and tensor contraction, the workload GPUs are built for. Even when the work is done by libraries, the concepts here decide what is fast:

- why a kernel with one global load per flop runs at a few percent of peak, and how tiling raises the ratio by the tile size;
- why a GPU needs tens of thousands of threads, and why one extra register per thread can remove a third of them;
- why there is no barrier between blocks, and what that buys (the same code runs on any size of GPU);
- why moving data across PCIe can cost more than the computation;
- why only the parallel fraction of a program can be accelerated.

## The main ideas, in order

1. **Hardware.** Latency-oriented CPUs against throughput-oriented GPUs; memory bandwidth; the graphics origins of the design.
2. **Speedup.** Amdahl's law and the "peach" of sequential and parallel code.
3. **Models.** Data parallelism; SPMD versus SIMD; MPI, OpenMP, CUDA and OpenCL.
4. **A CUDA program.** Host and device, kernels, `cudaMalloc`/`cudaMemcpy`, the stub function, function qualifiers.
5. **Indexing.** Grids, blocks, `threadIdx`/`blockIdx`, the global index, the multi-block matrix product.
6. **Synchronization.** `__syncthreads()`, its rules, transparent scalability, a race in shared memory.
7. **Execution.** Blocks on SMs, warps, latency hiding, choosing a block size.
8. **Memory.** The CGMA ratio and the bandwidth bound; registers, local, shared, global and constant memory.
9. **Tiling.** The tiled matrix product, its load count $2W^3/T$, and its two barriers.
10. **Limits.** Registers and shared memory as limits on resident threads (occupancy), on G80 and on current GPUs.
11. **Synopsis.** A checklist for a first kernel, common bugs, and what comes next.

## How to read it

**Path.**

1. [[cpu-and-gpu-design-philosophies]]
2. [[amdahls-law-and-parallel-speedup]]
3. [[parallel-programming-models]]
4. [[cuda-program-structure]]
5. [[cuda-thread-hierarchy-and-indexing]]
6. [[barrier-synchronization-and-transparent-scalability]]
7. [[warps-and-latency-hiding]]
8. [[cuda-memory-types-and-the-cgma-ratio]]
9. [[tiled-matrix-multiplication]]
10. [[resource-limits-and-occupancy]]
11. [[writing-a-first-gpu-kernel]] (the synopsis)

**Needs.** C or C++ at the level of pointers, arrays and row-major indexing; matrix multiplication. No earlier chapter of this part is required. For the remarks on where GPUs enter electronic structure: integral transformations and density fitting (Part 4, Chapter 4; Part 6, Chapter 1) and iterative eigensolvers (Chapter 3 of this part).

**Leads to.** Chapter 5 of this part (high-performance computing: clusters, profiling, integral-direct algorithms); GPU-accelerated Fock builds, integral transformations and $\sigma$-vector products, through library GEMMs that implement the tiling of Section 9.

**Core (first pass).** [[cpu-and-gpu-design-philosophies]], [[cuda-program-structure]], [[cuda-thread-hierarchy-and-indexing]], [[cuda-memory-types-and-the-cgma-ratio]], [[tiled-matrix-multiplication]], [[writing-a-first-gpu-kernel]].

**Deep (second pass).** [[amdahls-law-and-parallel-speedup]], [[parallel-programming-models]], [[barrier-synchronization-and-transparent-scalability]], [[warps-and-latency-hiding]], [[resource-limits-and-occupancy]].

**Checkpoint.** For $W\times W$ matrices and $T\times T$ tiles, derive the number of global loads of the simple and the tiled kernels ($2W^3$ and $2W^3/T$) and the CGMA ratio of each; say what goes wrong if either `__syncthreads()` of the tiled kernel is removed. Then compute how many $16\times16$ blocks fit on an SM with 2048 threads, 64 K registers and 164 KB of shared memory if the kernel uses 40 registers per thread and 2 KB of shared memory per block (answer: 6, limited by registers).

**Source.** Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Chs. 1-5, pp. 1-93. The book describes the 2006-2009 hardware (G80, GT200); every note separates the book's numbers from current limits, which are taken from NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), Sec. 5.1. Every number is checked by `Claude outputs/part7_ch4_parallel_computing.py`, which emulates the kernels thread by thread in Python; the CUDA code is in `Claude outputs/part7_ch4_kernels.cu` (compiled to PTX for `sm_80` and `sm_90`; not run on a GPU for these notes). Book slips found on the way: the one-block size limit is $22\times22$, not $16\times16$ (Sec. 4.2); "1024/64 = 12" should read 16 (Sec. 4.5); Fig. 3.9 calls `cudaMemcpy` asynchronous.

**Planned sections:** Warp divergence and the parallel reduction (PMPP Sec. 6.1); Memory coalescing and DRAM bursts (Sec. 6.2); Shared-memory banks and bank conflicts; Data prefetching and thread granularity (Secs. 6.4-6.6); Floating point on GPUs (Ch. 7); Constant memory and register tiling: the electrostatic-potential case study (Ch. 9); Prefix sum (scan) and atomics; Streams and overlap of transfers with computation; CuPy and Numba kernels from Python; OpenMP and MPI on CPUs.
