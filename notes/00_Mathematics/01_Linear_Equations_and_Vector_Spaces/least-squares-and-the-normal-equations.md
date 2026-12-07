---
id: least-squares-and-the-normal-equations
title: Least squares and the normal equations
summary: When Ax = b has more equations than unknowns and no exact solution, the least-squares solution x̂ minimises ‖b − Ax‖². Calculus (setting derivatives to zero) and geometry (projecting b onto the column space) give the same normal equations AᵀAx̂ = Aᵀb, and the residual e = b − Ax̂ is perpendicular to every column. A line C + Dt fitted to four points is worked by hand. Fitting a constant gives the mean, and a parabola or any model linear in its parameters works the same way. Weighted least squares solves AᵀWᵀWAx̂ = AᵀWᵀWb. In practice QR is used instead of forming AᵀA, because AᵀA squares the conditioning. A potential-energy curve fitted with a parabola shows how the choice of model biases a fitted force constant.
status: in-progress
kind: theory
level: introductory
tags: [basics, linear-algebra, least-squares, normal-equations, curve-fitting, linear-regression, residual, weighted-least-squares, overdetermined-system, potential-energy-surface, force-constant, strang]
prerequisites: [projections-and-projection-matrices, orthogonal-subspaces-and-complements]
related: [gram-schmidt-and-qr-factorization, pseudoinverse-and-the-svd-subspaces, graphs-and-networks, density-fitting-and-cholesky-decomposition, diis-extrapolation, analytic-gradients-and-force-constants, richardson-extrapolation]
key: normal-equations
order: 190
date: 2026-12-07
---

## Introduction

Measurements never fit a model exactly. Five points that "should" lie on a straight line do not; ten energies that "should" follow a parabola near a minimum scatter around it. The equations for the model's parameters then have more equations than unknowns and **no solution**. Elimination reaches $0=c$ with $c\ne0$ and stops. Yet there is an obvious best compromise: the parameters that make the total squared misfit as small as possible. That is **least squares**, the most used method of data fitting in science.

**Why it matters in chemistry.** Force constants and equilibrium geometries from computed energies, extrapolations of energies to the complete-basis-set limit, calibration lines in spectroscopy, the coefficients of DIIS convergence acceleration, and density fitting of two-electron integrals are all least-squares problems.

**The familiar picture.** With a ruler laid over a scatter plot, one moves it until the points sit "evenly" above and below. Least squares makes this precise: minimise the sum of the squared vertical distances. The answer turns out to be the projection of the data onto the column space, from [[projections-and-projection-matrices]].

**How this note gets there.** It starts with one unknown, fits a line to four points by calculus and by geometry, shows that both routes give the normal equations, extends to parabolas, general models and weights, explains why codes use QR instead of the normal equations, and ends with a fitted potential-energy curve.

## One unknown

The three equations $2x=1$, $3x=2$, $4x=2$ disagree. With $\mathbf a=(2,3,4)$ and $\mathbf b=(1,2,2)$, the best $x$ minimises $E(x)=\|\mathbf a x-\mathbf b\|^2=(2x-1)^2+(3x-2)^2+(4x-2)^2$. Setting $dE/dx=2\,\mathbf a^{\mathsf T}(\mathbf a x-\mathbf b)=0$:

$$
\hat x=\frac{\mathbf a^{\mathsf T}\mathbf b}{\mathbf a^{\mathsf T}\mathbf a}=\frac{2+6+8}{4+9+16}=\frac{16}{29}.
$$

This is exactly the projection coefficient of $\mathbf b$ onto the line through $\mathbf a$ ([[projections-and-projection-matrices]]). For equal coefficients, $x=b_1,\dots,x=b_m$, the least-squares answer is the **mean** $\frac1m\sum b_i$.

## Fitting a straight line

Data: at $t=0,1,2,3$ the measurements are $b=1,2,2,4$. A line $b=C+Dt$ through all four would need

$$
\begin{bmatrix}1&0\\1&1\\1&2\\1&3\end{bmatrix}\begin{bmatrix}C\\D\end{bmatrix}=\begin{bmatrix}1\\2\\2\\4\end{bmatrix},
\qquad\mathbf A\mathbf x=\mathbf b ,
$$

four equations, two unknowns, no solution (the points are not collinear).

**Route 1: calculus.** Minimise $E(C,D)=\sum_i(C+Dt_i-b_i)^2=\|\mathbf A\mathbf x-\mathbf b\|^2$:

$$
\frac{\partial E}{\partial C}=8C+12D-18=0,\qquad\frac{\partial E}{\partial D}=12C+28D-36=0 .
$$

**Route 2: geometry.** $\mathbf A\mathbf x$ ranges over the column space, a plane in $\mathbb R^4$. The closest point to $\mathbf b$ is its projection $\mathbf p=\mathbf A\hat{\mathbf x}$, and the error $\mathbf e=\mathbf b-\mathbf A\hat{\mathbf x}$ is perpendicular to both columns: $\mathbf A^{\mathsf T}(\mathbf b-\mathbf A\hat{\mathbf x})=\mathbf 0$.

Both routes give the **normal equations**:

$$
\mathbf A^{\mathsf T}\mathbf A\,\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b .
\label{normal-equations}
$$

(Route 1's equations are twice these.) Here

$$
\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}4&6\\6&14\end{bmatrix}=\begin{bmatrix}m&\sum t_i\\\sum t_i&\sum t_i^2\end{bmatrix},\qquad
\mathbf A^{\mathsf T}\mathbf b=\begin{bmatrix}9\\18\end{bmatrix}=\begin{bmatrix}\sum b_i\\\sum t_ib_i\end{bmatrix},
$$

so $4C+6D=9$, $6C+14D=18$, giving $\hat C=\hat D=\tfrac{9}{10}$. The best line is $b=0.9+0.9t$.

![Least-squares line through four data points (t, b) = (0, 1), (1, 2), (2, 2), (3, 4). The best line is 0.9 + 0.9 t; vertical orange segments show the errors +0.1, +0.2, −0.7, +0.4, whose squares add to 0.70.](least-squares-line-fit.png)

**Reading the answer.**

- Projection $\mathbf p=(0.9,1.8,2.7,3.6)$ and errors $\mathbf e=\mathbf b-\mathbf p=(0.1,0.2,-0.7,0.4)$.
- $\mathbf e\perp$ column 1: $\sum e_i=0$ (the errors balance). $\mathbf e\perp$ column 2: $\sum t_ie_i=0$.
- Minimum $\|\mathbf e\|^2=0.01+0.04+0.49+0.16=0.70$; any other line does worse (for instance $C=D=1$ gives 1).
- The first normal equation divided by $m$ says $\hat C+\hat D\bar t=\bar b$: **the best line passes through the centre of the data** $(\bar t,\bar b)=(1.5,2.25)$.

**Why it works.** By [[orthogonal-subspaces-and-complements]], $\mathbf b$ splits into a part in $C(\mathbf A)$ and a part in $N(\mathbf A^{\mathsf T})$. The first part, $\mathbf p$, can be reached exactly. The second, $\mathbf e$, cannot be reduced by any choice of $\mathbf x$. For any $\mathbf x$, Pythagoras gives $\|\mathbf A\mathbf x-\mathbf b\|^2=\|\mathbf A\mathbf x-\mathbf p\|^2+\|\mathbf e\|^2$, smallest when $\mathbf A\mathbf x=\mathbf p$. The normal equations have a unique solution when the columns of $\mathbf A$ are independent, since then $\mathbf A^{\mathsf T}\mathbf A$ is invertible.

## More general models

**Parabolas.** Fitting $b=C+Dt+Et^2$ to the same data adds a column $(t_i^2)$ to $\mathbf A$. The normal equations ($3\times3$) give $(\hat C,\hat D,\hat E)=(\tfrac{23}{20},\tfrac3{20},\tfrac14)$ and $\|\mathbf e\|^2=\tfrac9{20}=0.45$, below 0.70: a larger column space can only bring $\mathbf p$ closer to $\mathbf b$. (With four parameters and four points the error would be zero, and the fit meaningless.)

**Any model linear in its parameters.** $b\approx x_1f_1(t)+\dots+x_nf_n(t)$ for fixed functions $f_j$ (powers, exponentials, sines) gives $A_{ij}=f_j(t_i)$ and the same normal equations. "Linear" refers to the unknowns $x_j$, not to $t$. Models such as $b=Ce^{-kt}$ with unknown $k$ are nonlinear and need iteration (or a change of variables, $\ln b=\ln C-kt$, which changes the weighting of the errors).

**Weighted least squares.** If some measurements are more reliable, weight them: minimise $\|\mathbf W(\mathbf A\mathbf x-\mathbf b)\|^2$ with a diagonal $\mathbf W$. The normal equations become

$$
\mathbf A^{\mathsf T}\mathbf W^{\mathsf T}\mathbf W\mathbf A\,\hat{\mathbf x}_W=\mathbf A^{\mathsf T}\mathbf W^{\mathsf T}\mathbf W\mathbf b .
$$

Giving the last point weight $w_4=2$ (its squared error counts four times) moves the line to $(\hat C,\hat D)=(\tfrac{51}{62},\tfrac{63}{62})\approx(0.823,1.016)$: it tilts toward $(3,4)$. In statistics the best weights are $w_i=1/\sigma_i$, the inverse standard deviations of the measurement errors.

## Solving in practice: why not $\mathbf A^{\mathsf T}\mathbf A$

The normal equations are the clearest derivation, but forming $\mathbf A^{\mathsf T}\mathbf A$ squares the condition number of the problem, so nearly dependent columns lose twice as many digits as they need to. Codes instead factor $\mathbf A=\mathbf Q\mathbf R$ (orthonormal $\mathbf Q$, triangular $\mathbf R$, [[gram-schmidt-and-qr-factorization]]); then $\mathbf A^{\mathsf T}\mathbf A=\mathbf R^{\mathsf T}\mathbf R$ and the normal equations reduce to

$$
\mathbf R\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b .
$$

For the line fit, $\mathbf R=\begin{bmatrix}2&3\\0&\sqrt5\end{bmatrix}$ and $\mathbf Q^{\mathsf T}\mathbf b=(\tfrac92,\tfrac{9\sqrt5}{10})$, so back substitution gives $\hat D=\tfrac9{10}$ and then $\hat C=(\tfrac92-3\cdot\tfrac9{10})/2=\tfrac9{10}$, as before. When the columns are dependent, $\hat{\mathbf x}$ is not unique; the shortest one is given by the pseudoinverse ([[pseudoinverse-and-the-svd-subspaces]]).

## Application: a force constant from a fitted curve

Near a minimum, $E(r)\approx E_0+\tfrac12k(r-r_e)^2$, and the force constant $k$ is twice the quadratic coefficient. To show what can go wrong, take **model data** from a Morse curve $E=D_e\bigl(1-e^{-a(r-r_e)}\bigr)^2$ with H₂-like parameters $D_e=0.1745\,E_h$, $a=1.026\,a_0^{-1}$, $r_e=1.401\,a_0$ (exact $k=2D_ea^2=0.3674\,E_h/a_0^2$). Fit $c_0+c_1x+c_2x^2$, $x=r-r_e$, to five equally spaced points $r_e+jh$, $j=-2,\dots,2$:

| step $h$ ($a_0$) | fitted $k=2c_2$ ($E_h/a_0^2$) | error |
|---|---|---|
| 0.05 | 0.3699 | +0.7 % |
| 0.10 | 0.3774 | +2.7 % |
| 0.20 | 0.4084 | +11 % |

The data are exact, yet the fit is biased: the curve is not a parabola, and the cubic part leaks into the fitted coefficients (at $h=0.1$ the fitted minimum is also shifted by $0.017\,a_0$). Least squares gives the best parabola, not the true curvature. The cure is points closer to the minimum, or a model with a cubic term. Real fits also contain noise, which favours *wider* spacing, and the two effects must be balanced. Analytic second derivatives avoid fitting altogether ([[analytic-gradients-and-force-constants]]).

## Common mistakes

!!! warning "Mistakes to avoid"

    - **Solving $\mathbf A\mathbf x=\mathbf b$ by "deleting extra equations".** Keeping only two of four data points ignores the rest; least squares uses all of them.
    - **Writing $\hat{\mathbf x}=\mathbf A^{-1}\mathbf b$.** A rectangular $\mathbf A$ has no inverse; solve $\mathbf A^{\mathsf T}\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b$.
    - **Minimising perpendicular distances.** Standard least squares minimises vertical errors in $b$; perpendicular-distance fitting is a different problem.
    - **Equating a smaller residual with a better model.** More parameters always reduce $\|\mathbf e\|$; with as many parameters as points, $\mathbf e=\mathbf 0$ and nothing is learned.
    - **Trusting fitted derivatives of the wrong model.** As the Morse example shows, the fitted curvature depends on the range of the data.

## Where it leads

Orthonormal columns make least squares trivial, and Gram–Schmidt makes them ([[gram-schmidt-and-qr-factorization]]). Rank-deficient problems and the minimum-norm solution are [[pseudoinverse-and-the-svd-subspaces]]. Extrapolation from a sequence of approximations is [[richardson-extrapolation]]; DIIS chooses its extrapolation coefficients by a constrained least-squares problem ([[diis-extrapolation]]); density fitting is least squares in the Coulomb metric ([[density-fitting-and-cholesky-decomposition]]).

## Check yourself

1. Fit $b=C+Dt$ to $(t,b)=(-1,1)$, $(0,1)$, $(1,4)$. Find $\mathbf e$ and check that it is perpendicular to both columns.
2. Fit a line through the origin, $b=Dt$, to $(1,1)$, $(2,3)$, $(3,4)$.
3. Show that the best horizontal line $b=C$ through $m$ points is the mean of the $b_i$.
4. Why can the minimum squared error of the parabola fit never exceed that of the line fit for the same data?
5. In the four-point example, check that the best line passes through $(\bar t,\bar b)$.
6. In weighted least squares, what happens to the line as the weight on one point grows without bound?

<details class="answers" markdown="1">
<summary>Answers</summary>

1. $\mathbf A^{\mathsf T}\mathbf A=\begin{bmatrix}3&0\\0&2\end{bmatrix}$ (the times are centred, so the matrix is diagonal), $\mathbf A^{\mathsf T}\mathbf b=(6,3)$, $\hat C=2$, $\hat D=\tfrac32$. $\mathbf e=(1,1,4)-(\tfrac12,2,\tfrac72)=(\tfrac12,-1,\tfrac12)$: its sum is 0 and $-\tfrac12+0+\tfrac12=0$.
2. $\hat D=\frac{\sum t_ib_i}{\sum t_i^2}=\frac{1+6+12}{1+4+9}=\frac{19}{14}$.
3. $\mathbf A$ is a column of ones: $m\hat C=\sum b_i$.
4. Every line is a parabola with $E=0$: the line's column space is inside the parabola's, so the parabola's projection is at least as close to $\mathbf b$.
5. $\bar t=1.5$, $\bar b=2.25$, and $0.9+0.9\cdot1.5=2.25$.
6. The line is forced through that point (in the limit, its error must be zero), and the remaining points are fitted subject to that constraint.

</details>

## Summary

- No exact solution: minimise $\|\mathbf A\mathbf x-\mathbf b\|^2$.
- Normal equations $\mathbf A^{\mathsf T}\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf b$; $\mathbf p=\mathbf A\hat{\mathbf x}$ is the projection of $\mathbf b$; $\mathbf e=\mathbf b-\mathbf p\perp C(\mathbf A)$.
- Line fit: $\begin{bmatrix}m&\sum t\\\sum t&\sum t^2\end{bmatrix}\begin{bmatrix}C\\D\end{bmatrix}=\begin{bmatrix}\sum b\\\sum tb\end{bmatrix}$; the line passes through $(\bar t,\bar b)$.
- Any model linear in its parameters works the same way; weights give $\mathbf A^{\mathsf T}\mathbf W^{\mathsf T}\mathbf W\mathbf A\hat{\mathbf x}=\mathbf A^{\mathsf T}\mathbf W^{\mathsf T}\mathbf W\mathbf b$.
- Numerically, use $\mathbf R\hat{\mathbf x}=\mathbf Q^{\mathsf T}\mathbf b$; fitted parameters inherit the bias of the model.

## Source

Strang, *Linear Algebra and Its Applications* (4th ed., Thomson Brooks/Cole, 2006), Sec. 3.3, pp. 180-194 (least squares with one and several variables, the normal equations from calculus and from geometry, the cross-product matrix $\mathbf A^{\mathsf T}\mathbf A$, fitting lines and parabolas, weighted least squares); Problems 3.3.1, 3.3.22, 3.3.23 and 3.3.38 are the models for the one-unknown example and exercises 1, 3 and 6.

The four-point data set, the weights and the Morse model (H₂-like parameters chosen for illustration; the energies are generated from the formula, not computed for H₂) are this note's own. All numbers come from `Claude outputs/part0_strang_batch5.py` (section C), which also draws the figure.
