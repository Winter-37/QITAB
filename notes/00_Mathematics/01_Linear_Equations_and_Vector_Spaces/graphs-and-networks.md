---
id: graphs-and-networks
title: Graphs, incidence matrices and networks
summary: A directed graph with n nodes and m edges has an m×n incidence matrix A (−1 where an edge starts, +1 where it ends). Its four subspaces are read off the graph. The nullspace holds the constant vectors (rank n − 1 for a connected graph). The column space is fixed by Kirchhoff's voltage law (differences add to zero around loops). The left nullspace is spanned by loop currents (Kirchhoff's current law, Aᵀy = 0, dimension m − n + 1). The row space has a basis from the edges of a spanning tree. Counting dimensions gives Euler's formula nodes − edges + loops = 1. Adding Ohm's law y = −CAx gives the equilibrium equation AᵀCAx = s, with the symmetric matrix AᵀCA (the graph Laplacian when C = I), which is invertible once one node is grounded. For a ring of carbon atoms the graph Laplacian and the Hückel matrix have the same eigenvectors.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, graph, incidence-matrix, kirchhoff, network, graph-laplacian, euler-formula, spanning-tree, four-fundamental-subspaces, huckel, strang]
prerequisites: [four-fundamental-subspaces, inverses-and-transposes]
related: [huckel-molecular-orbital-theory, band-matrices-and-the-second-difference-matrix, orthogonal-subspaces-and-complements, least-squares-and-the-normal-equations, positive-definite-matrices]
key: equilibrium
order: 120
date: 2026-12-07
---

## Introduction

The four fundamental subspaces of [[four-fundamental-subspaces]] were found for a matrix invented for the purpose. This note gives them a meaning. The matrices come from **graphs**: dots (**nodes**) joined by arrows (**edges**). Every entry is $-1$, $0$ or $+1$, the subspaces can be read off a drawing, and each of them turns out to be a physical law of electrical circuits.

**Why it matters.** Graphs are the natural language for anything made of connected pieces: electrical circuits, pipe networks, trusses, and molecules, whose atoms are nodes and whose bonds are edges. The symmetric matrix $\mathbf A^{\mathsf T}\mathbf A$ that appears at the end is the **graph Laplacian**. For a conjugated ring it has the same eigenvectors as the Hückel Hamiltonian ([[huckel-molecular-orbital-theory]]), and the same pattern, "difference matrix, then material constants, then its transpose", returns in mechanics, least squares and finite elements.

**The familiar picture.** In a circuit, only *differences* of voltage matter: raising every node's potential by one volt changes no current. Voltage drops around a closed loop add to zero, and the current flowing into a junction equals the current flowing out. These rules from school physics are statements about the nullspace, the column space and the left nullspace of one matrix.

**How this note gets there.** It builds the incidence matrix of a small graph, reads each of the four subspaces off the graph, derives Euler's formula from the dimensions, adds Ohm's law to reach the equilibrium equation $\mathbf A^{\mathsf T}\mathbf C\mathbf A\mathbf x=\mathbf s$, solves a small network by hand, and ends with the Laplacian–Hückel connection.

## The incidence matrix

**Definition.** A **directed graph** has $n$ nodes and $m$ edges; each edge goes from one node to another. Its **incidence matrix** $\mathbf A$ is $m\times n$: one row per edge, one column per node. If edge $k$ goes from node $j$ to node $l$, then row $k$ has $-1$ in column $j$, $+1$ in column $l$, and zeros elsewhere.

The example used throughout has $n=4$ nodes and $m=5$ edges:

![A directed graph with 4 nodes and 5 edges, drawn without crossings: e1 from node 1 to 2, e2 from 2 down to 3, e3 from 3 to 4, e4 from 1 to 3, e5 from 2 to 4. The right panel marks the two independent loops: loop 1 (edges 1, 2 and 4, clockwise in the left triangle) and loop 2 (edges 2, 3 and 5, anticlockwise in the right triangle).](graph-incidence-example.png)

$$
\mathbf A=\begin{bmatrix}-1&1&0&0\\0&-1&1&0\\0&0&-1&1\\-1&0&1&0\\0&-1&0&1\end{bmatrix}
\begin{matrix}\text{edge 1: }1\to2\\\text{edge 2: }2\to3\\\text{edge 3: }3\to4\\\text{edge 4: }1\to3\\\text{edge 5: }2\to4\end{matrix}
\label{incidence}
$$

Column $j$ describes node $j$: which edges leave it ($-1$) and which arrive ($+1$). The graph can be redrawn from $\mathbf A$ alone. The direction of an arrow is only a sign convention (it says which way a current counts as positive), not a restriction on the flow.

**Potentials and differences.** Think of $\mathbf x=(x_1,x_2,x_3,x_4)$ as **potentials** (voltages) at the nodes. Then

$$
\mathbf A\mathbf x=(x_2-x_1,\ x_3-x_2,\ x_4-x_3,\ x_3-x_1,\ x_4-x_2):
$$

**$\mathbf A$ takes potentials to potential differences along the edges.** It is a "difference matrix", like the first-difference matrices behind $\mathbf K$ in [[band-matrices-and-the-second-difference-matrix]].

## The four subspaces, read off the graph

**Nullspace: constant potentials.** $\mathbf A\mathbf x=\mathbf 0$ means equal potentials at the two ends of every edge. If the graph is **connected** (every node can be reached from every other), all potentials are then equal:

$$
N(\mathbf A)=\{c(1,1,1,1)\},\qquad\dim N(\mathbf A)=1,\qquad r=n-1=3 .
$$

Physically: only differences of potential are determined, so one node may be **grounded** ($x_4=0$). A graph in $p$ separate pieces has $p$ independent constant vectors (one per piece) and rank $n-p$.

**Left nullspace: loop currents.** $\mathbf y=(y_1,\dots,y_5)$ assigns a **current** to each edge (positive along the arrow). The transpose

$$
\mathbf A^{\mathsf T}\mathbf y=\begin{bmatrix}-y_1-y_4\\y_1-y_2-y_5\\y_2+y_4-y_3\\y_3+y_5\end{bmatrix}
$$

gives, at each node, the current arriving minus the current leaving. So $\mathbf A^{\mathsf T}\mathbf y=\mathbf 0$ is **Kirchhoff's current law (KCL)**: at every node, flow in equals flow out. Currents that do not pile up anywhere must circulate around loops. Sending one unit around each triangle of the figure:

$$
\mathbf y_1=(1,1,0,-1,0)\ \ (\text{loop }1\to2\to3\to1),\qquad
\mathbf y_2=(0,1,1,0,-1)\ \ (\text{loop }2\to3\to4\to2).
$$

The $-1$ means the loop runs against that edge's arrow. Both satisfy $\mathbf A^{\mathsf T}\mathbf y=\mathbf 0$; they are independent, and the dimension must be $m-r=5-3=2$, so they are a basis. The big outer loop $1\to2\to4\to3\to1$ is $\mathbf y_1-\mathbf y_2=(1,0,-1,-1,1)$: nothing new.

**Column space: Kirchhoff's voltage law.** Which edge differences $\mathbf b$ can come from potentials, $\mathbf A\mathbf x=\mathbf b$? By [[four-fundamental-subspaces]], exactly those with $\mathbf y\cdot\mathbf b=0$ for every $\mathbf y$ in the left nullspace:

$$
b_1+b_2-b_4=0,\qquad b_2+b_3-b_5=0 .
$$

This is **Kirchhoff's voltage law (KVL)**: potential differences around every loop add to zero. Going $1\to2\to3$ must give the same total rise as going $1\to3$ directly. If measured differences violate it, no set of potentials explains them.

**Row space: spanning trees.** The row space has dimension $r=3$. Which rows are independent? Rows 1, 2, 4 are dependent: row 1 + row 2 = row 4, because edges 1, 2, 4 form a loop. Rows 1, 2, 3 are independent: edges $1\to2\to3\to4$ contain no loop. A set of $n-1$ edges that reaches every node and contains no loop is a **spanning tree**, and

$$
\text{rows of }\mathbf A\text{ are independent}\iff\text{their edges contain no loop.}
$$

Every row has entries adding to zero, so every vector $\mathbf f$ in the row space has $f_1+f_2+f_3+f_4=0$: it is perpendicular to the nullspace vector $(1,1,1,1)$ (another preview of [[orthogonal-subspaces-and-complements]]).

| subspace | dimension | meaning on the graph |
|---|---|---|
| $N(\mathbf A)$ | $1$ | constant potentials (connected graph) |
| $C(\mathbf A)$ | $n-1$ | edge differences obeying KVL |
| $C(\mathbf A^{\mathsf T})$ | $n-1$ | spanned by rows of a spanning tree |
| $N(\mathbf A^{\mathsf T})$ | $m-n+1$ | loop currents (KCL) |

## Euler's formula

The number of independent loops is $\dim N(\mathbf A^{\mathsf T})=m-(n-1)$. Rearranging, for every connected graph:

$$
(\text{nodes})-(\text{edges})+(\text{independent loops})=n-m+(m-n+1)=1 .
\label{euler}
$$

Here: $4-5+2=1$. A ring of 6 nodes with a seventh node joined to all of them (a "wheel") has $7-12+6=1$. This is Euler's formula for graphs, proved by counting dimensions.

## Networks: adding Ohm's law

A graph becomes a **network** when each edge carries a number, here a **conductance** $c_k$ (the inverse of a resistance). Put them in the diagonal matrix $\mathbf C=\operatorname{diag}(c_1,\dots,c_m)$. Three laws then fix everything:

1. **Potential drops.** The drop along edge $k$ (start minus end) is $\mathbf e=-\mathbf A\mathbf x$.
2. **Ohm's law.** The current is conductance times drop: $\mathbf y=\mathbf C\mathbf e=-\mathbf C\mathbf A\mathbf x$.
3. **Current law with sources.** If a current $s_j$ is fed into node $j$ from outside, the edges must carry it away: $\mathbf A^{\mathsf T}\mathbf y+\mathbf s=\mathbf 0$.

Substituting 2 into 3:

$$
\mathbf A^{\mathsf T}\mathbf C\mathbf A\,\mathbf x=\mathbf s .
\label{equilibrium}
$$

This is the **equilibrium equation**: $\mathbf A$ (differences), then $\mathbf C$ (material), then $\mathbf A^{\mathsf T}$ (balance). (Strang also includes batteries in the edges and writes the source term with the opposite sign; the structure is the same.)

**Properties of $\mathbf K=\mathbf A^{\mathsf T}\mathbf C\mathbf A$.**

- It is **symmetric**: $\mathbf K^{\mathsf T}=\mathbf A^{\mathsf T}\mathbf C^{\mathsf T}\mathbf A=\mathbf K$ ([[inverses-and-transposes]]).
- Its rows add to zero and $(1,\dots,1)$ is in its nullspace: the full $n\times n$ matrix is **singular**, because potentials are fixed only up to a constant.
- **Grounding** one node ($x_n=0$) removes its column from $\mathbf A$ and its row and column from $\mathbf K$. The remaining $(n-1)\times(n-1)$ matrix is invertible for a connected graph with positive conductances, with positive pivots. (That $\mathbf A^{\mathsf T}\mathbf C\mathbf A$ is then positive definite is shown in [[positive-definite-matrices]].)
- Its entries are read off the graph: diagonal entry $j$ is the sum of the conductances of the edges touching node $j$; off-diagonal entry $(j,l)$ is $-c_k$ if edge $k$ joins $j$ and $l$, else 0.

!!! example "Solving a small network by hand"

    Take the graph above with conductances $\mathbf c=(1,2,1,1,2)$, ground node 4, and feed one unit of current into node 1 (it leaves the network at the ground). Reading off the graph (node 1 touches edges 1, 4; node 2 touches 1, 2, 5; node 3 touches 2, 3, 4):
    $$
    \mathbf K=\begin{bmatrix}2&-1&-1\\-1&5&-2\\-1&-2&4\end{bmatrix},\qquad
    \mathbf K\begin{bmatrix}x_1\\x_2\\x_3\end{bmatrix}=\begin{bmatrix}1\\0\\0\end{bmatrix}.
    $$
    Elimination gives pivots $2,\ 9/2,\ 19/9$ (so $\det\mathbf K=19$) and the potentials
    $$
    (x_1,x_2,x_3)=\left(\tfrac{16}{19},\ \tfrac{6}{19},\ \tfrac{7}{19}\right),\qquad x_4=0 .
    $$
    Ohm's law then gives the edge currents $c_k\times(\text{start}-\text{end})$:
    $$
    \mathbf y=\left(\tfrac{10}{19},\ -\tfrac{2}{19},\ \tfrac{7}{19},\ \tfrac{9}{19},\ \tfrac{12}{19}\right).
    $$
    Check the current law: out of node 1, $\tfrac{10}{19}+\tfrac{9}{19}=1$; into the ground, $y_3+y_5=\tfrac{7}{19}+\tfrac{12}{19}=1$. The negative $y_2$ means that current flows from node 3 to node 2, against the arrow, because $x_3>x_2$. The potential at the injection node, $x_1=16/19$, is the **effective resistance** between nodes 1 and 4 (in ohms, for conductances in siemens and a current of one ampere).

## The graph Laplacian and Hückel theory

With all conductances equal to 1, $\mathbf K=\mathbf A^{\mathsf T}\mathbf A$. For the example,

$$
\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}2&-1&-1&0\\-1&3&-1&-1\\-1&-1&3&-1\\0&-1&-1&2\end{bmatrix}=\mathbf D-\mathbf M ,
$$

where $\mathbf D$ is the diagonal matrix of **degrees** (number of edges at each node: $2,3,3,2$) and $\mathbf M$ is the **adjacency matrix** ($M_{jl}=1$ if nodes $j$ and $l$ are joined). $\mathbf L=\mathbf D-\mathbf M$ is the **graph Laplacian**; it does not depend on the directions chosen for the edges.

**Connection to Hückel theory.** The Hückel Hamiltonian of a conjugated hydrocarbon is $\mathbf H=\alpha\mathbf I+\beta\mathbf M$, with $\mathbf M$ the adjacency matrix of the carbon skeleton ([[huckel-molecular-orbital-theory]]). In a ring such as benzene every carbon has two neighbours, so $\mathbf D=2\mathbf I$ and

$$
\mathbf L=2\mathbf I-\mathbf M=\frac{(\alpha+2\beta)\mathbf I-\mathbf H}{\beta}\quad\Longrightarrow\quad\text{same eigenvectors as }\mathbf H .
$$

The benzene adjacency matrix has eigenvalues $2,1,1,-1,-1,-2$, giving the Hückel orbital energies $\alpha+2\beta,\ \alpha+\beta\ (\times2),\ \alpha-\beta\ (\times2),\ \alpha-2\beta$; the Laplacian eigenvalues are $2-\lambda$: $0,1,1,3,3,4$. (Eigenvalues are the subject of [[eigenvalues-and-eigenvectors]].) For a chain such as butadiene the end atoms have one neighbour, $\mathbf D\ne2\mathbf I$, and the two matrices differ.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Swapping rows and columns.** The incidence matrix has a row per *edge* and a column per *node*; $\mathbf A^{\mathsf T}$ is node-by-edge.
    - **Expecting $\mathbf A^{\mathsf T}\mathbf C\mathbf A$ to be invertible before grounding.** It always has $(1,\dots,1)$ in its nullspace; remove one node first.
    - **Reading an arrow as the direction of flow.** It only sets the sign convention; a negative current flows against it.
    - **Counting all loops instead of independent ones.** The outer loop of the example is the difference of the two small loops.
    - **Mixing sign conventions for sources.** Here $\mathbf s$ is current fed *in*, giving $\mathbf K\mathbf x=\mathbf s$; with "current drawn out" the sign flips.

## Where it leads

That the row space is perpendicular to the nullspace, and the column space to the left nullspace, is proved in [[orthogonal-subspaces-and-complements]]. When measured differences $\mathbf b$ violate KVL (as in ranking sports teams from game scores), the best compromise is the least-squares solution of $\mathbf A^{\mathsf T}\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b$ ([[least-squares-and-the-normal-equations]]), again with the graph Laplacian. Why $\mathbf A^{\mathsf T}\mathbf C\mathbf A$ has positive pivots is [[positive-definite-matrices]].

## Check yourself

1. A triangle has edges $1\to2$, $2\to3$, $3\to1$. Write its $3\times3$ incidence matrix, and find its nullspace and left nullspace. What does the left-nullspace vector mean physically?
2. For the same triangle, show that every $\mathbf b$ in the column space satisfies $b_1+b_2+b_3=0$, and say what this means for potential differences.
3. Compute $\mathbf A^{\mathsf T}\mathbf A$ for the triangle. Show it is singular, and that removing the last row and column leaves an invertible $2\times2$ matrix.
4. With conductances $c_1,c_2,c_3$ on the triangle's edges, compute $\mathbf A^{\mathsf T}\mathbf C\mathbf A$ and the determinant of its upper-left $2\times2$ block.
5. The complete graph on 4 nodes has an edge between every pair. How many edges, independent loops, and what is the rank of its incidence matrix? Write $\mathbf A^{\mathsf T}\mathbf A$.
6. In the example network, which rows of $\mathbf A$ form a basis of the row space other than rows 1, 2, 3? Give a spanning tree that uses edge 4.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf A=\begin{bmatrix}-1&1&0\\0&-1&1\\1&0&-1\end{bmatrix}$. $N(\mathbf A)$: multiples of $(1,1,1)$. $N(\mathbf A^{\mathsf T})$: multiples of $(1,1,1)$, one unit of current circulating around the triangle (rank 2, $m-r=1$).
2. The three columns of $\mathbf A$ each have entries summing to zero, so every combination does too. Equivalently $(1,1,1)$ is in the left nullspace. The differences around the loop add to zero (KVL).
3. $\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}2&-1&-1\\-1&2&-1\\-1&-1&2\end{bmatrix}$, rows add to zero, determinant 0, $(1,1,1)$ in the nullspace. The block $\begin{bmatrix}2&-1\\-1&2\end{bmatrix}$ has determinant 3.
4. $\mathbf A^{\mathsf T}\mathbf C\mathbf A=\begin{bmatrix}c_1+c_3&-c_1&-c_3\\-c_1&c_1+c_2&-c_2\\-c_3&-c_2&c_2+c_3\end{bmatrix}$; the $2\times2$ block has determinant $c_1c_2+c_1c_3+c_2c_3>0$.
5. $m=6$, rank $3$, independent loops $6-4+1=3$. $\mathbf A^{\mathsf T}\mathbf A=4\mathbf I-\mathbf J$, i.e. 3 on the diagonal and $-1$ everywhere else ($\mathbf J$ is the all-ones matrix).
6. Any three edges with no loop, for example edges 1, 3, 4 ($1\to2$, $3\to4$, $1\to3$) or edges 4, 2, 5. Rows 1, 2, 4 are *not* a basis: they form the loop $1\to2\to3\to1$.

</details>

## Summary

- Incidence matrix: row per edge, $-1$ at its start, $+1$ at its end. $\mathbf A\mathbf x$ = potential differences; $\mathbf A^{\mathsf T}\mathbf y$ = net current into each node.
- Connected graph: $N(\mathbf A)$ = constants, rank $n-1$; left nullspace = loop currents (KCL), dimension $m-n+1$; column space = differences obeying KVL; row space from a spanning tree.
- Euler: nodes − edges + loops = 1.
- Networks: $\mathbf A^{\mathsf T}\mathbf C\mathbf A\mathbf x=\mathbf s$, symmetric, singular until a node is grounded.
- $\mathbf A^{\mathsf T}\mathbf A=\mathbf D-\mathbf M$, the graph Laplacian; for rings it shares eigenvectors with the Hückel matrix.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 2.5, pp. 129-139 (incidence matrices, the four subspaces of a graph, Kirchhoff's laws, spanning trees, Euler's formula, networks and the equilibrium equations with $\mathbf A^{\mathsf T}\mathbf C\mathbf A$, grounding a node); Problems 2.5.1-2.5.5 are the models for exercises 1-4.

The example graph (numbered differently from Strang's Figure 2.6), the network values, the source-sign convention and the graph-Laplacian/Hückel connection are this note's own. All numbers come from `Claude outputs/part0_strang_batch4.py` (section A), which also draws the figure.
