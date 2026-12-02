## Question

Compute

$$
\lim_{n\to\infty}\left(1+\frac1n\right)^n.
$$

Calculate several values for increasing $n$ and compare the observed behavior with the value of the limit. Explain why a few values do not constitute a proof.

## Solution

By definition, this limit is Euler's number $e$; evaluating
concrete terms shows slow upward growth toward a finite
ceiling while highlighting why finite samples cannot prove a limit.

### Value of the Limit

By definition of Euler's number:

$$
\lim_{n\to\infty}\left(1+\frac{1}{n}\right)^n = e \approx 2.7182818\ldots
$$

### Sample Values for Increasing $n$

Let $a_n = \left(1 + \frac{1}{n}\right)^n$:

- **$n = 1$:** $a_1 = \left(1 + 1\right)^1 = 2$
- **$n = 2$:** $a_2 = \left(1 + 0.5\right)^2 = (1.5)^2 = 2.25$
- **$n = 10$:** $a_{10} = (1.1)^{10} \approx 2.59374$
- **$n = 100$:** $a_{100} = (1.01)^{100} \approx 2.70481$
- **$n = 1000$:** $a_{1000} = (1.001)^{1000} \approx 2.71692$

Comparing the values with $e \approx 2.71828$:
the sequence increases steadily as $n$ grows,
approaching $e$ from below rather slowly (even at $n = 1000$,
it is still about $0.00136$ below $e$).

### Why a Few Values Do Not Constitute a Proof

- A limit as $n \to \infty$ describes behavior for **all** sufficiently
  large $n$, whereas any finite list of examples covers only a tiny
  initial segment of the sequence.
- Concrete values cannot show whether the sequence keeps rising
  past a finite number, levels off at a slightly different constant,
  or behaves unexpectedly at much larger scales (such as $n = 10^{100}$).
- A formal proof requires analytical arguments (such as showing
  monotonicity and boundedness above, or using the binomial
  expansion) rather than numerical experimentation alone.
