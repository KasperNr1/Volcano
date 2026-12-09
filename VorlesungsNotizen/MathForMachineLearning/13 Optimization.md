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


### Differentiable Convex Functions
A [Differentiable Function](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) is convex, if and only if for all $x,y \in \mathbb{R}^d$ 
$$
f(y) \geq f(x) + \nabla f(x) \cdot (y-x)
$$
![](ConvexDifferentiableFunction.png)

This can be understood as the idea that the tangent never intersects the graph at a point further to the right than the tangent-point itself.

This can also be described as the graph only `curving left` or `never curving to the right` for the non-strict case.

# BOOKMARK: TODO
Continue on Optimization-Slide 9 “Convex $\to$ sublevel sets convex“
















































