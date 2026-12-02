## Question

Compute

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
$$

by rationalizing the numerator. Compare the idea with Exercise 3 involving a sequence.

## Solution

Direct substitution at $x = 4$ gives the indeterminate form
$\frac{0}{0}$, so we rationalize the numerator using the conjugate
expression $\sqrt{x} + 2$ and cancel the common factor $x - 4$
for $x \neq 4$.

### Computing the Limit

Multiply the numerator and denominator by $\sqrt{x} + 2$ and
apply $(A - B)(A + B) = A^2 - B^2$:

$$
\lim_{x\to4}\frac{\sqrt{x}-2}{x-4}
= \lim_{x\to4}\frac{(\sqrt{x}-2)(\sqrt{x}+2)}{(x-4)(\sqrt{x}+2)}
$$

For $x \ge 0$, $(\sqrt{x})^2 - 2^2 = x - 4$:

$$
\lim_{x\to4}\frac{x-4}{(x-4)(\sqrt{x}+2)}
= \lim_{x\to4}\frac{1}{\sqrt{x}+2}
$$

Since $x \to 4$ means $x \neq 4$, the factor $x - 4$ cancels,
and substituting $x = 4$ gives:

$$
\lim_{x\to4}\frac{1}{\sqrt{x}+2}
= \frac{1}{\sqrt{4}+2}
= \frac{1}{2+2} = \frac{1}{4}
$$

### Comparison with Exercise 3

- **What stays the same:** Both solutions eliminate a square-root
  obstruction using the difference-of-squares identity
  $(A - B)(A + B) = A^2 - B^2$, turning an indeterminate form
  ($\infty - \infty$ in Exercise 3; $\frac{0}{0}$ here) into a
  well-behaved ratio after canceling the troubling term.
- **What changes:** In Exercise 3, we took a sequence limit
  as $n \to \infty$ and factored $n$ out of the denominator.
  Here, we take a function limit as $x \to 4$ for a continuous
  real variable and rationalize the numerator to cancel the
  vanishing factor $x - 4$.
