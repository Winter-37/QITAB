---
id: writing-a-first-gpu-kernel
title: Writing a first GPU kernel - checklist, common bugs and what comes next
summary: Synopsis of the chapter. A step-by-step route from a loop nest to a correct and reasonably fast CUDA kernel - find the data parallelism, decide what one thread computes, write the index arithmetic and bounds tests, move data once, check every call, verify against a CPU reference, then estimate the CGMA bound and occupancy before optimizing. A one-table syntax reference, the bugs most first kernels contain and how each shows up, the tools that find them, where the same ideas appear in electronic-structure codes, and which later topics of the source are not yet covered.
status: in-progress
kind: reference
level: introductory
tags: [cuda, checklist, synopsis, debugging, compute-sanitizer, nsight, gpu-programming, cupy, cublas]
prerequisites: [cuda-program-structure, cuda-thread-hierarchy-and-indexing, tiled-matrix-multiplication, resource-limits-and-occupancy]
related: [amdahls-law-and-parallel-speedup, barrier-synchronization-and-transparent-scalability, warps-and-latency-hiding, cuda-memory-types-and-the-cgma-ratio]
order: 110
date: 2026-11-27
---

## Introduction

Writing a first GPU kernel is easier with a fixed procedure than with a list of features. This note condenses the chapter into such a procedure, each step pointing to the note that justifies it.

**The familiar picture.** Porting a numerical loop nest to a new language: translate it, test it against the old version, then optimize.

**The result.** Find the data parallelism, decide what one thread computes, write the index arithmetic and bounds tests, move data once, check every API call, and verify against a CPU reference. Only then estimate the CGMA bound and the occupancy, and start optimizing. Most first kernels contain the same few bugs, each with a recognizable symptom and a tool that finds it.

**How this note gets there.** It gives the procedure step by step, a one-table syntax reference, the common bugs and the tools that find them, where the same ideas appear in electronic-structure codes, and the later topics of the source that are not yet covered.

## From a loop nest to a kernel

1. **Profile the CPU code first.** Only the fraction $p$ of time in data-parallel loops can be accelerated; the total gain is at most $1/(1-p)$ ([[amdahls-law-and-parallel-speedup]]).
2. **Find the independent work.** Iterations that do not depend on each other within a step: output elements of a product, grid points, particles ([[parallel-programming-models]]).
3. **Decide what one thread computes.** Usually one output element. The outer loops over those elements become the grid; the remaining (inner) loop stays in the kernel ([[cuda-program-structure]]).
4. **Write the index map** and its inverse, with `threadIdx.x` along the contiguous (last, row-major) index: `col = blockIdx.x*blockDim.x + threadIdx.x`, `row = blockIdx.y*blockDim.y + threadIdx.y`. Launch $\lceil n/B\rceil$ blocks and guard with `if (row < H && col < W)` ([[cuda-thread-hierarchy-and-indexing]]).
5. **Choose the block size**: a multiple of 32 threads, typically 128-256 in one dimension or $16\times16$ in two ([[warps-and-latency-hiding]]).
6. **Move data once.** Allocate and copy before the first kernel, keep intermediate results on the device, copy back at the end. Each PCIe transfer is about an order of magnitude slower than device memory ([[cpu-and-gpu-design-philosophies]]).
7. **Check every runtime call and every launch** (`cudaGetLastError` after the launch, status of the next synchronizing call).
8. **Verify against a CPU reference** on sizes that are *not* multiples of the block size, with a tolerance suited to single precision.
9. **Estimate the bound.** Count flops per global access (CGMA) and compare $\frac Bw\,\text{CGMA}$ with the peak ([[cuda-memory-types-and-the-cgma-ratio]]). If memory bound, look for reuse that can be staged in shared memory or registers ([[tiled-matrix-multiplication]]).
10. **Check occupancy** from the compiler's register and shared-memory report ([[resource-limits-and-occupancy]]). Then measure; tune only what the profiler shows.

## Syntax at a glance

| need | CUDA |
|---|---|
| kernel / device helper / both | `__global__ void k(...)`, `__device__ T f(...)`, `__host__ __device__ T g(...)` |
| launch | `k<<<dim3(gx, gy), dim3(bx, by), sharedBytes, stream>>>(args)` |
| coordinates and sizes | `threadIdx`, `blockIdx`, `blockDim`, `gridDim` (`.x .y .z`) |
| global index (1D) | `blockIdx.x*blockDim.x + threadIdx.x` |
| device memory | `cudaMalloc`, `cudaFree`, `cudaMemcpy(dst, src, bytes, cudaMemcpyHostToDevice)` |
| block-shared array | `__shared__ float tile[16][16];` |
| constant data | `__constant__ float c[256];` + `cudaMemcpyToSymbol` |
| block barrier | `__syncthreads();` |
| errors | `cudaGetLastError()`, `cudaDeviceSynchronize()`, `cudaGetErrorString(e)` |
| timing | `cudaEventRecord`, `cudaEventSynchronize`, `cudaEventElapsedTime` |
| device limits | `cudaGetDeviceProperties(&prop, 0)` |

## Common bugs

| bug | symptom | cause and fix |
|---|---|---|
| no bounds test | wrong values or crash only for some sizes | the last block has idle threads that write out of range; guard every access |
| integer division for the grid | the end of the array is not computed | use `(n + B - 1) / B` |
| x and y swapped | wrong results, or slow (uncoalesced) | x is the column (contiguous) index in row-major storage |
| host pointer passed to a kernel (or device pointer dereferenced on the host) | illegal address error, segmentation fault | keep host and device pointers apart (`d` suffix) |
| missing `__syncthreads()` | results change from run to run | read-after-write or write-after-read race on shared memory ([[barrier-synchronization-and-transparent-scalability]]) |
| `__syncthreads()` inside a divergent branch | hang or undefined behaviour | every thread of the block must reach the same barrier |
| timing without synchronization | impossibly fast kernels | launches are asynchronous; synchronize or use events |
| unchecked errors | a later, unrelated call fails | check after every launch while developing |
| block larger than the limit | the kernel does nothing (launch error) | at most 1024 threads per block today (512 in 2010) |

**Tools.** `compute-sanitizer` (memcheck for out-of-range and misaligned accesses, racecheck for shared-memory races, synccheck for barrier misuse), `cuda-gdb`, Nsight Systems (timeline: transfers, launches, idle gaps) and Nsight Compute (per-kernel: achieved bandwidth, occupancy, stall reasons).

## Where this meets electronic structure

The kernels of this chapter are the building blocks of GPU quantum chemistry, but most of the arithmetic in practice goes through libraries:

- **Dense contractions** (AO-to-MO transformations, [[molecular-hamiltonian-in-the-mo-basis]]; density-fitted Coulomb and exchange builds, [[density-fitting-and-cholesky-decomposition]]; correlated amplitude equations) are matrix products. Library GEMMs (cuBLAS, cuTENSOR) implement the tiling of [[tiled-matrix-multiplication]] and much more, and reach a large fraction of peak; a hand-written kernel will not compete.
- **Integral evaluation** ([[electron-repulsion-integrals-md-os-rys]]) is irregular: different shell types cost very differently, which creates load imbalance and divergence across a warp. GPU integral codes group shell quartets by type before launching kernels.
- **Iterative solvers** ([[davidson-and-jacobi-davidson-methods]]) need only products $\mathbf A\mathbf v$; the product (a $\sigma$ vector, a Fock-like build) is what goes to the GPU, and the small subspace problem stays on the CPU.
- **Small problems** do not pay: when matrices are a few hundred wide, launch and transfer overheads can exceed the work.

From Python, CuPy (NumPy-like arrays on the GPU, with cuBLAS behind `@`) and Numba (`@cuda.jit` kernels with the same `threadIdx`/`blockIdx` model) are the shortest path to trying these ideas.

## What this chapter does not yet cover

From the later chapters of the source:

- **Performance considerations**: warp divergence, shown with a parallel sum reduction in shared memory; memory coalescing and DRAM bursts; dynamic partitioning of SM resources; data prefetching; instruction mix; thread granularity.
- **Floating point**: representation, rounding and accuracy on GPUs (the general theory is in [[floating-point-and-numerical-error]]).
- **Case studies**: MRI reconstruction and molecular visualization (electrostatic potential maps); constant memory, register tiling, multiple GPUs.
- **Computational thinking**: problem decomposition and algorithm selection; OpenCL.
- **Patterns the first edition does not treat**: prefix sum (scan), histograms and atomics, sparse matrix-vector products, streams and overlap of copies with kernels. Later editions of the source and the CUDA documentation cover them.

## Source

Synopsis of Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Chs. 1-5, with the chapter list of Chs. 6-12 (Sec. 1.6, pp. 16-18). The syntax table, bug list, tools and the electronic-structure remarks are general practice written for this note, not from PMPP; tool and API names follow NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), consulted 2026-11-27.

Book items referred to in the text (Kirk and Hwu): Ch. 6; Ch. 7; Chs. 8-9; Ch. 10; Ch. 11.

The later topics are those of Kirk and Hwu, Chs. 6-10 (first edition).
