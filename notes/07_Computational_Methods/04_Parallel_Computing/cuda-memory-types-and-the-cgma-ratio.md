---
id: cuda-memory-types-and-the-cgma-ratio
title: CUDA memory types and the compute-to-global-memory-access (CGMA) ratio
summary: A kernel can run no faster than global memory delivers its operands - at most (B / bytes per value) × CGMA flop/s, where CGMA is the number of floating-point operations per global-memory access. The simple matrix kernel has CGMA = 1, so on G80 (86.4 GB/s) it is capped at 21.6 GFLOPS against a 367 GFLOPS peak. CUDA's memories - registers (per thread), shared memory (per block, on chip), global and constant memory (per grid, off chip; constant is cached and read-only) and local memory (per-thread arrays, off chip) - are chosen by how a variable is declared, which fixes its scope and lifetime. Raising CGMA by moving reused data into registers and shared memory is the central optimization of GPU programming.
status: in-progress
kind: theory
level: intermediate
tags: [cuda, memory-hierarchy, global-memory, shared-memory, registers, constant-memory, local-memory, cgma, arithmetic-intensity, memory-bandwidth, roofline]
prerequisites: [cuda-thread-hierarchy-and-indexing]
related: [tiled-matrix-multiplication, resource-limits-and-occupancy, warps-and-latency-hiding, cpu-and-gpu-design-philosophies]
key: cgma-bound
order: 80
date: 2026-11-27
---

## Introduction

Global memory is DRAM, with long latency and finite bandwidth. Many resident threads hide the latency ([[warps-and-latency-hiding]]), but nothing hides a lack of bandwidth: if every operation needs a new operand from DRAM, the memory system, not the arithmetic units, sets the speed.

**The familiar picture.** Arithmetic intensity on a CPU: a blocked matrix product reuses data from cache, while a dot product is limited by memory speed.

**The result.** A kernel can run no faster than global memory delivers its operands: at most (bandwidth ÷ bytes per value) × CGMA flop/s, where the **CGMA ratio** is the number of floating-point operations per global-memory access. The simple matrix kernel has CGMA = 1, so on the G80 (86.4 GB/s) it is capped at 21.6 GFLOPS against a 367 GFLOPS peak. CUDA offers **registers** (per thread), **shared memory** (per block, on chip), **global** and **constant** memory (per grid, off chip) and **local** memory (per-thread arrays, off chip). How a variable is declared fixes its memory, scope and lifetime. Moving reused data into registers and shared memory to raise CGMA is the central optimization of GPU programming.

**How this note gets there.** It derives the bandwidth bound, evaluates it for the simple kernel, and describes each memory type with its declaration, scope, lifetime and speed.

## The CGMA ratio and the bandwidth bound

**Definition.** The compute to global memory access ratio of a region of a kernel is

$$
\text{CGMA} = \frac{\text{floating-point operations}}{\text{global-memory accesses}} .
$$

**Bound.** Let $B$ be the global-memory bandwidth (bytes/s) and $w$ the size of one value (4 bytes in single precision, 8 in double). Global memory supplies at most $B/w$ values per second, and each value enables CGMA operations, so the attainable rate is

$$
F \le \min\!\left(F_{\text{peak}},\; \frac{B}{w}\,\text{CGMA}\right).
\label{cgma-bound}
$$

A kernel with $\frac{B}{w}\text{CGMA} < F_{\text{peak}}$ is **memory bound**; raising CGMA is the only way to speed it up. Full use of the arithmetic needs

$$
\text{CGMA} \ge \frac{w\,F_{\text{peak}}}{B}.
\label{cgma-needed}
$$

CGMA is the 2010 name for what is now usually called **arithmetic intensity** (there in flop per byte, i.e. CGMA$/w$), and Eq. [[#cgma-bound]] is the "roofline".

## Worked example

!!! example "The multi-block matrix kernel on G80"

    The inner loop of [[cuda-thread-hierarchy-and-indexing]]'s kernel,

    `Pvalue += Md[Row*Width + k] * Nd[k*Width + Col];`

    does one multiply and one add (2 flops) for two global loads: CGMA = 1.0. With $B = 86.4$ GB/s and $w = 4$ B:

    $$
    \frac{86.4}{4}\times 1 = 21.6\ \text{GFLOPS},
    $$

    about 6 % of the G80's 367 GFLOPS peak quoted in the same section. Eq. [[#cgma-needed]] asks for CGMA $\ge 4\times367/86.4 \approx 17$. The tiled kernel reaches CGMA $= T$ with $T\times T$ tiles: $21.6\times16 = 345.6$ GFLOPS for $16\times16$ tiles ([[tiled-matrix-multiplication]]). In double precision ($w = 8$) the same CGMA-1 kernel would be capped at 10.8 GFLOPS on the same memory.

    For a hypothetical current device with $B = 2000$ GB/s and $F_{\text{peak}} = 20$ TFLOPS (round numbers, not a specific product), Eq. [[#cgma-needed]] gives CGMA $\ge 4\times20\,000/2000 = 40$ in single precision: the gap between arithmetic and bandwidth has grown, not shrunk.

## The memory types

All are declared in device code; the declaration decides where a variable lives, which threads see it (**scope**) and how long it exists (**lifetime**) ():

| declaration | memory | scope | lifetime | on chip? |
|---|---|---|---|---|
| automatic scalar in a kernel or device function (`int tx; float Pvalue;`) | register | thread | kernel | yes |
| automatic array (`float buf[8];`) | local | thread | kernel | no (device DRAM) |
| `__shared__ float Mds[16][16];` (`__device__` optional) | shared | block | kernel | yes |
| `__device__ float GlobalVar;` (outside any function) | global | grid | application | no |
| `__constant__ float ConstVar;` (`__device__` optional, outside any function) | constant | grid | application | no (cached) |

and buffers allocated with `cudaMalloc` are global memory ([[cuda-program-structure]]). Properties:

- **Registers.** Private to a thread, the fastest storage, but a fixed number per SM shared by all resident threads ([[resource-limits-and-occupancy]]). One copy per thread: a kernel with $10^6$ threads has $10^6$ copies of each automatic variable.
- **Local memory.** Per-thread arrays that the compiler cannot keep in registers (an array indexed by a run-time value) go to "local" memory, which physically lives in device DRAM: as slow as global memory. The compiler may keep an array in registers if every index is a compile-time constant. Per-thread arrays are rarely needed in kernels.
- **Shared memory.** On-chip, one instance per block, visible to all its threads, gone when the kernel ends. It is the means for threads of a block to share inputs and intermediate results, with `__syncthreads()` to order accesses ([[barrier-synchronization-and-transparent-scalability]]). Its size can be set at launch with `extern __shared__` arrays.
- **Global memory.** Large, off-chip, read and written by host (through the API) and device. `__device__` global variables persist across kernel launches and are the way to pass data from one kernel to the next; there is no synchronization between blocks during a kernel other than its end.
- **Constant memory.** Read-only from the device, written by the host, 64 KB in total. Stored in DRAM but cached; fast when all threads of a warp read the *same* address (a broadcast), as for parameters or small coefficient tables.

**Pointers** in device code point to global memory: either a `cudaMalloc` address passed as a kernel argument, or the address of a `__device__` variable (`float* p = &GlobalVar;`).

The trade-off that drives everything else: **global memory is large and slow, shared memory and registers are small and fast.** Fast memory helps only if data are reused, and it can be used only if the reused data are small enough to fit.

!!! note "Since 2010"

    Since Fermi (2010) global and local memory accesses go through an L2 cache shared by all SMs, and on most architectures also through a per-SM L1 cache that shares storage with shared memory (the split, the "carveout", is configurable). The CGMA argument still holds with "accesses that reach DRAM" in place of "global accesses": caches raise the effective CGMA only for reuse they happen to capture, while shared memory lets the programmer guarantee it. Shared memory is divided into 32 banks; simultaneous accesses by a warp to different addresses in one bank are serialized (bank conflicts, planned for this chapter). The 64 KB constant-memory size is unchanged.

## Limitations

- CGMA counts accesses, not bytes moved: accesses by a warp to scattered addresses waste bandwidth (memory coalescing, planned), so a kernel can be far below its CGMA bound.
- Eq. [[#cgma-bound]] is an upper bound. Latency, instruction overhead (index arithmetic, loop control) and occupancy limits all lower the attainable rate.

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section E (21.6 and 345.6 GFLOPS, the double-precision figure, the tile-size table).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Ch. 5 introduction, p. 77; Secs. 5.1-5.2, pp. 78-82, Fig. 5.2, Table 5.1. The bound in the form of Eqs. [[#cgma-bound]] and [[#cgma-needed]] and the hypothetical-device example were written for this note; the "Beyond the book" box follows NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), consulted 2026-11-27.

Book items referred to in the text (Kirk and Hwu): Sec. 5.1; Sec. 5.1; Sec. 5.2; Table 5.1; Fig. 5.2; Sec. 6.2.
