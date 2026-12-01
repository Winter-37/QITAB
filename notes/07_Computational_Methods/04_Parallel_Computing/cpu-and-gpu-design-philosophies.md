---
id: cpu-and-gpu-design-philosophies
title: Latency-oriented CPUs and throughput-oriented GPUs
summary: Why a GPU looks the way it does. A CPU spends its chip area on control logic and caches to make one thread fast (low latency); a GPU spends it on arithmetic units and keeps thousands of threads in flight so that waiting threads are covered by ready ones (high throughput). The memory system follows the same choice - GPU DRAM is built for bandwidth, not latency. The graphics pipeline explains the origin - millions of independent vertices and pixels per frame - and the step from fixed-function stages to a unified, C-programmable processor array (G80, 2006) is what made general GPU computing possible. Numbers of the 2009 hardware, and what has (not) changed since.
status: in-progress
kind: theory
level: introductory
tags: [gpu, cpu, throughput, latency, memory-bandwidth, streaming-multiprocessor, gpu-architecture, gpgpu, cuda, history]
prerequisites: []
related: [amdahls-law-and-parallel-speedup, parallel-programming-models, warps-and-latency-hiding, cuda-memory-types-and-the-cgma-ratio]
order: 10
date: 2026-11-27
---

## Introduction

GPUs now run much of scientific computing, including electronic-structure codes, but they reward a style of programming very different from CPU code. The reason lies in how the two kinds of processor spend their chip area.

**The familiar picture.** A CPU runs one program as fast as possible, and until the early 2000s every new generation made every program faster through a higher clock frequency.

**The result.** Since about 2003, power and heat have stopped clock frequencies from rising, and processors have grown by adding cores instead. A CPU spends its chip area on control logic and caches to make one thread fast: it is built for **low latency**. A GPU spends it on arithmetic units and keeps thousands of threads in flight, so that threads waiting for memory are covered by others that are ready: it is built for **high throughput**. Its memory system makes the same choice, favouring bandwidth over latency. The design comes from graphics, with millions of independent vertices and pixels per frame, and the move from fixed-function stages to a unified, C-programmable processor array (2006) made general-purpose GPU computing possible.

**How this note gets there.** It compares multicore and many-core design, explains the throughput argument and the memory system, traces the history from the graphics pipeline, and notes what has and has not changed since the 2009 hardware of the source.

## Two routes

Since about 2003, clock frequencies have stopped rising: power and heat limit how much work one core can do per second. Processor makers took two routes:

- **Multicore** (CPU): a few large cores, each built to run *one* sequential instruction stream as fast as possible. A 2009 example is a four-core Core i7 with out-of-order, multiple-issue cores and two hardware threads per core.
- **Many-core** (GPU): a large number of small, in-order cores that share control logic, built to maximize the *total* work finished per second over many threads. A 2009 example is the GTX 280 with 240 cores, each sharing its instruction cache and control with seven others.

In 2009 the ratio of peak single-precision throughput was about 10 to 1 in favour of the GPU (about 1 TFLOPS against 100 GFLOPS). These are peak rates the hardware can supply, not speeds an application reaches; most of Part 7, Chapter 4 is about closing that gap.

## Two design philosophies

Let $t_{\text{op}}$ be the time to finish one operation once its inputs are available, and $L$ the latency of a memory access. A processor can respond to $L\gg t_{\text{op}}$ in two ways.

**Reduce the latency seen by one thread (CPU).**

- Large caches keep recently used data close, so most accesses never pay the DRAM latency.
- Out-of-order execution, branch prediction and multiple issue find independent instructions *inside one thread* while it waits.
- None of this logic adds to peak arithmetic; it is spent on making sequential code fast.

**Hide the latency behind other threads (GPU).**

- Keep many threads resident. When one waits for memory, the hardware switches to another that is ready, at no cost ([[warps-and-latency-hiding]]).
- With enough threads, the arithmetic units are always busy even though each individual thread is slow. The control logic per thread can be small, so most of the chip area goes to floating-point units.
- Small caches (and the programmer-managed shared memory) exist to cut DRAM *traffic* when many threads need the same data, not to make one thread fast ([[cuda-memory-types-and-the-cgma-ratio]]).

The consequence: GPUs are numeric engines and will do badly on work that CPUs are designed for, so a real application uses both. Sequential, branchy parts run on the CPU (the **host**); the data-parallel, arithmetic-heavy parts run on the GPU (the **device**). This is the heterogeneous model that CUDA (NVIDIA, 2007) was designed around ([[cuda-program-structure]]).

## Memory bandwidth

Peak arithmetic is useless if operands cannot be delivered. Bandwidth $B$ (bytes per second) and peak rate $F$ (flop per second) set how many operations a program must perform per byte loaded before arithmetic, rather than memory, becomes the limit:

$$
\frac{\text{flop}}{\text{byte}} \gtrsim \frac{F}{B}.
\label{balance}
$$

Graphics memory has run at about ten times the bandwidth of contemporary CPU memory. Figures for 2009 hardware:

| quantity | G80 (GeForce 8800 GTX, 2006) | GT200 |
|---|---|---|
| streaming multiprocessors (SMs) × streaming processors (SPs) | 16 × 8 = 128 | 30 × 8 = 240 |
| DRAM (global memory) bandwidth | 86.4 GB/s | about 150 GB/s |
| peak single precision | "over 500 GFLOPS", 367 GFLOPS | "exceeds 1 TFLOPS" |
| PCIe host link | 4 GB/s each direction, 8 GB/s total | — |
| resident threads | 768 per SM, about 12 000 per chip | 1024 per SM, about 30 000 per chip |

GPU memory has longer latency than CPU memory; the higher bandwidth makes up for it in massively parallel work, because latency is hidden by other threads while bandwidth is not. Two different G80 peak rates are quoted (over 500 GFLOPS counting the extra multiply unit of each SP, 367 GFLOPS in the Chapter 5 performance estimate) and does not reconcile them.

The host link is about ten times slower than device memory. Data should be moved to the GPU once and reused there many times; a kernel whose inputs must cross PCIe every call cannot run faster than the link.

## Architecture in one picture

A CUDA GPU (in words):

- An array of **streaming multiprocessors (SMs)**. Each SM has several **streaming processors (SPs)** (8 per SM on G80 and GT200) that share one instruction unit and control logic, plus special-function units (square root, transcendental functions), a register file and a small fast on-chip memory (shared memory).
- **Global memory**: the off-chip graphics DRAM (up to 4 GB in 2009), visible to all SMs, high bandwidth, long latency.
- The host sends work through the PCIe link; a thread-execution manager distributes blocks of threads to SMs ([[warps-and-latency-hiding]]).

Each SP runs many threads in turn; "a good application typically runs 5000-12,000 threads simultaneously" on G80. The design target is enough parallelism to keep every SM busy.

## Where the design came from

The graphics pipeline explains three features that remain in every GPU: massive multithreading, small caches, and a bandwidth-centric memory interface.

1. **Fixed-function pipelines (1980s to late 1990s).** Vertex transform and lighting, triangle setup, rasterization, pixel shading, raster operations, and the frame-buffer interface were configurable hardware stages, driven through OpenGL or Direct3D. The frame-buffer interface needed very high bandwidth to many memory banks at once; that bandwidth-first memory design survives in GPUs today.
2. **Programmable shaders (2001 onward).** The vertex stage (GeForce 3, DirectX 8) and then the pixel stage (DirectX 9; ATI Radeon 9700 with 24-bit, GeForce FX with 32-bit floating point) became programmable. A frame of about a million triangles and six million pixels, rendered in 1/60 s, gives millions of *independent* shader invocations with no side effects: ideal data parallelism. Rendering also reads memory coherently (neighbouring pixels, all triangles), so it is bandwidth-bound and latency-insensitive.
3. **Unified processor array (GeForce 8800, 2006, DirectX 10).** Vertex, geometry and pixel programs run on one array of identical processors, which balances load between stages. This array is what CUDA exposes.
4. **GPGPU (an intermediate step).** Before CUDA, computing on a GPU meant disguising the problem as graphics: inputs stored as textures, the computation written as a pixel shader, outputs written as pixel colours to predetermined locations. There was no arbitrary write ("scatter"), no user-defined data types, and results passed between steps through the frame buffer.
5. **GPU computing (Tesla architecture, G80).** NVIDIA added load/store instructions with byte addressing, large instruction memory, barrier synchronization and atomic operations, and a C compiler and runtime. The processor array became programmable in C without any graphics API.

Scalability follows from the same design: a program written once runs on chips with any number of SMs, because the work is expressed as many independent blocks of threads ([[barrier-synchronization-and-transparent-scalability]]).

!!! note "What changed after 2010"

    The philosophy is unchanged; the numbers are not. Current GPUs have tens to more than a hundred SMs, up to 2048 resident threads per SM (compute capability 8.0 and 9.0), 64 K 32-bit registers per SM, up to 228 KB of shared memory per SM (9.0), and HBM memory with several TB/s of bandwidth on data-centre parts. Double-precision throughput, described in 2010 as reaching about half that of single precision on then-new GPUs, varies strongly between data-centre and consumer products. Look up a specific device rather than assuming. The resource limits that matter for programming are tabulated in [[resource-limits-and-occupancy]].

## Limitations of the comparison

- Peak-rate ratios say nothing about a particular application: a straightforward port is often limited by DRAM bandwidth to about a 10× speedup ([[amdahls-law-and-parallel-speedup]]).
- A fair comparison runs the CPU code well (vectorized, multithreaded). Some applications run very well on CPUs and gain little.
- The sequential fraction of a program stays on the CPU; it bounds the total gain ([[amdahls-law-and-parallel-speedup]]).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Secs. 1.1-1.2, pp. 2-10, Figs. 1.1-1.3; Ch. 2, Secs. 2.1-2.3, pp. 21-35. Values in the "Beyond the book" box: NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), Sec. 5.1 (compute capabilities table, consulted 2026-11-27). The bandwidth balance (Eq. [[#balance]]) is the standard roofline argument, written here in the book's terms.

Book items referred to in the text (Kirk and Hwu): Sec. 1.1; Secs. 1.1-1.2; Sec. 1.2; Sec. 5.1; Fig. 1.3; Ch. 2.

The 2009 examples, figures and peak rates are from Kirk and Hwu, Ch. 1.
