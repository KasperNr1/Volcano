---
course: Math for Machine Learning
lecture: "10"
source: https://tml-tuebingen.de/teaching/2026_maths_for_ml/downloads_free/Calculus.pdf
date: 2026-11-19
tags:
  - lecture
  - Calculus
---
# Sequence of Functions
## Pointwise Convergence
Consider two functions $f_n : D \to \mathbb{R} \quad D \subset \mathbb{R}$.
We sasy that the [Sequence](09%20Basics%20of%20Calculus.md#Sequences) $(f_n)_{n \in \mathbb{N}}$ `converges pointwise` to the function $f: D \to \mathbb{R}$ if:
$$
\forall_{X \in D}:f_n(x) \to f(x)
$$
Meaning that every point of the function [Convergences](09%20Basics%20of%20Calculus.md#Convergence) to a point on the function $f$.

### Example of Pointwise Convergence
Consider the functions $f_n: [0,1] \to \mathbb{R}, f_n(x) = x^{\frac{1}{n}}$.
The Sequence converges pointwise to the function $f: [0,1] \to \mathbb{R}, f(x) = \left\{\begin{array}{cl}0 & \text{if} \; x=0 \\ 1 & \text{otherwise} \end{array}\right.$


> [!Info] Special Properties
> This Example shows that it is possible to have $f_n \to f$ pointwise, while having all $f_n$ be [continuous](09%20Basics%20of%20Calculus.md#Continuity).
> This does `not imply` that $f$ itself is continuous.


## Uniform convergence
A sequence of functions $(f_n)_n$ `converges uniformly` to $f$ if
$$
\forall_{\varepsilon > 0} \exists_{N \in \mathbb{N}} \forall_{n > N} \forall_{x \in D} : \left|f_n(x) - f(x) \right| < \varepsilon
$$
Meaning that for any given Distance $\varepsilon$ there exists a limit $N$ such that all functions with $n > N$ are closer to $f$ at every point than this limit.

> [!Note] Alternate Definiton
> The Sequence $(f_n)_n$ converges uniformly to $f$ if and only if:
> $$
> \left|\left|f_n - f\right|\right|_\infty \to 0
> $$
> Meaning that the [P-Norm](05%20Diagonalization%20and%20Normed%20Spaces.md#P-Norm) goes to $0$

### Preserving Continuity
Let $f_n, f: D \to \mathbb{R}\quad D \subset \mathbb{R}$
If all $f_n$ are continuous and $f_n \to f$ uniformly, 
Then $f$ is also continuous.

# Derivatives and Integrals
## Derivative
Let $U \subset \mathbb{R}$ be an [Interval](Intervalle%20und%20Mengen.md#Intervalle),  $f: U \to \mathbb{R}$. The function $f$ is called `differentiable at` $a \in U$ if the limit
$$
f^\prime(a) := \lim_{h \to 0} \frac{f(a + h) - f(a)}{h}
$$
exists.

This can also be written as
$$
f^\prime(a) = \frac{df}{dx}(a)
$$

## Differentiable Functions
A Function `is called differentiable` if it is [differentiable](#Derivative) at every $a \in U$.

It is `continuously differentiable` if it is differentiable and the function
$$
f^\prime : U \to \mathbb{R} \quad a \mapsto f^\prime(a)
$$
is [continuous](09%20Basics%20of%20Calculus.md#Continuity).

For any Interval $D \subset \mathbb{R}$ we denote $C^1(D)$ the set of all functions that are continuously differentiable on all of $D$ as
$$
C^1(D) := \left\{f : D \to \mathbb{R} \mid f \;\text{is continuously differentiable} \right\}
$$

This definition can be extended to `higher order derivates`.
$$
f^\prime = \frac{df}{dx}, \quad f^{\prime\prime} = \frac{df^\prime}{dx}, \quad f^{\prime \prime \prime}=\dots
$$
Using $f^{(n)}$ denotes the $n$-th derivative (if it exists).

Similarly then $C^n(D)$ is defined as:
$$
C^n(D) := \left\{f : D \to \mathbb{R} \mid f \;\text{is} \; n \; \text{times continuously differentiable} \right\}
$$


> [!NOTE] Differentiable implies continuous
> Let $f$ be differentiable at $a$.
> Then there exists a constant $c_a$ such that on a small ball around $a$ we have
> $$
> \left|f(x) - f(a)\right| \leq c_a \cdot \left|x - a\right|
> $$
> In particular, $f$ is continuous at $a$


### Intermediate Deriavatives
If $f \in C^1([a,b])$ then by the [Intermediate Value Theorem](09%20Basics%20of%20Calculus.md#Intermediate%20Value%20Theorem) there exists $\xi \in [a,b]$ such that 
$$
\frac{f(b)- f(a)}{b-a} = f^\prime(\xi)
$$
Visually this means that for any two points $a,b$ on $f$ there is a point on $[a,b]$ with a derivative parallel to the straight line connecting $a$ and $b$

![](IntermediateDerivativeTheorem.png)

This property requires `continuous differentiability`, which is given from the [definition of](#Differentiable%20Functions) $C^1$ 

## Exchanging Limits and Derivatives
Let $f_n : [a,b] \to \mathbb{R}, f_n \in C^1([a,b])$.
If the limit
$$
f(x) := \lim_{n \to \infty} f_n(x)
$$
exists for all $x \in [a,b]$ and the [Derivatives](#Derivative) $f^\prime_n$ converge uniformly, then $f$ is continuously differentiable and we have
$$
(f^\prime)(x) = \left(\lim_{n \to \infty} f_n\right)^\prime(x) = \lim_{n \to \infty}(f^\prime_n)(x)
$$



## Integrals
### Riemann Integral
The classical [Integrals](Integrale%20&%20Rotationskörper.md) are called `Riemann Integrals`.

They compute the sum of the areas of narrow rectangles underneath a function and can be visualized nicely.
![](RiemannIntegral.png)

Generally a function is `Riemann-Integrable`, if it is monotonous.

If a function $f$ is [Differentiable](#Differentiable%20Functions), it is also Riemann-integrable.
This is even true if it is not-continuous at finitely many points.


### Shortcomings of the Riemann Integral
Many “Simple” Functions are not Riemann-Integrable.
One Example is the characteristic function $f_\mathbb{Q} : [0,1] \to \{0, 1\}$  of the rational numbers.
This function is $1$ if $x$ is a rational number and $0$ else.
Its graph has infinitely many discontinuous gaps.

Another problem is the lack of general ability to prove strong theorems about exchanging “integrals” with “limes”
$$
\lim_{n \to \infty} \int f_n dt \overset{?}{=} \int \lim_{n \to \infty} f_n dt
$$

## Lebesgue Integral
The Intuition is to `split the area along Y` instead of $x$.
![](LebesgueIntegralIntuition.png)

### Lebesgue for Simple Functions
Formally we define a function $\Phi : \mathbb{R}^d \to \mathbb{R}$. It is called a `simple function` if there exist (measurable) [Sets](Intervalle%20und%20Mengen.md#Mengen) $S_i \subset \mathbb{R}^d, \quad a_i \in \mathbb{R}$ such that
$$
\Phi = \sum_{i=1}^{n} a_i \cdot \mathbb{1}_{\left\{S_i\right\}} \qquad \text{Where} \; S_i = \Phi^{-1}(a_i)
$$

> [!Tip] Explanation of $\Phi$-Function
> - Preimage $S_i = \Phi^{-1}(a_i)$
>   Is the measurable subset of inputs where $\Phi$ outputs the exact value of $a_i$ 
> - Indicator Function $\mathbb{1}_{\left\{S_i\right\}}$
>   Acts as a switch to detect if an input exists $(1)$ within $S_i$ and becomes $0$ otherwise.
> - Lebesgue Measure $\lambda$
>   Measures the $d$-dimensional “Volume” of the Set $S_i$

For such a simple function we define the `Lebesgue Integral` as
$$
\int \Phi d \lambda := \sum_{i=1}^{n} a_i \cdot \lambda(S_i)
$$
Where $\lambda$ denotes the `Lebesgue Measure`

![](LebesgueIntegralForSimpleFunctions.png)

All Segments with the same function value get combined into one Term with this sum.
### Lebesgue for general Functions
For a measurable `non-negative-function` $f^+: \mathbb{R}^d \to [0, \infty)$ we define its Lebesgue integral as
$$
\int f^+ d \lambda := \sup \left\{\int \Phi d \lambda \; \middle| \; \Phi \leq f^+ ,\Phi, \text{simple} \right\} \quad (\text{might be} \; \infty)
$$
This utilizes $\Phi$ to approximate $f$ with [Simple Functions](#Lebesgue%20for%20Simple%20Functions).

For a general function $f: \mathbb{R}^d \to \mathbb{R}$ we split the function into positive and negative parts:
$$
f = f^+ - f^-
$$
where $f^+ = \left\{ \begin{array}{ll}f(x) & \text{if} \; f(x) \geq 0 \\ 0 & \text{else}\end{array}\right.$ 

If both, $f^+$ and $f^-$ satisfy
$$
\int f^+ d \lambda < \infty, \quad \int f^- d \lambda < \infty
$$
We call $f$ `integrable` and define
$$
\int f d \lambda := \int f^+ d \lambda - \int f^- d \lambda 
$$

The Lebesgue Integral is much more powerful than the Riemann integral.
Because the Lebesgue Measure of the set of rational numbers is $0$, we can derive [what was impossible before](#Shortcomings%20of%20the%20Riemann%20Integral):
$$
\int \mathbb{1_\mathbb{Q}}d \lambda = 1 \cdot \lambda(\mathbb{Q}) = 0
$$

# Special Convergence
## Monotone Convergence
Consider a sequence of functions $f_k : \mathbb{R}^n \to [0, \infty)$ that is pointwise non-decreasing. Meaning that:
$$
\forall_{x \in \mathbb{R}^d}: f_{k+1} \geq f_k(x)
$$
Assume that all $f_k$ are measurable, and that the pointwise limit exists:
$$
\forall_x: \lim_{k \to \infty} f_k(x) = f(x)
$$
Then:
$$
\int f(x) dx = \int \lim_{k \to \infty} f_k (x) dx = \lim_{k\to \infty} \int f_k(x) dx
$$

## Dominated Convergence
Let $f_n: B \to \mathbb{R}$ with $\left|f_n(x)\right| \leq g(x)$ on $B$, where $g(x)$ is integrable.
Assume that the pointwise limit exists:
$$
\forall_{x \in B}: f(x) := \lim_{n \to \infty} f_n(x)
$$
Then
$$
\int f(x) dx = \lim_{n \to \infty} \int f_n(x) dx
$$


# Fundamental Theorem of Calculus
Let $f: [a,b] \to \mathbb{R}$ be (Riemann-)[integrable](#Integrals) and continuous at $\xi \in [a,b]$.
Let $c \in [a,b]$ be a constant. Define the function
$$
F(x) := \int_c^x f(t) \, dt
$$
Then $F$ is [differentiable](#Derivative) at $\xi$ and $F^\prime(\xi) = f(\xi)$.

If $f \in C([a,b])$ then $F \in C^1 ([a,b])$ and $F^\prime(x) = f(x)  \quad \forall_{x \in [a,b]}$ 


> [!NOTE] Further reading
> Also see [Hauptsatz der Differential und Integralrechnung](Integrale%20&%20Rotationskörper.md#Hauptsatz%20der%20Differential%20und%20Integralrechnung)
















