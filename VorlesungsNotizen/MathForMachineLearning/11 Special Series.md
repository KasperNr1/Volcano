---
course: Math for Machine Learning
lecture: "11"
source: https://www.tml.cs.uni-tuebingen.de/teaching/2026_maths_for_ml/index.php
date: 2026-11-24
tags:
  - lecture
  - Calculus
---
# Power Series
A [series](Folgen.md#Begriff) of the form
$$
p(x) := \sum_{n=0}^{\infty} a_n x^n
$$
is called a `power series`.

A power series converges if the sequence of partial sums 
$$
p_N(x) := \sum_{n=0}^N a_n x^n 
$$
[converges in the usual case](09%20Basics%20of%20Calculus.md#Convergence) as $N \to \infty$.

## Radius of Convergence
For every power series $p(x) = \sum_{n=0}^{\infty} a_n x^n$ there exists a constant $r \leq 0 \leq \infty$ called the `radius of convergence` such that:
- the series converges for all $x$ with $\left|x\right| < r$
- the series diverges for all $x$ with $\left|x\right| > r$

> [!Info] Dependance
> This Radius depends only on the factor $a_n$ and never on $x$

It is not possible to make a general statement about the case where $\left|x\right| =r$.

### Computing the Radius of convergence
There exist multiple ways to compute the constant $r$.

The first approach finds the limit of the ratio of neighboring values
$$
r = \lim_{n \to \infty} \left|\frac{a_n}{a_{n+1}}\right| \qquad \text{If the limit exists}
$$

Alternatively it can be found through the relation $r = \dfrac{1}{L}$ where $L = \lim \sup_{n \to \infty} \left(\left|a_n\right|\right)^{\frac{1}{n}}$ is the [Limsup](09%20Basics%20of%20Calculus.md#Limsup%20and%20Liminf) as $n$ grows (if it exists)

### Example for a power series
Consider the power series 
$$
p(x) = \sum_{n=1}^{\infty} n^c x^n 
$$
for some constant $c \in \mathbb{R}$ 

Then
$$
r = \lim \left|\frac{a_n}{a_{n+1}}\right| = \lim \frac{n^c}{\left(n+1\right)^c} = \lim \left(\frac{n}{n+1}\right)^c = 1
$$
Note that this result is not dependent on the value of $c$.

The Cases on the edge with $x=1$ and $x=-1$ have to be studied separately.

For $x=1$ the series diverges because
$$
\sum \frac{1}{n} \cdot 1^n = \sum \frac1n \to \infty
$$

For $x=-1$ the series converges
$$
\sum \frac1n \left(-1\right)^n = - \left(1 - \frac12 + \frac13 - \frac14 + \dots\right) = - \log(2)
$$

For $c=0$ the radius of convergence remains $1$.
But $x=1$ results in 
$$
\sum x^n = \sum 1 = N \to \infty
$$
and thus diverges.

and $x=-1$ 
$$
\sum x^n = \sum (-1)^n = -1 + 1 -1+1 - \dots
$$
which does not [converge](09%20Basics%20of%20Calculus.md#Convergence).


### More power series Examples
#### Exponential Series
$$
\exp(x) = \sum_{n=0}^{\infty} \frac{x^n}{n!}
$$
Has $r = \infty$ because $\left|\dfrac{a_n}{a_{n+1}}\right| = \left|\dfrac{\dfrac{1}{n!}}{\dfrac{1}{\left(n+1\right)!}}\right| = n+1 \to \infty$ 

#### Factorial Series
$$
\sum n! x^n
$$
Has $r=0$


# Taylor Series
## For Power Series
Let $f(x) = \sum_{n=0}^\infty a_n (x-a)^n$  we can compute the derivatives:
$$
\begin{align}
f^\prime(x) &= (a_0 + a_1 (x-a) + a_2 (x-a)^2 + a_3 (x-a)^3 + \dots)^\prime \\
&=  a_1 + a_2 (x-a)^1 + a_3 (x-a)^2 + \dots \\
&= \sum_{n=1}^\infty n \cdot a_n (x-a)^{n-1}
\end{align}
$$

This applying this construction repeatedily gives
$$
f^{(k)}(x) = \sum_{n=k}^\infty a_n \cdot n \cdot (n-1) \cdot (n-2) \cdot \ldots \cdot (n-k+1) \cdot (x-a)^{n-k}
$$

For the special case where $x=a$, all the terms of the sum cancel due to $(x-a)^n$ being $0$. On the first iteration the exponent is $0$,  giving the value of $1$. 
Aswell as $(n-k+1)$ becomes $1$, completing the factorial. 
And thus $f^{(k)}(a) = a_n \cdot k!$.

This gives
$$
a_k = \frac{f^{(k)}(a)}{k!}
$$


Let a [Power Series](#Power%20Series) $f(x) = \sum_{n=0}^\infty a_n (x-a)^n$ with $r>0$.
Then for $x$ with $\left|x-a\right| < r$ we have:
$$
f(x) = \sum_{n=0}^\infty \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

## Taylor Polynomial with Remainder
For a general function we can split it into a nice polynomial approximation and an error term like this:
Let $J \subseteq \mathbb{R}$ be an open [Interval](Intervalle%20und%20Mengen.md#Intervalle).
$f : J \to \mathbb{R}$ and suppose $f \in C^{n+1}(J)$
For $a, x \in J$ we define:
$$
T_n(x,a) := \sum_{k=0}^{n} \frac{f^{(k)}(a))}{k!} (x-a)^k \qquad \text{The Taylor polynoial of degree} \; n
$$
$$
R_n(x,a) := \int_{a}^{x} \frac{(x-t)^n}{n!} f^{(n+1)}(t) \, dt \qquad \text{The Remainder Term}
$$
Then 
$$
f(x) = T_n(x,a) + R_n(x,a)
$$


> [!Tip] Lagrange Remainder
> If $f \in C^{n+1}(J), a, x \in J$ 
> There always exists some $\xi \in J$ such that:
> $$
> R_n(x,a) = \frac{(x-a)^{n+1}}{(n+1)!}f^{(n+1)}(\xi)
> $$


## Taylor Convergence
Any [infinitely differentiable function](10%20Derivatives%20and%20Integrals.md#Differentiable%20Functions) can be expressed as the limit of a series of [polynomials](Funktionen.md#Ganzrationale%20Funktionen).
Suppose $f \in \mathcal{C}^\infty (J), x, a \in J$. 
We define:
$$
T(x) := \lim_{n \to \infty} T_n (x) = \sum_{n=0}^\infty \frac{f^{(n)}(a)}{n!}(x-a)^n
$$

Then we have $f(x) = T(x)$ if $R_n(x,a) \to 0$ as $n \to \infty$.

### Example of Taylor Expansion
Consider the function
$$
f(x) = \log(1+x)
$$
Find its Taylor series about $a=0$ to be:
$$
\log(1+x) = \sum_{k=1}^\infty (-1)^{k+1} \frac{x^k}{k} = x - \frac{x^2}{2} + \frac{x^3}{3} - \frac{x^4}{4} + \dots
$$
This has a [Radius of Convergence](#Radius%20of%20Convergence) of $r=1$.
For $\left|x\right| > 1$ the series diverges.












































