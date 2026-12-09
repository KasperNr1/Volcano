---
course: Math for Machine Learning
lecture: "12"
source: https://www.tml.cs.uni-tuebingen.de/teaching/2026_maths_for_ml/index.php
date: 2026-11-26
tags:
  - lecture
  - Calculus
---
# Derivatives on $\mathbb{R}^d$ 
[Regular Derivatives](10%20Derivatives%20and%20Integrals.md#Derivative) work only for functions with one parameter.
If we extend the function space to $n$-dimensional Inputs that return a single number, we arrive at the most common object in machine learning.
$$
f: \mathbb{R}^d \to \mathbb{R}
$$
One Idea is to treat all but one variables as fixed and apply 1-dimensional intuition.
This leads to `partial Derivatives`.

A second idea is to approximate the function $f$ locally with a linear shape.
This concept is called the `total derivative`.

While these two approaches are very similar, they are not identical.

## Partial Derivatives
A function $f$ is called `partially differentiable with respect to` $x_j$ at point $\xi \in \mathbb{R}^n$ if the 1-dimensional function
$$
g: \mathbb{R} \to \mathbb{R} \qquad g(x_j):= f(\xi_1, \xi_2, \dots, \xi_{j-1}, x_j , \xi_{j+1}, \dots, \xi_n)
$$
is [differentiable](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) at $\xi_j \in \mathbb{R}$ 

We denote this idea with special Notation
$$
\frac{\partial f}{\partial x_j}
$$
Meaning that the function $f$ is being differentiated with respect to $x_j$.

If all partial derivatives exist, then the vector of all partial derivatives is called `the Gradient` of the function
$$
\text{grad}(f(\xi)) = \nabla f(\xi) = \left(\begin{array}{}
\frac{\partial f}{\partial x_1}(\xi) \\
\vdots \\
\frac{\partial f}{\partial x_n}(\xi) \\
\end{array}\right)
\in \mathbb{R}^n
$$


> [!Danger] Existance of Gradient does not imply continuity
> For the 1-dimensional Case we know [that any differentiable function is continuous](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions).
> 
> This notion does not extend to the gradient.
> One Counter-Example is the following function
> $$
> f(x,y) = \left\{ \begin{array}{cl}\frac{x\cdot y}{x^2 + y^2} & \text{else} \\ 0 & \text{if} \; x = y = 0 \end{array}\right.
> $$
>  The partial derivatives exist at $(0,0)$ and are both $0$, but the function is not continuous.
>  ![](ContinuouityCounterExample.png)
> 

## Jacobian Matrix
If the output of a function is multi-dimensional aswell $f: \mathbb{R}^n \to \mathbb{R}^m$, we decompose $f$ into its $m$ coordinate functions $f = \left(\begin{array}{}f_1 \\ \vdots \\ f_m\end{array}\right)$. We define the `Jacobian Matrix`:
$$
Df(x) = \left(\begin{array}{}
\frac{\partial f_1}{\partial x_1} & \dots & \frac{\partial f_1}{\partial x_n} \\ 
\vdots & \ddots & \vdots \\ 
\frac{\partial f_m}{\partial x_1} & \dots & \frac{\partial f_m}{\partial x_n} \\ 
\end{array}\right) \in \mathbb{R}^{m \times n}
$$
The first `row` is the gradient of $f_1$.
The second row the gradient of the second coordinate function.


> [!NOTE] Example
> For the function:
> 
> $$
> f(x, y) = \begin{pmatrix} x^2 y \\ 5x + \sin(y) \end{pmatrix}
> $$
> 
> The Jacobian matrix is:
> 
> $$
> J_{f}(x, y) =
> \begin{pmatrix}
> \frac{\partial f_1}{\partial x} & \frac{\partial f_1}{\partial y} \\[6pt]
> \frac{\partial f_2}{\partial x} & \frac{\partial f_2}{\partial y}
> \end{pmatrix}
> =
> \begin{pmatrix}
> 2xy & x^2 \\
> 5 & \cos(y)
> \end{pmatrix}
> $$

## Total Derivative
A function $f: \mathbb{R}^n \to \mathbb{R}^m$ is differentiable at $\xi \in U$ if there exists a [Linear Mapping](02%20Mappings.md#Linear%20Mappings) $L: \mathbb{R}^n \to \mathbb{R}^m$ such that for $h\in \mathbb{R}^n$ 
$$
f(\xi + h) - f(\xi) = L(h) + r(h)
$$
with
$$
\lim_{h \to 0} \frac{\left|\left|r(h)\right|\right|}{\left|\left|h\right|\right|} \to 0
$$
This means that the function can be approximated by a linear shape at the point $\xi$ with an error that shrinks to $0$ as you get closer to the specific point on the graph.

![](TotalDerivative.png)

This linear shape is a line in the 1-dimensional case and a (hyper-)plane in higher dimensional [spaces](01%20Vectorspaces.md#Vectorspace).

> [!Tip] Differentiability
> We call a function `differentiable` if the total derivative exists.
> With this, any differentiable function is guaranteed to be [continuous](09%20Basics%20of%20Calculus.md#Continuity).
>
>
>> [!Info] This is consistent with the [definition for the 1-dimensional functions](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions)
>
> The existance of the total derivative implies the existance of the [Partial Derivatives](#Partial%20Derivatives).
> The inverse does not hold.


## Differentiability of coordinate functions
A function $f: \mathbb{R}^n \to \mathbb{R}^m$ is differentiable if and only if all coordinate functions $f_1, f_2, \dots f_n$ are differentiable.

If the the function is differentiable, then all the [Partial Derivatives](#Partial%20Derivatives) exist and the [Total Derivative](#Total%20Derivative) is the [Linear Map](02%20Mappings.md#Linear%20Mappings) 
$$
L(h) = J_f(\xi)h
$$
Where $J_f(\xi)$ is the [Jacobian Matrix](#Jacobian%20Matrix).

This Theorem says that if we confirm the existence of the total derivative, then we can use the partial ones to compute it.


> [!NOTE] Confirming differentiability with partial derivatives
> The existence of partial derivatives alone is not enough.
> If all of them are [continuous](09%20Basics%20of%20Calculus.md#Continuity) however, the function is differentiable.

## Directional Derivatives
Assume $f: \mathbb{R}^n \to \mathbb{R}$ is [continuously differentiable](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) and $v \in \mathbb{R}^n$ with $||v|| = 1$.

The `directional derivative` of $f$ at $\xi$ `in the direction of` $v$ is defined as:
$$
D_vf(\xi) := \lim_{h \to 0} \frac{f(\xi + h \cdot v) - f(\xi)}{h}
$$

> [!NOTE] Partial Derivatives are a special case
> With this definition, we can see that the partial derivatives are just a special case, where the direction of differentiation happens to be a [unit vector](01%20Vectorspaces.md#Basis)

The function is differentiable in $\xi$ if all the directional derivatives exist.
We can compute them by
$$
D_vf(\xi) = (\nabla f(\xi))^\top v = \sum_{i=1}^n \frac{\partial f}{\partial x_i} (\xi) \qquad \text{where} \; v = \begin{pmatrix}v_1 \\ \vdots \\ v_n \end{pmatrix}
$$
We can see that it is easy to find any directional derivative from the [gradient](#Partial%20Derivatives) by simply multiplying its [transpose](Matrizen.md#Transponieren%20einer%20Matrix) with the direction we care about.

The Gradient always gives the direction of the steepest increase.
To get a normalized vector in this direction we take the gradient and scale it down.
$$
v = \frac{\nabla f(\xi)}{\left|\left|\nabla f(\xi)\right|\right|}
$$


# Higher order Derivatives
If a function is differentiable, all [Partial Derivatives](#Partial%20Derivatives) exist.
If these partial derivatives are [differentiable](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) themselves, we can take their derivatives.
$$
\frac{\partial}{\partial x_i} \left(\frac{\partial}{\partial x_j}\right) := \frac{\partial^2 f}{\partial x_i \partial x_j}
$$
These are called `second order partial derivatives`.


> [!Warn] Order Matters
> In general, we cannot change the order of the derivatives
> $$
> \frac{\partial^2 f}{\partial x_i \partial x_j} \neq \frac{\partial^2 f}{\partial x_j \partial x_i}
> $$
>
> One Example is the function $f(x,y) = \frac{x\cdot y}{x^2 + y^2}$
> 
> It has
> $$
> \frac{\partial f}{\partial x}(0,y) = y \qquad  \frac{\partial}{\partial y}\left(\frac{\partial f}{\partial x}\right) = 1
> $$
> But at $(x,0)$ we have
> $$
> \frac{\partial f}{\partial y}(x,0) = 0 \qquad  \frac{\partial}{\partial x}\left(\frac{\partial f}{\partial y}\right) = 0
> $$
>
>> [!Info] Satz von Schwartz
> > We can exchange the order if $f$ is [twice continuously differentiable](#Continuously%20Differentiable%20Functions).
> > We can exchange the order of the first $k$ partial derivatives if $f$ is $k$-times c.t.
> > 
> > Also see [Satz von Schwarz](Funktionen%20von%20Mehreren%20Variablen.md#Satz%20von%20Schwarz)

## Continuously Differentiable Functions
A function $f: \mathbb{R}^n \to \mathbb{R}$ is `continuously differentiable` if all [Partial Derivatives](#Partial%20Derivatives) exist and are [continuous.](09%20Basics%20of%20Calculus.md#Continuity) 

We call a function `twice continuous` if it is continuously differentiable and all partial derivatives are continuously differentiable aswell.

Analogously we define $k$-times continuously differentiable.

We denote $C^k(\mathbb{R}^n, \mathbb{R}^m) = \left\{ f : \mathbb{R}^n \to \mathbb{R}^m \mid f \text{is infinitely many times continuously differentiable}\right\}$ 
and  $C^\infty(\mathbb{R}^n, \mathbb{R}^m) = \left\{ f : \mathbb{R}^n \to \mathbb{R}^m \mid f \text{is} \; k \; \text{times continuously differentiable}\right\}$ 


# Hessian
Let $f: \mathbb{R}^n \to \mathbb{R}$.
Then we define the `Hessian of f at a point x` by
$$
(Hf)_{ij}(x) := \frac{\partial^2 f}{\partial x_i \partial x_j}(x) \quad i,j = 1, \dots , n
$$
This means that the Hessian of a function returns a $n$-dimensional [matrix](Matrizen.md#Definition), where $n$ is the number of [Partial Derivatives](#Partial%20Derivatives) that are taken.


# Special Points
## Critical Point
A point $x$ is called a `critical point` if the gradient of $f$ is $0$
$$
\nabla f(x) = \begin{pmatrix} 0 \\ \vdots \\ 0\end{pmatrix}
$$

## Minima / Maxima
Let $f : \mathbb{R}^n \to \mathbb{R}$

- $f$ has a `local minimum` at $x_0$ if there exists $\varepsilon >0$ such that
  $$
  \forall_{x \in B_\varepsilon (x_0)} : f(x) \geq f(x_0)
  $$
  
> [!Tip] The B notation
> $B_\varepsilon(x_0)$ describes the [set](Intervalle%20und%20Mengen.md#Mengen) of all points that are a distance less than $\varepsilon$ away from $x_0$.
> 
> It is sometimes also called the $\varepsilon$-Neighbourhood or the `open ball` with radius $\varepsilon$ that is centered at $x_0$.

- $f$ has a `strict local minimum` at $x_0$ if there exists $\varepsilon >0$ such that
  $$
  \forall_{x \in B_\varepsilon (x_0)} : f(x) > f(x_0)
  $$
- $f$ has a `global minimum` at $x_0$ if:
  $$
  \forall_{x \in \mathbb{R}^n} : f(x) \geq f(x_0)
  $$
- $f$ has a `strict global minimum` at $x_0$ if:
  $$
  \forall_{x \in \mathbb{R}^n} : f(x) > f(x_0)
  $$
> [!Info] Maxima
> The definitions for the corresponding maximum properties are analogous.

![](TypesOfMinima.png)

Visually we can see that a `strict` extrem value disallows its neighbours to have the same value. The distinction between `local` and `global` determines if the point is the lowest on the entire graph or just in a certain range.

If $f$ is differentiable and $x_0$ is a [Critical Point](#Critical%20Point) that is neither a maximum or a minimum, we call it a saddle point.

### Evaluating Critical Points
To decide whether the critical point $x_0$ is a [Minima / Maxima](#Minima%20/%20Maxima) we look at the [Hessian](#Hessian) of the function at $x_0$.

1. If $x_0$ is a `local` min / max then the Hessian $Hf(x_0)$ is positive / negative [Semi-Definite](07%20Positive%20Definite%20Matrices%20and%20SVD.md#Positive%20Definite%20Matrices) 
2. If $Hf(x_0)$  is [Positive / Negative Definite](07%20Positive%20Definite%20Matrices%20and%20SVD.md#Positive%20Definite%20Matrices), then $x_0$ is a `strict` minimum / maximum
3. If $Hf(x_0)$ is `indefinite` (Has both, positive and negative [Eigenvalues](04%20Eigenvalues%20and%20Determinant.md#Eigenvalues)) then $x_0$ is a saddle Point

