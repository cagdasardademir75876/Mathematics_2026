## Question

Compute

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}.
$$

Explain why the highest-degree terms determine the result.

## Solution

We divide the numerator and denominator by the highest power
of $n$ in the denominator, which is $n^2$, to evaluate
the limit as $n \to \infty$.

### Computing the Limit

Divide every term in the numerator and denominator by $n^2$:

$$
\lim_{n\to\infty}\frac{4n^2-3n+1}{2n^2+5n-7}
= \lim_{n\to\infty}\frac{4 - \frac{3}{n} + \frac{1}{n^2}}{2 + \frac{5}{n} - \frac{7}{n^2}}
$$

As $n \to \infty$, each term with $n$ in the denominator
approaches $0$:

$$
\lim_{n\to\infty}\frac{3}{n} = 0, \quad
\lim_{n\to\infty}\frac{1}{n^2} = 0, \quad
\lim_{n\to\infty}\frac{5}{n} = 0, \quad
\lim_{n\to\infty}\frac{7}{n^2} = 0
$$

Substituting these limits gives:

$$
\frac{4 - 0 + 0}{2 + 0 - 0} = \frac{4}{2} = 2
$$

### Why the Highest-Degree Terms Determine the Result

Factoring out $n^2$ from both numerator and denominator gives:

$$
\frac{4n^2 - 3n + 1}{2n^2 + 5n - 7}
= \frac{n^2\left(4 - \frac{3}{n} + \frac{1}{n^2}\right)}
{n^2\left(2 + \frac{5}{n} - \frac{7}{n^2}\right)}
$$

For very large $n$, lower-degree terms like $-3n + 1$ or
$5n - 7$ grow much more slowly than $n^2$, so their ratios
to $n^2$ vanish ($\frac{c}{n^k} \to 0$ for $k \ge 1$).
Thus, for large $n$, the expression behaves like
$\frac{4n^2}{2n^2} = 2$, making the highest-degree terms
the dominant contributors to the limit.
