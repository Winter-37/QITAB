---
id: cuda-program-structure
title: Structure of a CUDA program - host, device, kernels and data transfer
summary: A CUDA program is one source file with host code (ordinary C/C++, run on the CPU) and device code (kernels, run by a grid of GPU threads); nvcc splits and compiles the two. Host and device have separate memories, so the host allocates device global memory (cudaMalloc), copies inputs in (cudaMemcpy), launches the kernel with an execution configuration <<<grid, block>>>, copies results back and frees memory - the "stub function" pattern. The __global__, __device__ and __host__ qualifiers say where a function runs and who may call it. The first matrix-multiplication kernel replaces the two outer loops of the CPU triple loop by a grid of threads. A complete, error-checked vector-add program, and what has changed since 2010 (synchronization semantics, error checking, unified memory).
status: in-progress
kind: implementation
level: introductory
tags: [cuda, kernel, host, device, cudaMalloc, cudaMemcpy, nvcc, stub-function, execution-configuration, function-qualifiers, error-checking]
prerequisites: [parallel-programming-models]
related: [cuda-thread-hierarchy-and-indexing, cuda-memory-types-and-the-cgma-ratio, cpu-and-gpu-design-philosophies]
order: 40
date: 2026-11-27
---

## Introduction

A CUDA program has to manage two processors with separate memories. The structure of every CUDA program follows from that separation.

**The familiar picture.** A C program with a triple loop for a matrix product, compiled and run on one CPU.

**The result.** A CUDA source file holds **host code**, ordinary C/C++ run on the CPU, and **device code**: **kernels** run by a grid of GPU threads. The compiler driver `nvcc` splits and compiles the two. Because the memories are separate, the host allocates device memory (`cudaMalloc`), copies the inputs in (`cudaMemcpy`), launches the kernel with an execution configuration `<<<grid, block>>>`, copies the results back and frees the memory. The qualifiers `__global__`, `__device__` and `__host__` say where a function runs and who may call it. The first matrix-multiplication kernel replaces the two outer loops of the CPU code by a grid of threads.

**How this note gets there.** It describes the host–device model and the qualifiers, builds the memory-management pattern step by step, writes the first matrix kernel, gives a complete error-checked vector-add program, and notes what has changed in CUDA since the source was written.

## Host and device

To a CUDA programmer the computer is a **host** (the CPU and its memory) and one or more **devices** (GPUs, each with its own DRAM). A program alternates between phases ():

- phases with little or no data parallelism run as ordinary host code;
- data-parallel phases run as **kernels** on the device. Launching a kernel creates a **grid** of threads that all execute the kernel function; when every thread has finished, the grid terminates and control (logically) returns to the host.

Host and device code live in one source file (`.cu`). The NVIDIA compiler driver `nvcc` separates them: host code goes to the system C/C++ compiler, device code is compiled by `nvcc` for the GPU.

CUDA threads are cheap. Creating and scheduling one takes a few cycles in hardware, against thousands of cycles for an operating-system thread on a CPU, so a kernel may launch $10^6$ threads, one per output element.

## Function qualifiers

| declaration | runs on | callable from |
|---|---|---|
| `__global__ void KernelFunc()` | device | host (a kernel launch) |
| `__device__ float DeviceFunc()` | device | device (kernels and device functions) |
| `__host__ float HostFunc()` | host | host |

A function with no qualifier is a host function, so existing C code compiles unchanged. `__host__ __device__` together make the compiler build two versions, one for each side; this suits small helper functions used in both places. A kernel returns `void`; results are written to device memory.

## Device memory and data transfer

Host and device memories are separate address spaces. A pointer to device memory must not be dereferenced on the host, and vice versa. The runtime API ():

| call | effect |
|---|---|
| `cudaMalloc((void**)&Md, size)` | allocate `size` bytes of device **global memory**; write the address into the pointer `Md` |
| `cudaFree(Md)` | release it |
| `cudaMemcpy(dst, src, bytes, kind)` | copy; `kind` is `cudaMemcpyHostToDevice`, `cudaMemcpyDeviceToHost`, `cudaMemcpyDeviceToDevice` or `cudaMemcpyHostToHost` |

`cudaMalloc` takes the *address* of the pointer, unlike `malloc`, so that its return value is free to carry an error code (`cudaError_t`), as for every runtime call. A common convention names device pointers with a trailing `d` (`Md`, `Nd`, `Pd`); the convention is worth keeping.

The **stub function** pattern (): a host function with the same interface as the CPU routine that hides the device from its caller.

1. Allocate device copies of inputs and outputs, copy the inputs in.
2. Launch the kernel.
3. Copy the outputs back, free device memory.

## From a loop nest to a kernel

The CPU matrix product, with row-major storage, element $(r,c)$ of a $W\times W$ matrix at `M[r*W + c]` ([[cuda-thread-hierarchy-and-indexing]]):

```c
for (int i = 0; i < Width; ++i)          // row of P
  for (int j = 0; j < Width; ++j) {      // column of P
    float sum = 0;
    for (int k = 0; k < Width; ++k)
      sum += M[i*Width + k] * N[k*Width + j];
    P[i*Width + j] = sum;
  }
```

The first kernel keeps only the innermost loop. The two outer loops become the grid: each thread computes one element, picked by its built-in coordinates `threadIdx.x` (column) and `threadIdx.y` (row):

```cuda
__global__ void MatrixMulKernel(float* Md, float* Nd, float* Pd, int Width)
{
    int tx = threadIdx.x;                 // column of Pd
    int ty = threadIdx.y;                 // row of Pd
    float Pvalue = 0;                     // automatic scalar -> a register
    for (int k = 0; k < Width; ++k)
        Pvalue += Md[ty*Width + k] * Nd[k*Width + tx];
    Pd[ty*Width + tx] = Pvalue;
}
```

and the host launches it with an **execution configuration** between `<<<` and `>>>`:

```cuda
dim3 dimBlock(Width, Width);              // threads per block (x, y, z = 1)
dim3 dimGrid(1, 1);                       // blocks per grid
MatrixMulKernel<<<dimGrid, dimBlock>>>(Md, Nd, Pd, Width);
```

Because the kernel ignores `blockIdx`, it works only with one block, so $W^2$ is limited by the maximum block size (512 threads in 2010, 1024 today). Removing that limit is the subject of [[cuda-thread-hierarchy-and-indexing]].

Inside a kernel, `gridDim` and `blockDim` hold the launch dimensions; they are not the host variables `dimGrid`, `dimBlock` that set them (footnote 5).

## A complete program

!!! example "Vector addition with error checking (compiles with `nvcc -O3 vadd.cu -o vadd`)"

    ```cuda
    #include <cstdio>
    #include <cstdlib>
    #include <cuda_runtime.h>

    #define CUDA_CHECK(call) do { cudaError_t e = (call); if (e != cudaSuccess) { \
        fprintf(stderr, "%s:%d %s\n", __FILE__, __LINE__, cudaGetErrorString(e)); exit(1); } } while (0)

    __global__ void vecAdd(const float* a, const float* b, float* c, int n) {
        int i = blockIdx.x * blockDim.x + threadIdx.x;   // global index
        if (i < n) c[i] = a[i] + b[i];                   // guard the partial last block
    }

    int main() {
        const int n = 1000;  size_t bytes = n * sizeof(float);
        float *a = (float*)malloc(bytes), *b = (float*)malloc(bytes), *c = (float*)malloc(bytes);
        for (int i = 0; i < n; ++i) { a[i] = i; b[i] = 2.0f * i; }

        float *ad, *bd, *cd;
        CUDA_CHECK(cudaMalloc((void**)&ad, bytes));
        CUDA_CHECK(cudaMalloc((void**)&bd, bytes));
        CUDA_CHECK(cudaMalloc((void**)&cd, bytes));
        CUDA_CHECK(cudaMemcpy(ad, a, bytes, cudaMemcpyHostToDevice));
        CUDA_CHECK(cudaMemcpy(bd, b, bytes, cudaMemcpyHostToDevice));

        int threads = 256, blocks = (n + threads - 1) / threads;   // 4 blocks, 1024 threads
        vecAdd<<<blocks, threads>>>(ad, bd, cd, n);
        CUDA_CHECK(cudaGetLastError());          // launch errors (bad configuration)
        CUDA_CHECK(cudaDeviceSynchronize());     // errors during execution

        CUDA_CHECK(cudaMemcpy(c, cd, bytes, cudaMemcpyDeviceToHost));
        printf("c[999] = %g (expect 2997)\n", c[999]);
        cudaFree(ad); cudaFree(bd); cudaFree(cd); free(a); free(b); free(c);
        return 0;
    }
    ```

    With $n = 1000$ and 256 threads per block, $\lceil1000/256\rceil = 4$ blocks launch 1024 threads; the test `i < n` leaves the last 24 idle. The matrix-multiplication versions of this program, with timing and a CPU reference, are in `Claude outputs/part7_ch4_kernels.cu`.

!!! warning "What the 2010 description gets wrong or leaves out"

    - **Asynchrony.** A kernel launch returns to the host immediately; the kernel runs later. `cudaMemcpy` is *not* asynchronous with respect to the host, despite older descriptions: it waits for earlier work in the default stream, and a device-to-host copy returns only when the data are in host memory. Overlap of copies and kernels needs `cudaMemcpyAsync`, page-locked host memory (`cudaMallocHost`) and streams.
    - **Errors.** A launch returns no status. Check `cudaGetLastError()` after the launch and the status of the next synchronizing call; otherwise a failed kernel shows up later as a wrong result or an unrelated error.
    - **Limits that moved.** Blocks hold up to 1024 threads (not 512) and grids are three-dimensional with `gridDim.x` up to $2^{31}-1$ ([[resource-limits-and-occupancy]]). Device functions may be recursive and called through pointers on all current GPUs. Device emulation mode no longer exists; use `compute-sanitizer` and `cuda-gdb` instead.
    - **Unified memory.** `cudaMallocManaged` gives one pointer valid on host and device, with pages migrated on demand. It simplifies first versions; explicit copies remain the way to control transfer cost.
    - **Peer copies.** `cudaMemcpy` between two GPUs, once described as impossible, works with unified virtual addressing (`cudaMemcpyPeer` or `cudaMemcpyDefault`).

## Limitations

- The one-block kernel above is a teaching step only: one block runs on one SM, so a single block can never use the whole GPU.
- Every `cudaMemcpy` crosses PCIe, about ten times slower than device memory ([[cpu-and-gpu-design-philosophies]]). Keep data on the device across kernels.

## Checks

The kernels of this chapter compile for `sm_80` and `sm_90` (clang 18 CUDA front end to PTX, then `ptxas` 12.9), and the host code passes a syntax check: `Claude outputs/part7_ch4_parallel_computing.py`, section H. They were not run on a GPU for this note; their results were checked by emulating every thread in Python (section C).

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Secs. 3.2-3.6, pp. 41-57, Figs. 3.2-3.14. The "Beyond the book" box: NVIDIA, *CUDA Programming Guide* (NVIDIA, 2026), runtime API synchronization behaviour and Sec. 5.1 (consulted 2026-11-27); the vector-add program was written for this note.

Book items referred to in the text (Kirk and Hwu): Sec. 3.2; Fig. 3.2; Sec. 3.4; Figs. 3.8-3.9; Sec. 3.4; Fig. 3.10; Fig. 3.4; Fig. 3.11; Fig. 3.14; Sec. 3.6.

The first kernel (Fig. 3.11), the qualifier table (Fig. 3.12), the pointer naming and the asynchronous-transfer statement (Fig. 3.9) are Kirk and Hwu's.
