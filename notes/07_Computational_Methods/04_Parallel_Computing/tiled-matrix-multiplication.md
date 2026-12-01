---
id: tiled-matrix-multiplication
title: Tiled matrix multiplication with shared memory
summary: In the simple matrix kernel every input element is loaded from global memory once by each of the T threads of a T × T block that needs it. Tiling makes the block load each needed T × T tile of M and N into shared memory once, in W/T phases, and lets all its threads reuse it - total global loads fall from 2W³ to 2W³/T and the CGMA ratio rises from 1 to T (345.6 GFLOPS bound on G80 for T = 16, near its peak). Derivation of the counts (2W²⌈W/T⌉ when W is not a multiple of T), the kernel line by line with bounds tests, why it needs two barriers (read-after-write and write-after-read), a 4 × 4 example with numbers, and emulation checks under adversarial schedules.
status: in-progress
kind: algorithm
level: intermediate
tags: [cuda, tiling, shared-memory, matrix-multiplication, gemm, __syncthreads, locality, data-reuse, cgma, blocked-algorithm]
prerequisites: [cuda-memory-types-and-the-cgma-ratio, barrier-synchronization-and-transparent-scalability, cuda-thread-hierarchy-and-indexing]
related: [resource-limits-and-occupancy, warps-and-latency-hiding, cuda-program-structure]
key: tiled-loads
order: 90
date: 2026-11-27
---

## Introduction

Global memory is large and slow; shared memory is small and fast ([[cuda-memory-types-and-the-cgma-ratio]]). Matrix multiplication is the standard example of how to bridge the two, and the same idea underlies blocked algorithms on CPUs, with the cache in the role of shared memory.

**The familiar picture.** The simple matrix kernel, in which each thread reads a full row of $\mathbf M$ and a full column of $\mathbf N$ from global memory ([[cuda-program-structure]]).

**The result.** In that kernel every input element is loaded from global memory once by each of the $T$ threads of a $T\times T$ block that need it. **Tiling** makes the block load each needed $T\times T$ tile of $\mathbf M$ and $\mathbf N$ into shared memory once, in $W/T$ phases, and lets all its threads reuse it. Total global loads fall from $2W^3$ to $2W^3/T$, and the CGMA ratio rises from 1 to $T$: for $T=16$ on the G80, a bound of 345.6 GFLOPS, close to the peak. Each phase needs two barriers, one before the tile is read and one before it is overwritten.

**How this note gets there.** It derives the load counts, including sizes that are not multiples of $T$, goes through the kernel line by line with bounds tests, explains both barriers, works a $4\times4$ example, and checks the kernel by emulation under adversarial schedules.

## Notation

$\mathbf P = \mathbf M\mathbf N$, all $W\times W$, row-major; tiles of side $T$; block $(b_x,b_y)$ computes the output tile with rows $b_yT,\dots,b_yT+T-1$ and columns $b_xT,\dots,b_xT+T-1$; thread $(t_x,t_y)$ computes $P_{\text{row},\text{col}}$ with $\text{row} = b_yT+t_y$, $\text{col} = b_xT+t_x$ ([[cuda-thread-hierarchy-and-indexing]]).

## The redundancy in the simple kernel

In the simple multi-block kernel each thread reads row `row` of $\mathbf M$ and column `col` of $\mathbf N$ from global memory. All $T$ threads of a block with the same $t_y$ read the *same* row of $\mathbf M$; all $T$ threads with the same $t_x$ read the same column of $\mathbf N$. In the $4\times4$, $T=2$ example every one of the 8 elements of $\mathbf M$ and 8 of $\mathbf N$ used by block $(0,0)$ is read exactly twice. If the threads of a block cooperated, each element could be loaded once and the traffic would fall by a factor $T$.

## The tiled algorithm

Split the dot product into $W/T$ **phases**. In phase $m$ ($m = 0,\dots,W/T-1$) the block needs the $T\times T$ tile of $\mathbf M$ in its rows and columns $mT,\dots,mT+T-1$, and the $T\times T$ tile of $\mathbf N$ in rows $mT,\dots,mT+T-1$ and its columns:

$$
P_{\text{row},\text{col}} = \sum_{m=0}^{W/T-1}\;\sum_{k=0}^{T-1} M_{\text{row},\,mT+k}\;N_{mT+k,\,\text{col}} .
\label{phases}
$$

Each phase:

1. **Collaborative load.** Thread $(t_x,t_y)$ loads one element of each tile: `Mds[ty][tx] = M[row][m*T + tx]`, `Nds[ty][tx] = N[m*T + ty][col]`. The $T^2$ threads load the $2T^2$ elements, each exactly once.
2. **Barrier**: wait until the whole tile is in shared memory.
3. **Partial dot product** from shared memory: `Pvalue += Mds[ty][k] * Nds[k][tx]` for $k = 0,\dots,T-1$.
4. **Barrier**: wait until every thread has finished with the tiles before the next phase overwrites them.

The same two shared arrays are reused in every phase: a small fast memory serves most accesses because each phase focuses on a small part of the data (**locality**).

## Counting global loads

**Simple kernel.** $W^2$ threads, each loading $2W$ values:

$$
L_{\text{simple}} = 2W^3 .
$$

**Tiled kernel** ($W$ a multiple of $T$). There are $(W/T)^2$ blocks; each runs $W/T$ phases and loads $2T^2$ values per phase:

$$
L_{\text{tiled}} = \left(\frac WT\right)^2\cdot\frac WT\cdot 2T^2 = \frac{2W^3}{T}.
\label{tiled-loads}
$$

Equivalently: each element of $\mathbf M$ is loaded once by each of the $W/T$ blocks in its block row, and each element of $\mathbf N$ once by each block in its block column, giving $2W^2\cdot W/T$. The reduction factor is exactly $T$.

**Per thread**, each phase costs 2 global loads and $T$ multiply-adds ($2T$ flops), so

$$
\text{CGMA}_{\text{tiled}} = \frac{2T}{2} = T .
$$

**$W$ not a multiple of $T$.** With $G = \lceil W/T\rceil$ blocks per dimension and loads guarded by bounds tests (out-of-range tile elements set to zero, not loaded), every in-range element of $\mathbf M$ is still loaded once per block in its block row: $L = 2W^2\lceil W/T\rceil$. For $W = 37$, $T = 8$: $2\cdot1369\cdot5 = 13\,690$ loads against $2\cdot37^3 = 101\,306$, a reduction of $7.4$ rather than 8.

**Bandwidth bound on G80.** With $T = 16$: $\frac{86.4}{4}\times16 = 345.6$ GFLOPS, close to the 367 GFLOPS peak. Global-memory bandwidth is no longer the main limit for this kernel.

## The kernel

The kernel, with the original line numbers in the comments and bounds tests added (the original assumes $T$ divides $W$):

```cuda
__global__ void MatrixMulTiled(const float* Md, const float* Nd, float* Pd, int Width)
{
    __shared__ float Mds[TILE_WIDTH][TILE_WIDTH];               // 1
    __shared__ float Nds[TILE_WIDTH][TILE_WIDTH];               // 2
    int bx = blockIdx.x,  by = blockIdx.y;                      // 3
    int tx = threadIdx.x, ty = threadIdx.y;                     // 4
    int Row = by * TILE_WIDTH + ty;                             // 5
    int Col = bx * TILE_WIDTH + tx;                             // 6
    float Pvalue = 0;                                           // 7
    for (int m = 0; m < (Width + TILE_WIDTH - 1) / TILE_WIDTH; ++m) {     // 8
        int mCol = m * TILE_WIDTH + tx, nRow = m * TILE_WIDTH + ty;
        Mds[ty][tx] = (Row < Width && mCol < Width) ? Md[Row*Width + mCol] : 0.0f;   // 9
        Nds[ty][tx] = (nRow < Width && Col < Width) ? Nd[nRow*Width + Col] : 0.0f;   // 10
        __syncthreads();                                        // 11  tile complete
        for (int k = 0; k < TILE_WIDTH; ++k)                    // 12
            Pvalue += Mds[ty][k] * Nds[k][tx];                  // 13
        __syncthreads();                                        // 14  tile no longer needed
    }
    if (Row < Width && Col < Width) Pd[Row*Width + Col] = Pvalue;          // 15
}
```

Lines 3-4 copy the built-in indices into registers (automatic scalars). In the original line 9 the load is `Md[Row*Width + (m*TILE_WIDTH + tx)]`, in line 10 `Nd[(m*TILE_WIDTH + ty)*Width + Col]`. Padding with zeros leaves the sum of Eq. [[#phases]] unchanged. The host launch is the same as for the simple kernel: blocks of $T\times T$ threads, $\lceil W/T\rceil^2$ blocks. A complete program with timing and a CPU reference is `Claude outputs/part7_ch4_kernels.cu`.

## Why two barriers

- **Line 11, read after write.** Thread $(t_x,t_y)$ reads `Mds[ty][k]` and `Nds[k][tx]` for all $k$, which other threads wrote. Without the barrier it may read a slot before its owner has written it: a value from the previous phase (or uninitialized memory in phase 0).
- **Line 14, write after read.** A fast thread that loops back would overwrite `Mds[ty][tx]` with the next tile while slower threads are still reading the current one.

Each barrier protects against a different hazard; both are needed.

## Worked example

!!! example "$4\times4$, $T = 2$: block (0,0) in two phases (with numbers)"

    $$
    \mathbf M = \begin{pmatrix}1&2&3&4\\5&6&7&8\\9&10&11&12\\13&14&15&16\end{pmatrix},\qquad
    \mathbf N = \begin{pmatrix}1&0&2&0\\0&1&0&2\\1&1&0&0\\0&0&1&1\end{pmatrix}.
    $$

    Block $(0,0)$ computes rows 0-1, columns 0-1 of $\mathbf P$ with four threads.

    | phase | `Mds` (loaded by the 4 threads) | `Nds` | `Mds Nds` added to `Pvalue` | `Pvalue` after the phase |
    |---|---|---|---|---|
    | 0 | $\begin{pmatrix}1&2\\5&6\end{pmatrix}$ | $\begin{pmatrix}1&0\\0&1\end{pmatrix}$ | $\begin{pmatrix}1&2\\5&6\end{pmatrix}$ | $\begin{pmatrix}1&2\\5&6\end{pmatrix}$ |
    | 1 | $\begin{pmatrix}3&4\\7&8\end{pmatrix}$ | $\begin{pmatrix}1&1\\0&0\end{pmatrix}$ | $\begin{pmatrix}3&3\\7&7\end{pmatrix}$ | $\begin{pmatrix}4&5\\12&13\end{pmatrix}$ |

    The result equals the top-left $2\times2$ block of $\mathbf M\mathbf N$. Each of the 8 values loaded per phase is used by 2 threads; the block made 16 global loads in total, against 32 in the simple kernel.

!!! example "Emulation checks (computed for this note)"

    The simple and tiled kernels were emulated thread by thread in Python, counting every global load, for $(W,T)$ = (4,2), (8,2), (8,4), (16,4), (16,8), (32,16), (20,16), (37,8). All results agree with `M @ N` to $5\times10^{-15}$; the simple kernel always loads $2W^3$ values, the tiled one exactly $2W^2\lceil W/T\rceil$ (for $W = 32$, $T = 16$: 65 536 against 4096).

    One block ($W = 8$, $T = 4$) was then run under 300 random thread schedules that respect only the barriers present. With both barriers every schedule gave $\mathbf M\mathbf N$; with either barrier removed, every one of the 300 schedules gave a wrong result.

## Tile size and resources

- **Threads**: a block has $T^2$ threads, so $T^2$ must not exceed the block-size limit (512 on G80, hence $T\le16$ for powers of two; 1024 today, $T\le32$).
- **Shared memory**: $2T^2\cdot4$ bytes per block, 2 KB for $T = 16$, 8 KB for $T = 32$. Shared memory and registers per SM limit how many blocks are resident; on G80 the thread limit, not shared memory, bound the $T=16$ kernel to 3 blocks per SM ([[resource-limits-and-occupancy]]).
- Larger $T$ raises CGMA but lowers the number of blocks and phases available to hide latency, and the barriers cost more with more threads.

## Limitations

- This kernel is a teaching version. Library GEMMs (cuBLAS, and CPU BLAS) also tile into registers so each thread computes several outputs (a "different form of tiling"), prefetch the next tile while computing on the current one, avoid shared-memory bank conflicts, and on recent GPUs use tensor cores. Use them for real work.
- Tiling needs a computation that splits into independent pieces whose data fit in fast memory; not every kernel does (element-wise matrix addition has no reuse, so shared memory cannot reduce its traffic).

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section C (load counts and results, including the $4\times4$ example) and section D (barriers under adversarial schedules); section H compiles the kernel for `sm_80` and reports 32 registers and 2048 bytes of shared memory per block for $T = 16$.

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Sec. 5.3, pp. 83-90, Figs. 5.3-5.8; Sec. 5.5, p. 92; Exercises 5.1-5.3, p. 93. The load counts for general $W$, the numerical example and the emulations were done for this note.

Book items referred to in the text (Kirk and Hwu): Fig. 5.4; Exercise 5.3; Fig. 5.6; Sec. 6.4.

The kernel is Kirk and Hwu's Fig. 5.7; register tiling is their Ch. 9, and the matrix-addition example is their Exercise 5.1.
