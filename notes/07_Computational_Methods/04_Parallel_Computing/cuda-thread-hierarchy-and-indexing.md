---
id: cuda-thread-hierarchy-and-indexing
title: The CUDA thread hierarchy and index arithmetic
summary: A kernel launch creates a grid of blocks, each a 1-3 dimensional array of threads; every thread reads its coordinates from blockIdx and threadIdx and the sizes from gridDim and blockDim. The global index i = blockIdx.x·blockDim.x + threadIdx.x is a bijection onto 0..(gridDim.x·blockDim.x - 1); in two dimensions thread (tx, ty) of block (bx, by) owns row by·T + ty and column bx·T + tx of the output. This is how the multi-block matrix product removes the one-block size limit. Ceiling division and a bounds test handle sizes that are not multiples of the block size; the linear thread id inside a block (tx + ty·Bx + tz·Bx·By) is what later defines warps. Worked index tables for small examples, and a corrected size limit.
status: in-progress
kind: theory
level: introductory
tags: [cuda, threadIdx, blockIdx, blockDim, gridDim, dim3, grid, thread-block, indexing, row-major, matrix-multiplication]
prerequisites: [cuda-program-structure]
related: [barrier-synchronization-and-transparent-scalability, warps-and-latency-hiding, tiled-matrix-multiplication, resource-limits-and-occupancy]
key: global-index
order: 50
date: 2026-11-27
---

## Introduction

All threads of a grid execute the same kernel and differ only in their coordinates, which the hardware supplies. A kernel uses them to decide which data each thread reads and writes, and getting this index arithmetic right is most of the work of writing a simple kernel.

**The familiar picture.** Nested loops over the rows and columns of a matrix, with one index per loop.

**The result.** A kernel launch creates a **grid** of **blocks**, each a one- to three-dimensional array of **threads**. Every thread reads its coordinates from `blockIdx` and `threadIdx` and the sizes from `gridDim` and `blockDim`. The global index `blockIdx.x*blockDim.x + threadIdx.x` maps the threads one to one onto the elements. In two dimensions each thread owns one row and one column of the output, which lets a multi-block matrix product handle any size. Ceiling division and a bounds test handle sizes that are not multiples of the block size. The linear thread index inside a block is what later defines warps.

**How this note gets there.** It describes the hierarchy and the built-in variables, derives the index maps in one and two dimensions, extends the matrix product to many blocks, and works index tables for small examples.

## The hierarchy

- **Grid**: all threads created by one kernel launch. A grid is an array of **blocks**; all blocks have the same shape.
- **Block**: an array of **threads** that can cooperate through shared memory and barrier synchronization ([[barrier-synchronization-and-transparent-scalability]]). Threads in different blocks cannot cooperate during a kernel.
- **Built-in variables** (read-only in the kernel), each a struct with fields `x, y, z`:

| variable | meaning | range |
|---|---|---|
| `threadIdx` | coordinates of the thread in its block | `threadIdx.x` in $0,\dots,$ `blockDim.x` $-1$, etc. |
| `blockIdx` | coordinates of the block in the grid | `blockIdx.x` in $0,\dots,$ `gridDim.x` $-1$, etc. |
| `blockDim` | block shape (threads per dimension) | set by the launch |
| `gridDim` | grid shape (blocks per dimension) | set by the launch |

The launch `Kernel<<<dimGrid, dimBlock>>>(...)` takes two `dim3` values (unset fields are 1); scalars may be used for one-dimensional launches: `Kernel<<<128, 32>>>(...)`. The shape is fixed once the kernel starts.

**Limits on G80/GT200**: grids two-dimensional, `gridDim.x`, `gridDim.y` $\le 65\,535$; blocks three-dimensional with at most 512 threads in total, so $(512,1,1)$, $(8,16,2)$ and $(16,16,2)$ are allowed but $(32,32,1)$ is not. Current limits are larger ([[resource-limits-and-occupancy]]).

## One dimension

Let $B$ = `blockDim.x`, $b$ = `blockIdx.x`, $t$ = `threadIdx.x`. The global index

$$
i = b\,B + t ,\qquad 0\le t<B,\; 0\le b<G
\label{global-index}
$$

is a bijection from the pairs $(b,t)$ onto $\{0,\dots,GB-1\}$: it is the mixed-radix number with digits $(b,t)$ and base $B$ for the last digit. Each thread therefore takes a distinct element of an array of length $GB$.

**Arbitrary length.** For an array of length $n$ choose

$$
G = \left\lceil \frac nB\right\rceil = \left\lfloor\frac{n+B-1}{B}\right\rfloor
\label{ceil}
$$

(written `(n + B - 1) / B` in integer C) and guard every access with `if (i < n)`. At most $B-1$ threads of the last block are idle.

## Two dimensions and the multi-block matrix product

Split the $W\times W$ output $\mathbf P$ into square tiles of side $T$ (`TILE_WIDTH`), one block per tile, one thread per element. With `bx, by, tx, ty` for `blockIdx.x/y`, `threadIdx.x/y`, thread $(t_x,t_y)$ of block $(b_x,b_y)$ owns

$$
\text{row} = b_y T + t_y ,\qquad \text{col} = b_x T + t_x ,
\label{rowcol}
$$

so it needs row `row` of $\mathbf M$ and column `col` of $\mathbf N$. With row-major storage, element $(r,c)$ of a $W$-wide matrix is at linear address $rW + c$: the $rW$ term skips the $r$ earlier rows (Fortran stores column-major instead). Note the convention: **x is the column, y is the row.**

The kernel (with a bounds test added so that $W$ need not be a multiple of $T$):

```cuda
__global__ void MatrixMulKernel(const float* Md, const float* Nd, float* Pd, int Width)
{
    int Row = blockIdx.y * TILE_WIDTH + threadIdx.y;
    int Col = blockIdx.x * TILE_WIDTH + threadIdx.x;
    if (Row < Width && Col < Width) {              // bounds test added
        float Pvalue = 0;
        for (int k = 0; k < Width; ++k)
            Pvalue += Md[Row*Width + k] * Nd[k*Width + Col];
        Pd[Row*Width + Col] = Pvalue;
    }
}
// host (with ceiling division)
dim3 dimBlock(TILE_WIDTH, TILE_WIDTH);
dim3 dimGrid((Width + TILE_WIDTH - 1) / TILE_WIDTH, (Width + TILE_WIDTH - 1) / TILE_WIDTH);
MatrixMulKernel<<<dimGrid, dimBlock>>>(Md, Nd, Pd, Width);
```

With $T = 16$ and the G80 grid limit, $W \le 16\times65\,535 = 1\,048\,560$; larger products are split into sub-products.

## Worked example

!!! example "Who computes what: $W = 4$, $T = 2$"

    Four blocks of $2\times2$ threads. Element $P_{r,c}$ (row $r$, column $c$) is computed by thread $(t_x,t_y)$ of block $(b_x,b_y)$ with $b_x = \lfloor c/T\rfloor$, $t_x = c \bmod T$, $b_y = \lfloor r/T\rfloor$, $t_y = r\bmod T$:

    | | col 0 | col 1 | col 2 | col 3 |
    |---|---|---|---|---|
    | row 0 | B(0,0) T(0,0) | B(0,0) T(1,0) | B(1,0) T(0,0) | B(1,0) T(1,0) |
    | row 1 | B(0,0) T(0,1) | B(0,0) T(1,1) | B(1,0) T(0,1) | B(1,0) T(1,1) |
    | row 2 | B(0,1) T(0,0) | B(0,1) T(1,0) | B(1,1) T(0,0) | B(1,1) T(1,0) |
    | row 3 | B(0,1) T(0,1) | B(0,1) T(1,1) | B(1,1) T(0,1) | B(1,1) T(1,1) |

    Two spot checks: thread $(0,0)$ of block $(1,0)$ computes column $1\cdot2+0 = 2$, row 0 (written there as `Pd[2][0]` in (x, y) order); thread $(1,0)$ of block $(0,1)$ computes column 1, row $1\cdot2+0 = 2$, i.e. $P_{1,2}$ in (x, y) labels. In one dimension: with 128 blocks of 32 threads, thread 3 of block 5 has $i = 5\cdot32+3 = 163$, thread 15 of block 102 has $i = 3279$, and the 4096 indices are all distinct.

## Linear thread id in a block

A block's threads are numbered linearly with `x` fastest:

$$
\ell = t_x + t_y B_x + t_z B_x B_y .
\label{linear-id}
$$

Nothing in the language depends on $\ell$, but the hardware groups threads with consecutive $\ell$ into warps of 32 ([[warps-and-latency-hiding]]). Making `threadIdx.x` run along the contiguous (column) index of row-major arrays, as above, is what makes neighbouring threads touch neighbouring addresses.

## A corrected size limit

The one-block kernel is sometimes said to be limited to $16\times16$ for square matrices "because $32\times32$ requires more than 512 threads". A block of at most 512 threads holds a $22\times22$ product ($484\le512$, while $23^2 = 529$). The statement is right for power-of-two sizes only.

!!! note "The grid-stride loop"

    When the data are larger than the grid one wants to launch, each thread can process several elements:

    ```cuda
    for (int i = blockIdx.x*blockDim.x + threadIdx.x; i < n; i += gridDim.x*blockDim.x)
        c[i] = a[i] + b[i];
    ```

    The grid size is then a tuning choice (a few blocks per SM) rather than a function of $n$, and consecutive threads still access consecutive elements in every pass.

## Limitations

- The multi-block kernel is correct but slow: every thread reads $2W$ values from global memory for $2W$ flops ([[cuda-memory-types-and-the-cgma-ratio]]). [[tiled-matrix-multiplication]] fixes that.
- Integer overflow: for very large arrays `blockIdx.x * blockDim.x` exceeds 32-bit `int`; use `size_t` (or `long long`) for the index.

## Checks

`Claude outputs/part7_ch4_parallel_computing.py`, section B (bijection, the spot checks, ceiling division with 1000 elements and 256-thread blocks) and section C (the multi-block kernel emulated thread by thread for $W$ = 4 to 37, including sizes that are not multiples of $T$; results agree with `M @ N` to $10^{-14}$). Section F checks the size-limit slip.

## Source

Kirk and Hwu, *Programming Massively Parallel Processors: A Hands-on Approach* (Morgan Kaufmann, 2010), Sec. 3.3, pp. 42-46, Fig. 3.5; Sec. 3.5, pp. 51-55; Secs. 4.1-4.2, pp. 59-68, Figs. 4.1-4.7. The bounds tests, Eq. [[#linear-id]] and the grid-stride loop are standard practice added for this note.

Book items referred to in the text (Kirk and Hwu): Fig. 4.1; Fig. 4.3; Sec. 3.3; Fig. 3.5; Fig. 4.6; Fig. 4.7; Figs. 4.4, 5.5; Sec. 4.2; Sec. 5.3; Sec. 4.1.

The multi-block kernel (Fig. 4.6), the spot checks, the G80 limits and the size-limit statement corrected here are from Kirk and Hwu, Secs. 4.1-4.2.
