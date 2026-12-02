## Question

Compute

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4},\qquad \lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}.
$$

Compare the two cases and formulate a general observation about the degrees of the polynomials in the numerator and denominator.

## Solution

We divide by the highest power of $n$ in each denominator
to compute both limits, then compare how numerator and
denominator growth rates interact as $n \to \infty$.

### First Limit: $\lim_{n\to\infty}\frac{3n+1}{n^2+4}$

Divide numerator and denominator by $n^2$:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
= \lim_{n\to\infty}\frac{\frac{3}{n} + \frac{1}{n^2}}{1 + \frac{4}{n^2}}
$$

As $n \to \infty$, $\frac{3}{n} \to 0$, $\frac{1}{n^2} \to 0$,
and $\frac{4}{n^2} \to 0$:

$$
\lim_{n\to\infty}\frac{3n+1}{n^2+4}
= \frac{0 + 0}{1 + 0} = 0
$$

### Second Limit: $\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}$

Divide numerator and denominator by $n^2$:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
= \lim_{n\to\infty}\frac{2n - \frac{1}{n}}{5 + \frac{1}{n^2}}
$$

As $n \to \infty$, $\frac{1}{n} \to 0$ and $\frac{1}{n^2} \to 0$,
while $2n \to \infty$:

$$
\lim_{n\to\infty}\frac{2n^3-n}{5n^2+1}
= \frac{\infty}{5} = \infty
$$

### Comparison and General Degree Observation

- In the first limit ($\deg P = 1 < \deg Q = 2$),
  the denominator grows faster than the numerator,
  pulling the fraction toward $0$.
- In the second limit ($\deg P = 3 > \deg Q = 2$),
  the numerator grows faster than the denominator,
  sending the fraction to $\infty$ (diverge to $+\infty$).

For two polynomials $P(n)$ of degree $p$ and $Q(n)$ of degree $q$
with leading coefficients $a_p \neq 0$ and $b_q \neq 0$:

- If $p < q$, then $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = 0$.
- If $p = q$, then $\lim_{n\to\infty}\frac{P(n)}{Q(n)} = \frac{a_p}{b_q}$.
- If $p > q$, then $\left|\frac{P(n)}{Q(n)}\right| \to \infty$
  (the sign follows $\frac{a_p}{b_q}$ as $n \to \infty$).
