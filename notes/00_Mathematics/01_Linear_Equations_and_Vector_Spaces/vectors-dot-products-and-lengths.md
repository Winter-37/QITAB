---
id: vectors-dot-products-and-lengths
title: Vectors, linear combinations, dot products and lengths
summary: A vector in n dimensions is an ordered list of n numbers. Vectors are added component by component and multiplied by numbers, and every expression c v + d w is a linear combination. The dot product v·w = Σ v_i w_i gives the length ‖v‖ = √(v·v), the test v·w = 0 for perpendicular vectors, and the angle through cos θ = v·w/(‖v‖‖w‖). The Schwarz inequality |v·w| ≤ ‖v‖‖w‖ guarantees that this cosine lies between −1 and 1, and it implies the triangle inequality.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, vectors, linear-combination, dot-product, inner-product, length, norm, unit-vector, angle, orthogonality, schwarz-inequality, triangle-inequality, strang]
prerequisites: []
related: [geometry-of-linear-equations, scalars-and-vectors, dirac-notation, orthogonal-subspaces-and-complements, projections-and-projection-matrices, vector-spaces-and-subspaces]
key: cosine
order: 10
date: 2026-12-07
---

## Introduction

Almost everything in this notebook is eventually written as lists of numbers. A molecular orbital is a list of coefficients, one for each basis function. A geometry of a molecule with $N$ atoms is a list of $3N$ coordinates. A quantum state of a qubit register is a list of $2^n$ complex amplitudes. Linear algebra is the mathematics of such lists, and this note introduces the two operations from which all of it is built: **adding** lists and **multiplying** them by numbers.

**The familiar picture.** In the plane, a vector is an arrow from the origin. The arrow to the point $(3,1)$ means "go 3 to the right and 1 up". Two arrows are added by placing the second at the tip of the first; the arrow is doubled by making it twice as long. Nothing about these rules needs the picture, though: they work on the numbers directly, and so they work equally well for lists of 4, 100 or a million numbers, where no picture is possible.

**The question that forces the rest.** Given some vectors, which other vectors can be made from them by stretching and adding? That question, "which vectors are **linear combinations** of these?", is the question behind every system of linear equations, and the next notes answer it.

**Lengths and angles.** A second ingredient turns lists of numbers into geometry. The **dot product** of two vectors multiplies them component by component and adds the results to a single number. From it come the **length** of a vector (Pythagoras in any number of dimensions), the test for **perpendicular** vectors (dot product zero), and the **angle** between two vectors. One inequality, the **Schwarz inequality**, guarantees that the angle formula always makes sense.

**How this note gets there.** It defines vectors and the two operations, then linear combinations, with pictures in the plane and an example in three dimensions. It then defines the dot product, the length and unit vectors, derives the angle formula from the law of cosines, proves the Schwarz and triangle inequalities, and ends with common mistakes, exercises and a summary.

## Vectors and the two operations

**Definition.** A **vector** with $n$ components is an ordered list of $n$ real numbers, written as a column:

$$
\mathbf v=\begin{bmatrix}v_1\\ v_2\\ \vdots\\ v_n\end{bmatrix}.
$$

The numbers $v_1,\dots,v_n$ are its **components**. The set of all such vectors is called $\mathbb R^n$ ("R-n"): $\mathbb R^2$ is the plane, $\mathbb R^3$ is ordinary space. To save room on the page, a column is often printed lying down, with commas: $\mathbf v=(1,2)$ means the column with entries 1 and 2. A number such as 3 or $-\tfrac12$, when it multiplies a vector, is called a **scalar**.

Order matters: $(1,2)$ and $(2,1)$ are different vectors. Two vectors are equal only if every component agrees.

**Vector addition** adds matching components. **Scalar multiplication** multiplies every component by the same number:

$$
\mathbf v+\mathbf w=\begin{bmatrix}v_1+w_1\\ \vdots\\ v_n+w_n\end{bmatrix},
\qquad
c\,\mathbf v=\begin{bmatrix}c\,v_1\\ \vdots\\ c\,v_n\end{bmatrix}.
$$

Only vectors with the same number of components can be added.

!!! example "By hand: $\mathbf v=(1,2)$ and $\mathbf w=(3,1)$"

    - $\mathbf v+\mathbf w=(1+3,\;2+1)=(4,3)$.
    - $2\mathbf v=(2\cdot1,\;2\cdot2)=(2,4)$.
    - $-\mathbf w=(-3,-1)$, the same arrow as $\mathbf w$ pointing the other way.
    - $\mathbf v-\mathbf w=\mathbf v+(-\mathbf w)=(1-3,\;2-1)=(-2,1)$.
    - $2\mathbf v-\mathbf w=(2-3,\;4-1)=(-1,3)$.

**The zero vector** $\mathbf 0=(0,\dots,0)$ changes nothing when added: $\mathbf v+\mathbf 0=\mathbf v$. And $\mathbf v+(-\mathbf v)=\mathbf 0$.

**The rules these operations obey** follow at once from the same rules for ordinary numbers, applied one component at a time:

| rule | statement |
|---|---|
| order of addition does not matter | $\mathbf v+\mathbf w=\mathbf w+\mathbf v$ |
| grouping does not matter | $(\mathbf u+\mathbf v)+\mathbf w=\mathbf u+(\mathbf v+\mathbf w)$ |
| scalars distribute over vectors | $c(\mathbf v+\mathbf w)=c\mathbf v+c\mathbf w$ |
| vectors distribute over scalars | $(c+d)\mathbf v=c\mathbf v+d\mathbf v$ |
| multiplying twice | $c(d\mathbf v)=(cd)\mathbf v$ |
| one and zero | $1\mathbf v=\mathbf v$, $\;0\mathbf v=\mathbf 0$ |

These are the rules that later define an abstract [[vector-spaces-and-subspaces|vector space]]. Anything that obeys them, including functions and matrices, can be treated with the methods of linear algebra.

**Pictures.** In $\mathbb R^2$ a vector is drawn as an arrow from the origin to the point with those coordinates. Adding $\mathbf w$ to $\mathbf v$ means drawing $\mathbf w$ starting from the tip of $\mathbf v$; the sum runs from the origin to the new tip. The two ways of doing this ($\mathbf v$ then $\mathbf w$, or $\mathbf w$ then $\mathbf v$) trace the two halves of a parallelogram, whose diagonal is $\mathbf v+\mathbf w$. Multiplying by $c>0$ stretches the arrow by the factor $c$; $c<0$ also reverses it.

## Linear combinations

The two operations together make a **linear combination**:

$$
c\,\mathbf v+d\,\mathbf w \qquad(c,\ d\ \text{any numbers}).
\label{combination}
$$

More generally, $c_1\mathbf v_1+c_2\mathbf v_2+\dots+c_k\mathbf v_k$ is a linear combination of $\mathbf v_1,\dots,\mathbf v_k$ with **coefficients** $c_1,\dots,c_k$. Every special case is a combination too: $\mathbf v+\mathbf w$ has $c=d=1$, $\mathbf v-\mathbf w$ has $c=1$, $d=-1$, and $\mathbf 0$ has $c=d=0$.

![Left: 2v + w = (5,5) drawn as two steps. Right: the points c v + d w for whole numbers c and d form a slanted grid; letting c and d take every real value fills the whole plane.](linear-combinations-in-the-plane.png)

**What can be reached?** Take $\mathbf v=(1,2)$ and $\mathbf w=(3,1)$ again. Can every vector of the plane be written as $c\mathbf v+d\mathbf w$? Try $(5,5)$. We need

$$
c\begin{bmatrix}1\\2\end{bmatrix}+d\begin{bmatrix}3\\1\end{bmatrix}=\begin{bmatrix}5\\5\end{bmatrix},
\qquad\text{that is}\qquad
\begin{aligned} c+3d&=5,\\ 2c+d&=5.\end{aligned}
$$

From the second equation $d=5-2c$. Putting this into the first, $c+3(5-2c)=5$, so $15-5c=5$ and $c=2$; then $d=5-4=1$. Check: $2(1,2)+1(3,1)=(2+3,\;4+1)=(5,5)$. The left panel of the figure draws this.

The same steps work for any target $(b_1,b_2)$ (try $(1,7)$: the answer is $c=4$, $d=-1$). The right panel shows why: the combinations with whole-number $c$ and $d$ form a slanted grid, and the in-between values of $c$ and $d$ fill the gaps. Two arrows in the plane that do not lie along one line can reach every point of the plane.

**When the combinations do not fill everything.** If $\mathbf w$ is a multiple of $\mathbf v$, for example $\mathbf v=(1,2)$ and $\mathbf w=(2,4)$, then every $c\mathbf v+d\mathbf w=(c+2d)\mathbf v$ is a multiple of $\mathbf v$. The combinations fill only the line through the origin in the direction of $\mathbf v$, and $(5,5)$ cannot be reached. This is the first appearance of the distinction between the "good" and the "singular" case that runs through the whole subject.

!!! example "In three dimensions: a plane of combinations"

    Let $\mathbf u=(1,0,1)$ and $\mathbf v=(0,1,1)$. A combination is
    $$
    c\,\mathbf u+d\,\mathbf v=(c,\ d,\ c+d).
    $$
    Its third component is always the sum of the first two. So the combinations of $\mathbf u$ and $\mathbf v$ fill a **plane** through the origin inside $\mathbb R^3$, the plane of points whose third coordinate equals the sum of the other two.

    - $(1,1,2)$: here $1+1=2$, so it is in the plane, with $c=1$, $d=1$.
    - $(2,-1,1)$: $2+(-1)=1$, in the plane, with $c=2$, $d=-1$.
    - $(1,1,3)$: $1+1\ne3$, not in the plane. No choice of $c$ and $d$ works: the first two components force $c=d=1$, and then the third is 2, not 3.

    Two vectors in $\mathbb R^3$ (not along one line) give a plane; a third vector that is not in that plane is needed to reach all of $\mathbb R^3$. Counting how many vectors are really needed leads to the ideas of [[linear-independence-basis-and-dimension|independence, basis and dimension]].

## The dot product

**Definition.** The **dot product** (also **inner product** or **scalar product**) of two vectors with $n$ components multiplies matching components and adds:

$$
\mathbf v\cdot\mathbf w=v_1w_1+v_2w_2+\dots+v_nw_n=\sum_{i=1}^{n}v_iw_i .
\label{dot}
$$

The result is a single number, not a vector. The symbol $\sum_{i=1}^{n}$ means "add the following expression for $i=1,2,\dots,n$".

!!! example "By hand"

    - $(1,2)\cdot(3,1)=1\cdot3+2\cdot1=5$.
    - $(1,2,2)\cdot(2,-2,1)=2-4+2=0$.
    - $(1,2,3)\cdot(4,-5,6)=4-10+18=12$.

**Rules.** Directly from the definition:

- $\mathbf v\cdot\mathbf w=\mathbf w\cdot\mathbf v$ (the order does not matter);
- $\mathbf u\cdot(\mathbf v+\mathbf w)=\mathbf u\cdot\mathbf v+\mathbf u\cdot\mathbf w$;
- $(c\mathbf v)\cdot\mathbf w=c\,(\mathbf v\cdot\mathbf w)$;
- $\mathbf v\cdot\mathbf v=v_1^2+\dots+v_n^2\ge0$, and it is zero only for $\mathbf v=\mathbf 0$.

The last rule is what makes lengths possible.

**Matrix notation.** Once matrices are introduced ([[matrix-multiplication-and-matrix-algebra]]), the dot product is written as a row times a column, $\mathbf v^{\mathsf T}\mathbf w$, where the "T" (transpose) turns the column $\mathbf v$ into a row. For complex vectors the first vector must also be complex-conjugated, $\mathbf v^\dagger\mathbf w=\sum_i v_i^*w_i$; that version is the one used in quantum mechanics ([[dirac-notation]]).

## Length and unit vectors

**Length.** In the plane, the arrow to $(v_1,v_2)$ is the hypotenuse of a right triangle with sides $v_1$ and $v_2$, so by Pythagoras its length is $\sqrt{v_1^2+v_2^2}$. In three dimensions, $(v_1,v_2,v_3)$ is the diagonal of a box: first Pythagoras across the floor gives $\sqrt{v_1^2+v_2^2}$, then Pythagoras again with the vertical side $v_3$ gives $\sqrt{v_1^2+v_2^2+v_3^2}$. Repeating this $n-1$ times defines the **length** (or **norm**) in any dimension:

$$
\lVert\mathbf v\rVert=\sqrt{\mathbf v\cdot\mathbf v}=\sqrt{v_1^2+v_2^2+\dots+v_n^2}.
\label{length}
$$

**Unit vectors.** A vector of length 1 is a **unit vector**. Any nonzero vector can be turned into one by dividing by its length: $\mathbf u=\mathbf v/\lVert\mathbf v\rVert$ points the same way as $\mathbf v$ and has length 1. In the plane, every unit vector is $(\cos\theta,\sin\theta)$ for some angle $\theta$, since $\cos^2\theta+\sin^2\theta=1$. The **standard unit vectors** $\mathbf e_1=(1,0,\dots,0)$, $\mathbf e_2=(0,1,0,\dots,0)$, … point along the coordinate axes, and every vector is the combination $\mathbf v=v_1\mathbf e_1+\dots+v_n\mathbf e_n$ of them.

!!! example "By hand"

    $\mathbf v=(1,2,2)$: $\;\mathbf v\cdot\mathbf v=1+4+4=9$, so $\lVert\mathbf v\rVert=3$. The unit vector in its direction is $\mathbf u=(\tfrac13,\tfrac23,\tfrac23)$; check: $\tfrac19+\tfrac49+\tfrac49=1$.

    $\mathbf v=(1,1,1,1)$ in four dimensions has $\lVert\mathbf v\rVert=\sqrt4=2$, even though each component is only 1: length grows with dimension.

## Perpendicular vectors and the angle between two vectors

**Perpendicular vectors.** Two arrows $\mathbf v$ and $\mathbf w$ are perpendicular when the triangle with sides $\mathbf v$, $\mathbf w$ and $\mathbf v-\mathbf w$ has a right angle at the origin, that is, when Pythagoras holds: $\lVert\mathbf v\rVert^2+\lVert\mathbf w\rVert^2=\lVert\mathbf v-\mathbf w\rVert^2$. Expand the right side using the rules of the dot product:

$$
\lVert\mathbf v-\mathbf w\rVert^2=(\mathbf v-\mathbf w)\cdot(\mathbf v-\mathbf w)=\mathbf v\cdot\mathbf v-2\,\mathbf v\cdot\mathbf w+\mathbf w\cdot\mathbf w .
$$

The two sides agree exactly when the middle term vanishes. So:

$$
\mathbf v\ \text{and}\ \mathbf w\ \text{are perpendicular (orthogonal)}\iff \mathbf v\cdot\mathbf w=0 .
\label{orthogonal}
$$

For example $(1,2,2)\cdot(2,-2,1)=0$: these two vectors are perpendicular, although that is hard to see from the numbers. The zero vector is perpendicular to every vector, and it is the only vector perpendicular to itself.

**The angle.** For an angle $\theta$ that is not a right angle, use the **law of cosines** for the same triangle, whose sides have lengths $\lVert\mathbf v\rVert$, $\lVert\mathbf w\rVert$ and $\lVert\mathbf v-\mathbf w\rVert$:

$$
\lVert\mathbf v-\mathbf w\rVert^2=\lVert\mathbf v\rVert^2+\lVert\mathbf w\rVert^2-2\lVert\mathbf v\rVert\lVert\mathbf w\rVert\cos\theta .
$$

Compare with the expansion above: the terms $\mathbf v\cdot\mathbf v$ and $\mathbf w\cdot\mathbf w$ appear on both sides and cancel, leaving $-2\,\mathbf v\cdot\mathbf w=-2\lVert\mathbf v\rVert\lVert\mathbf w\rVert\cos\theta$. Hence, for nonzero vectors,

$$
\cos\theta=\frac{\mathbf v\cdot\mathbf w}{\lVert\mathbf v\rVert\,\lVert\mathbf w\rVert}.
\label{cosine}
$$

The argument used only the plane triangle formed by $\mathbf 0$, $\mathbf v$ and $\mathbf w$, so it holds in any number of dimensions. Equivalently, the cosine is the dot product of the two *unit* vectors $\mathbf v/\lVert\mathbf v\rVert$ and $\mathbf w/\lVert\mathbf w\rVert$.

**What the sign tells.** $\mathbf v\cdot\mathbf w>0$ means $\theta<90^\circ$ (the vectors point roughly the same way); $\mathbf v\cdot\mathbf w<0$ means $\theta>90^\circ$; zero means a right angle. Doubling $\mathbf w$ doubles both the numerator and the denominator, so the angle does not change, as it should.

!!! example "By hand"

    - $(1,0)$ and $(1,1)$: $\cos\theta=\dfrac{1}{1\cdot\sqrt2}$, so $\theta=45^\circ$.
    - $(1,2,2)$ and $(2,1,2)$: the dot product is $2+2+4=8$ and both lengths are 3, so $\cos\theta=8/9\approx0.889$ and $\theta\approx27.3^\circ$.
    - $(1,1)$ and $(-1,2)$: dot product $-1+2=1$, lengths $\sqrt2$ and $\sqrt5$, so $\cos\theta=1/\sqrt{10}$ and $\theta\approx71.6^\circ$.

## The Schwarz and triangle inequalities

Formula [[#cosine]] can only be a cosine if the right side lies between $-1$ and $1$. That is a theorem, not an assumption.

**Schwarz inequality.** For any two vectors in $\mathbb R^n$,

$$
|\mathbf v\cdot\mathbf w|\le\lVert\mathbf v\rVert\,\lVert\mathbf w\rVert ,
\label{schwarz}
$$

with equality only when one vector is a multiple of the other.

**Proof.** If $\mathbf v=\mathbf 0$ both sides are zero. Otherwise, consider the vector $\mathbf w-t\mathbf v$ for a number $t$ to be chosen. Its squared length cannot be negative:

$$
0\le(\mathbf w-t\mathbf v)\cdot(\mathbf w-t\mathbf v)=\mathbf w\cdot\mathbf w-2t\,\mathbf v\cdot\mathbf w+t^2\,\mathbf v\cdot\mathbf v .
$$

This holds for every $t$, so it holds for the $t$ that makes the right side smallest. A quadratic $at^2-2bt+c$ with $a>0$ is smallest at $t=b/a$, here $t=\mathbf v\cdot\mathbf w/\mathbf v\cdot\mathbf v$. Substituting,

$$
0\le\mathbf w\cdot\mathbf w-2\frac{(\mathbf v\cdot\mathbf w)^2}{\mathbf v\cdot\mathbf v}+\frac{(\mathbf v\cdot\mathbf w)^2}{\mathbf v\cdot\mathbf v}
=\mathbf w\cdot\mathbf w-\frac{(\mathbf v\cdot\mathbf w)^2}{\mathbf v\cdot\mathbf v}.
$$

Multiply by $\mathbf v\cdot\mathbf v>0$: $(\mathbf v\cdot\mathbf w)^2\le(\mathbf v\cdot\mathbf v)(\mathbf w\cdot\mathbf w)$, and take square roots. Equality needs $\mathbf w-t\mathbf v=\mathbf 0$ for that $t$, i.e. $\mathbf w$ a multiple of $\mathbf v$. $\square$

The chosen $t\mathbf v$ is the point on the line through $\mathbf v$ that is closest to $\mathbf w$: the **projection** of $\mathbf w$ onto that line, the subject of [[projections-and-projection-matrices]].

**Triangle inequality.** The length of a sum is at most the sum of the lengths:

$$
\lVert\mathbf v+\mathbf w\rVert\le\lVert\mathbf v\rVert+\lVert\mathbf w\rVert .
\label{triangle}
$$

**Proof.** $\lVert\mathbf v+\mathbf w\rVert^2=\mathbf v\cdot\mathbf v+2\,\mathbf v\cdot\mathbf w+\mathbf w\cdot\mathbf w\le\lVert\mathbf v\rVert^2+2\lVert\mathbf v\rVert\lVert\mathbf w\rVert+\lVert\mathbf w\rVert^2=(\lVert\mathbf v\rVert+\lVert\mathbf w\rVert)^2$, using Schwarz for the middle term. Take square roots. $\square$ In the picture: one side of a triangle is never longer than the other two together.

!!! example "Checking both inequalities"

    $\mathbf x=(1,2,3)$, $\mathbf y=(4,-5,6)$.

    - $\mathbf x\cdot\mathbf y=12$; $\;\lVert\mathbf x\rVert=\sqrt{14}\approx3.742$, $\lVert\mathbf y\rVert=\sqrt{77}\approx8.775$, product $\approx32.83$. Indeed $12\le32.83$, and $\cos\theta=12/32.83\approx0.37$.
    - In the proof, the best $t$ is $\mathbf x\cdot\mathbf y/\mathbf x\cdot\mathbf x=12/14=6/7$, and $\lVert\mathbf y-\tfrac67\mathbf x\rVert^2=77-144/14\approx66.71\ge0$.
    - $\mathbf x+\mathbf y=(5,-3,9)$ has length $\sqrt{115}\approx10.72$, less than $\sqrt{14}+\sqrt{77}\approx12.52$.

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Adding vectors of different sizes.** $(1,2)+(1,2,3)$ is not defined.
    - **Thinking the dot product is a vector.** It is one number. The vector-valued "cross product" exists only in three dimensions and is a different operation ([[scalars-and-vectors]]).
    - **Forgetting the square root.** $\mathbf v\cdot\mathbf v$ is the *squared* length; $\lVert(3,4)\rVert=5$, not 25.
    - **$\lVert\mathbf v+\mathbf w\rVert=\lVert\mathbf v\rVert+\lVert\mathbf w\rVert$.** False in general; only $\le$ holds, with equality only when $\mathbf w$ is a nonnegative multiple of $\mathbf v$.
    - **Using the cosine formula with a zero vector.** The angle with $\mathbf 0$ is undefined (division by zero).
    - **Dropping the complex conjugate.** For complex vectors, $\sum_i v_iw_i$ is not an inner product: $(1,i)$ would have "squared length" $1+i^2=0$. Use $\sum_i v_i^*w_i$ ([[dirac-notation]]).

## Where it leads

The column picture of a linear system ([[geometry-of-linear-equations]]) asks which linear combination of given vectors produces a target vector. Dot products reappear in every row of a matrix–vector product ([[matrix-multiplication-and-matrix-algebra]]), in orthogonality of subspaces ([[orthogonal-subspaces-and-complements]]), in projections and least squares, and, with complex conjugation, as the overlap $\langle\phi|\psi\rangle$ of quantum states. In electronic-structure theory the overlap matrix of a basis is a table of such inner products between basis functions.

## Check yourself

1. Compute $3(1,-1,2)-2(0,1,4)$.
2. Write $(4,7)$ as a combination $c(2,1)+d(1,3)$.
3. Is $(3,0,3)$ a combination of $\mathbf u=(1,0,1)$ and $\mathbf v=(0,1,1)$? Is $(0,0,1)$?
4. Find the lengths of $(3,4)$ and $(1,1,1,1)$, and a unit vector in the direction of $(3,4)$.
5. Are $(1,3,-1)$ and $(2,0,2)$ perpendicular? What is the angle between $(1,1,0)$ and $(1,0,1)$?
6. For which vectors does the Schwarz inequality become an equality? Give an example in $\mathbb R^2$ where $\mathbf v\cdot\mathbf w=-\lVert\mathbf v\rVert\lVert\mathbf w\rVert$.

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $(3,-3,6)-(0,2,8)=(3,-5,-2)$.
2. $2c+d=4$ and $c+3d=7$. From the first, $d=4-2c$; then $c+12-6c=7$, so $c=1$ and $d=2$. Check: $(2,1)+(2,6)=(4,7)$.
3. Combinations have the form $(c,d,c+d)$. $(3,0,3)$: $c=3$, $d=0$, $c+d=3$, yes. $(0,0,1)$: $c=d=0$ forces third component 0, not 1, so no.
4. $\lVert(3,4)\rVert=\sqrt{9+16}=5$; $\lVert(1,1,1,1)\rVert=2$; unit vector $(3/5,4/5)$.
5. $(1,3,-1)\cdot(2,0,2)=2+0-2=0$: yes. $(1,1,0)\cdot(1,0,1)=1$, both lengths $\sqrt2$, so $\cos\theta=1/2$ and $\theta=60^\circ$.
6. Equality holds exactly when one vector is a multiple of the other (or one is zero). With $\mathbf v=(1,2)$ and $\mathbf w=(-2,-4)=-2\mathbf v$: $\mathbf v\cdot\mathbf w=-10$ and $\lVert\mathbf v\rVert\lVert\mathbf w\rVert=\sqrt5\cdot\sqrt{20}=10$; the angle is $180^\circ$.

</details>

## Summary

- A vector in $\mathbb R^n$ is an ordered list of $n$ numbers; vectors add component by component and are multiplied by scalars component by component.
- A linear combination is $c_1\mathbf v_1+\dots+c_k\mathbf v_k$. Two vectors not on one line fill a plane of combinations; in $\mathbb R^2$ that plane is everything.
- Dot product: $\mathbf v\cdot\mathbf w=\sum_iv_iw_i$, a number. Length: $\lVert\mathbf v\rVert=\sqrt{\mathbf v\cdot\mathbf v}$.
- Perpendicular means $\mathbf v\cdot\mathbf w=0$; in general $\cos\theta=\mathbf v\cdot\mathbf w/(\lVert\mathbf v\rVert\lVert\mathbf w\rVert)$.
- Schwarz: $|\mathbf v\cdot\mathbf w|\le\lVert\mathbf v\rVert\lVert\mathbf w\rVert$; triangle: $\lVert\mathbf v+\mathbf w\rVert\le\lVert\mathbf v\rVert+\lVert\mathbf w\rVert$.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 1.2, pp. 6-8 (column vectors, vector addition, scalar multiplication, linear combinations); Sec. 3.1, pp. 159-161 (length, orthogonal vectors and the inner product); Sec. 3.2, pp. 172-175 (inner products and cosines, law of cosines, Schwarz inequality).

The explanations and all examples are written for this note. Strang derives the cosine formula both from $\cos(\beta-\alpha)$ in the plane and from the law of cosines; this note uses the law of cosines. The proof of the Schwarz inequality by minimizing $\lVert\mathbf w-t\mathbf v\rVert^2$ is the standard one; Strang obtains it from the projection onto a line, which is the same calculation. Every number in the examples and answers, and the figure, come from `Claude outputs/part0_strang_batch1.py` (section A and "figures").
