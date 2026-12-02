## Question

Compute

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}.
$$

Compare the method with Exercise 1. Explain what changes when moving from $n$ to a real variable $x$, and what stays the same.

## Solution

We divide the numerator and denominator by $x^2$, just as we
divided by $n^2$ in Exercise 1, then compare discrete index
behavior ($n \in \mathbb{N}$) with continuous real behavior ($x \in \mathbb{R}$).

### Computing the Limit

Divide every term in the numerator and denominator by $x^2$:

$$
\lim_{x\to\infty}\frac{3x^2-x+1}{5x^2+4x-2}
= \lim_{x\to\infty}\frac{3 - \frac{1}{x} + \frac{1}{x^2}}{5 + \frac{4}{x} - \frac{2}{x^2}}
$$

As $x \to \infty$, each reciprocal power of $x$ approaches $0$:

$$
\lim_{x\to\infty}\frac{1}{x} = 0, \quad
\lim_{x\to\infty}\frac{1}{x^2} = 0, \quad
\lim_{x\to\infty}\frac{4}{x} = 0, \quad
\lim_{x\to\infty}\frac{2}{x^2} = 0
$$

Substituting these limits gives:

$$
\frac{3 - 0 + 0}{5 + 0 - 0} = \frac{3}{5}
$$

### Comparison with Exercise 1: What Stays the Same vs. What Changes

- **What stays the same:** The algebraic technique and limit
  laws are identical. Dividing by the highest power of the
  variable in the denominator isolates the leading-coefficient
  ratio $\frac{3}{5}$, and lower-degree terms vanish because
  $\frac{c}{x^k} \to 0$ ($k \ge 1$) just as $\frac{c}{n^k} \to 0$.
- **What changes:** In Exercise 1, $n$ takes discrete
  positive integer values ($n = 1, 2, 3, \ldots$) along a sequence.
  Here, $x$ is a continuous real variable ($x \in \mathbb{R}$),
  meaning the expression is defined on intervals of real numbers
  and $x$ can approach $+\infty$ continuously rather than only
  at integer steps.
