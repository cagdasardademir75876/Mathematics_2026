## Question

Compute

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}.
$$

Explain why the value of the function at $x=3$ is not needed to compute the limit.

## Solution

Direct substitution at $x = 3$ gives the indeterminate form
$\frac{0}{0}$, so we factor the numerator, cancel the common
factor $x - 3$ for $x \neq 3$, and evaluate the limit.

### Computing the Limit

Factor the quadratic numerator $x^2 - 4x + 3$:

$$
x^2 - 4x + 3 = (x - 1)(x - 3)
$$

For $x \neq 3$, we cancel $(x - 3)$:

$$
\lim_{x\to3}\frac{x^2-4x+3}{x-3}
= \lim_{x\to3}\frac{(x-1)(x-3)}{x-3}
= \lim_{x\to3}(x-1)
$$

Since $x - 1$ is continuous at $x = 3$:

$$
\lim_{x\to3}(x-1) = 3 - 1 = 2
$$

### Why $f(3)$ Is Not Needed

The limit $\lim_{x\to 3} f(x)$ describes the values of $f(x)$
as $x$ gets **arbitrarily close to $3$ without equaling $3$**
($0 < |x - 3| < \delta$).

- At $x = 3$ itself, the original expression has a hole
  ($\frac{0}{0}$ is undefined), yet for every $x \neq 3$ near $3$,
  the function equals $x - 1$.
- Whether $f(3)$ is undefined, equal to $2$, or equal to some
  other number has no effect on how $f(x)$ behaves arbitrarily
  close to $3$, so $f(3)$ is neither used nor required.
