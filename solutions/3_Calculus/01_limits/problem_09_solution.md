## Question

Analyze the left-hand and right-hand limits of

$$
f(x)=\frac1{x-2}
$$

as $x\to2$. Does the two-sided limit exist? Interpret the result on a sketch of the graph and identify the vertical asymptote.

## Solution

We examine $f(x) = \frac{1}{x - 2}$ as $x$ approaches $2$
from the left ($x \to 2^-$) and from the right ($x \to 2^+$),
then check whether both sides agree.

### Left-Hand and Right-Hand Limits

- **Left-hand limit ($x \to 2^-$):** As $x$ approaches $2$ from
  below ($x < 2$), $x - 2$ is negative and approaches $0^-$,
  while the numerator is positive ($1$):

$$
\lim_{x\to 2^-}\frac{1}{x-2} = -\infty
$$

- **Right-hand limit ($x \to 2^+$):** As $x$ approaches $2$ from
  above ($x > 2$), $x - 2$ is positive and approaches $0^+$,
  while the numerator is positive ($1$):

$$
\lim_{x\to 2^+}\frac{1}{x-2} = +\infty
$$

### Two-Sided Limit and Vertical Asymptote

- **Existence of the two-sided limit:** $\lim_{x\to 2} f(x)$
  **does not exist**, because the left-hand limit ($-\infty$)
  and the right-hand limit ($+\infty$) do not match.
- **Vertical asymptote:** Because at least one one-sided limit
  at $x = 2$ is infinite ($\pm\infty$), the vertical line

$$
x = 2
$$

  is a **vertical asymptote** of the graph of $f(x)$.

### Graph Sketch Interpretation

            y
            |         |  /  (x -> 2+, y -> +inf)
            |         | /
    --------+---------+-/------- x
           /          |2
          /  (x -> 2-,|
         /  y -> -inf)|

For $x$ slightly less than $2$, the graph drops sharply toward
$-\infty$ along the vertical line $x = 2$; for $x$ slightly
greater than $2$, the graph rises sharply toward $+\infty$
along the same vertical line $x = 2$.
