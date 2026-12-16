---
course: Math for Machine Learning
lecture: "14"
source: https://tml-tuebingen.de/teaching/2026_maths_for_ml/downloads_free/Optimization.pdf
date: 2026-12-03
tags:
  - lecture
  - Optimization
---
# First order Methods
## Gradient Descent
Assume we want to solve an optimization Problem
$$
\min_{w \in \Omega} f(w)
$$
Where $f: \Omega \to \mathbb{R}, \Omega \subset \mathbb{R}^d$ is differentiable.

Gradient descent starts with a randomly chosen start point $w_0$ and makes steps to iteratively improve its result.
These steps are made in the opposite direction of the [Gradient](12%20Derivatives%20with%20more%20Dimensions.md#Partial%20Derivatives) $\nabla f(w_t)$ with step size $\gamma_t$
$$
w_{t+1} = w_t - \gamma_t \nabla f(w_t)
$$
![](GradientDescentStepDirection.png)

The Direction of the gradient step is always orthogonal to the [contour lines](Funktionen%20von%20Mehreren%20Variablen.md#Höhenlinien).

To use this strategy, we require the calculation of the gradient. This is only possible with a function $f$ that is [Differentiable](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions).

If we want to optimize a function that is not differentiable, we might instead choose a similar `surrogate loss function` that is differentiable but otherwise similar to our target function.

Gradient Descent cannot distinguish between local and global minima.
On [Convex functions](13%20Optimization.md#Convex%20functions) this is not a problem, because any minima is a global one.


> [!Info] Helping Gradient Descent
> While convexity alone guarantees that GD converges to the optimal solution, it might take forever.
> Only if a function is [Strongly Convex](13%20Optimization.md#Strongly%20Convex%20Functions) we can be sure that the step size does not [converge](09%20Basics%20of%20Calculus.md#Convergence) to $0$.
> ![](StrongConvexityForGradientDescent.png)
> 
> [L-Smoothness](13%20Optimization.md#L-Lipschitz%20and%20L-Smoothness) also helps.
> It ensures the gradient does not change abrubtly and allows steps to be larger.
> In theory a constant step size of $\gamma_t = \frac1L$ works, but in practice the size typically gets decreased over time.

The speed of convergence can be estimated through the [Condition Number](13%20Optimization.md#Condition%20Number).
If it is small, the shape of the function is rather round and symmetric, yielding a quicker convergence.
![](ConvergenceSpeedBasedOnConditionNumber.png)

Where as a large number indicates wild changes and thus requires many more steps to correct errors. 

# BOOKMARK
TODO Optimization Page 47
Stopping Conditions for Gradient Descent

















































