---
course: Math for Machine Learning
lecture: "13"
source: https://www.tml.cs.uni-tuebingen.de/teaching/2026_maths_for_ml/index.php
date: 2026-12-01
tags:
  - lecture
  - Optimization
---
# Convexity
## Convex Sets
Consider a [set](Intervalle%20und%20Mengen.md#Mengen) $\Omega \subset V$ in a [Vectorspace](01%20Vectorspaces.md#Vectorspace) $V$. The set $\Omega$ is called `convex` if for all $t \in [0,1]$ and for all $x_1, x_2 \in \Omega$
$$
tx_1 + (1-t)x_2 \in \Omega
$$
Intuitively this can be thought of as requiring the line connecting any two elements to be entirely contained within the set $\Omega$.
![](Convexity.png)

From this definition we can easily see that the set $C = A \cap B$ is convex if both, $A$ and $B$ are convex.

![](ConvexIntersectionOfConvexSets.png)

## Convex functions
In a [Vectorspace](01%20Vectorspaces.md#Vectorspace) $V$ a set $\Omega \subset V$ with a function $f: \Omega \to \mathbb{R}$ the function $f$ is called `convex`or `strictly convex` if 
- $\Omega$ is a [Convex Set](#Convex%20Sets)
- $\forall t \in [0,1]$
  $$
  f(tx + (1-t)y) \leq tf(x) + (1-t)f(y) \qquad \text{‘Strictly’ if it is < instead}
  $$
This condition can be though of as having the connecting line between any two points be entirely above the graph.

![](ConvexFunctionIntuition.png)

Any minimum of a convex function is always a global minimum.

### Differentiable Convex Functions
A [Differentiable Function](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) is convex, if and only if for all $x,y \in \mathbb{R}^d$ 
$$
f(y) \geq f(x) + \nabla f(x) \cdot (y-x)
$$
It is called `strictly convex` if the equality is disallowed and we use $>$ instead.

![](ConvexDifferentiableFunction.png)

This can be understood as the idea that the tangent never intersects the graph at a point further to the right than the tangent-point itself.

This can also be described as the graph only `curving left` or `never curving to the right` for the non-strict case.


## Convex sublevels
For any [Convex function](#Convex%20functions) $g$ all the sublevel sets
$$
S_a := \set{x \mid g(x) \leq a}
$$
are convex.
![](ConvexSublevels.png)

This can be thought of, as having any [area enclosed by a specific function Value](Funktionen%20von%20Mehreren%20Variablen.md#Höhenlinien) also being convex if the function itself is convex.
The other way around is not implied, there are examples of functions with all convex sublevels that are not themselves convex.

## Strongly Convex Functions
A function $f$ is called $\mu$-strongly convex if and only if for all $x,y \in \mathbb{R}^d$ 
$$
f(y) \geq f(x) + \nabla f(x) \cdot (y-x) + \frac{\mu}{2} \left|\left|y-x\right|\right|_2^2
$$
Meaning that there exists some lower bound on the curvature

![](StrongConvexity.png)

The red function $f$ is called convex if it is always greater or equal than its tangent (blue) at every point for every tangent.

Strong convexity uses a parabola instead, where the parameter $\mu$ gives the steepness.

> [!Tip] Rules for 1-Dimensional Functions
> A [twice Continuously Differentiable Function](12%20Derivatives%20with%20more%20Dimensions.md#Continuously%20Differentiable%20Functions) $f: \mathbb{R} \to\ \mathbb{R}$  is called:
> - `convex` if for all $x$
>   $f^{\prime \prime}(x) \geq 0$
> - `strictly convex` if for all $x$
>   $f^{\prime \prime}(x) > 0$
> - `strongly convex` if for all $x$
>   $f^{\prime \prime}(x) \geq \mu > 0$
>   Meaning that there exists a real lower bound that is positive.
>
>  There [exists a similar set of statements](#Convexity%20and%20Second%20Derivatives) for functions of the shape $f: \mathbb{R}^d \to \mathbb{R}$ 

## Preserving Convexity
To build convex functions, we start with simple functions that are convex and combine them in ways that preserve the convexity.

- [Norms](05%20Diagonalization%20and%20Normed%20Spaces.md#Normed%20Spaces) are convex
- If $f$ is convex and $\alpha > 0$ then $\alpha \cdot f$ is convex
- Weighted Sums:
  If $f_1, f_2, \dots f_n$ are convex and $w_1, w_2, \dots, w_n > 0$ then
  $f := \sum w_i f_i$ is convex
- If $f$ is convex, for any [Matrix](03%20Linear%20Maps%20as%20Matrices.md#Definition%20of%20a%20Matrix) $A$ and any [Vector](01%20Vectorspaces.md#Vectorspace) $b$ the function $f(Ax + b)$ is convex.
- The pointwise maximum $g(x):= \max(f_1(x), f_2(x))$ of two convex functions $f_1$ and $f_2$ is a convex function
  ![](ConvexMaximumOfConvexFunctions.png)
  This does not hold for the minimum of two convex functions.

## L-Lipschitz and L-Smoothness
A function $f$ is called `L-Lipschitz` if there exists a constant $L > 0$ such that for all $u, v \in \Omega$
$$
\left|f(u) - f(v)\right| \leq L \cdot \left|\left|u-v\right|\right|
$$
If $f$ is [differentiable](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) this is equivalent to having an upper bound on the [Norm](05%20Diagonalization%20and%20Normed%20Spaces.md#P-Norm) of the [Gradient](12%20Derivatives%20with%20more%20Dimensions.md#Partial%20Derivatives) of $f$.
$$
\left|\left|\nabla f\right|\right| \leq L
$$

A function is called `L-Smooth` if its gradient $\nabla f$ is `L-Libschitz`.
This means that there exists some upper bound $L$ on its curvature.

## Convexity and Second Derivatives
Let $f : \Omega \to \mathbb{R}, \Omega \subset \mathbb{R}^d$ be open and convex.
Assume that $f$ is [twice Continuously Differentiable](12%20Derivatives%20with%20more%20Dimensions.md#Continuously%20Differentiable%20Functions).
Then:
- $f$ is `convex` if the [Hessian](12%20Derivatives%20with%20more%20Dimensions.md#Hessian) of $f$ is [Positive Semi-Definite](07%20Positive%20Definite%20Matrices%20and%20SVD.md#Positive%20Definite%20Matrices) for all $x \in \Omega$
- $f$ is `strictly convex` if the Hessian is [Positive Definite](07%20Positive%20Definite%20Matrices%20and%20SVD.md#Positive%20Definite%20Matrices)
- $f$ is `strongly convex with parameter` $\mu$ if the  smallest [Eigenvalue](04%20Eigenvalues%20and%20Determinant.md#Eigenvalues) $\lambda_\text{min}$ of the Hessian satisfies
  $$
  \lambda_\text{min}(H_f(x)) \geq \mu > 0 \qquad \text{for all} \; x \in \Omega
  $$

## Condition Number
If $f$ is $\mu$[-strongly convex](#Convexity%20and%20Second%20Derivatives)  and $\beta$[-smooth](#L-Lipschitz%20and%20L-Smoothness) and is also twice differentiable, then all [Eigenvalues](04%20Eigenvalues%20and%20Determinant.md#Eigenvalues) of the [Hessian](12%20Derivatives%20with%20more%20Dimensions.md#Hessian) are in the [Interval](Intervalle%20und%20Mengen.md#Intervalle) $[\mu, \beta]$.

We denote by 
$$
\kappa := \frac{\beta}{\mu}
$$
The `condition Number`.

This is the same number as the ratio of largest Eigenvalue to the smallest .

This condition Number will be important for [Gradient Descent](#Gradient%20Descent).

## Jensens Inequality
For a [Convex function](#Convex%20functions) $f$:
If $\lambda_1 + \lambda_2 + \dots + \lambda_n = 1$ with $\lambda_1 , \lambda_2 , \dots , \lambda_n \geq 0$ we have
$$
f\left(\sum_{i=1}^{m}\lambda_i x_i\right) \leq \sum_{i=1}^{m}\lambda_i f(x_i)
$$

This can be extended to integrals or written with Expectations
$$
f(\mathbb{E}(x)) \leq \mathbb{E}(f(x))
$$


# Optimization
A general optimization Problem has the following shape
$$
\begin{align}
\min_{x \in D} f(x) &\\
\text{subject to:} \quad & \underbrace{g_i(x) \leq 0 \quad (i= 1, \dots,n)}_\text{inequality constraint} \\
& \underbrace{h_j = 0 \quad (j = 1, \dots, m)}_\text{equality constraint}
\end{align}
$$

Any Point $x \in D$ that satisfies all constraints is called `feasible`.

A `minimizer` is typically denoted by $x^*$ and the optimal value of $f$ as $f^*$.
$$
f^* = f(x^*)
$$

An optimization Problem is called `convex` if:
- The objective $f$ [is convex](#Convex%20functions) and defined on a [convex domain](#Convex%20Sets).
- The inequality constraints $g_i$ are convex.
- The equality constraints $h_j$ are linear.

The [Set](Intervalle%20und%20Mengen.md#Mengen) of feasible points of a convex optimization problem is convex if:
- The domain $D$ is convex
- for each inequality constraint $g_i(x) \leq 0$ the set $\set{x \mid g_i(x) \leq 0}$ is convex
- for each equality constraint $h_j(x) = 0$ the set $\set{x \mid h_j(x) = 0}$ is convex
- The intersection of convex sets is convex

![](ConvexSetOfFeasiblePoints.png)
If the set of feasible points is not convex, some algorithms like [Gradient Descent](#Gradient%20Descent) will not work.

# BOOKMARK: TODO
Continue on Optimization-Slide 27 Linear Optimization Problems

# Gradient Descent















































