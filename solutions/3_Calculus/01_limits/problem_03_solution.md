## Question

Compute

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right).
$$

Use the conjugate expression and explain why this transformation removes the difficulty.

## Solution

Direct substitution gives an $\infty - \infty$ indeterminate form,
so we multiply and divide by the conjugate expression
$\sqrt{n^2+5n} + n$ to simplify algebraically.

### Computing the Limit with the Conjugate

Multiply by $\frac{\sqrt{n^2+5n}+n}{\sqrt{n^2+5n}+n}$ and apply
$(A - B)(A + B) = A^2 - B^2$:

$$
\lim_{n\to\infty}\left(\sqrt{n^2+5n}-n\right)
= \lim_{n\to\infty}\frac{\left(\sqrt{n^2+5n}-n\right)\left(\sqrt{n^2+5n}+n\right)}{\sqrt{n^2+5n}+n}
$$

$$
= \lim_{n\to\infty}\frac{(n^2+5n)-n^2}{\sqrt{n^2+5n}+n}
= \lim_{n\to\infty}\frac{5n}{\sqrt{n^2+5n}+n}
$$

Factor $n$ out of the denominator (for $n > 0$, $\sqrt{n^2} = n$):

$$
\sqrt{n^2+5n}+n
= \sqrt{n^2\left(1+\frac{5}{n}\right)}+n
= n\left(\sqrt{1+\frac{5}{n}}+1\right)
$$

Cancel $n$ from numerator and denominator and take $n \to \infty$:

$$
\lim_{n\to\infty}\frac{5n}{n\left(\sqrt{1+\frac{5}{n}}+1\right)}
= \lim_{n\to\infty}\frac{5}{\sqrt{1+\frac{5}{n}}+1}
= \frac{5}{\sqrt{1+0}+1} = \frac{5}{2}
$$

### Why the Conjugate Removes the Difficulty

In the original expression $\sqrt{n^2+5n} - n$, both terms grow
without bound as $n \to \infty$, creating a tug-of-war of type
$\infty - \infty$ where the leading $n$ terms cancel out.
Multiplying by the conjugate eliminates the square root in the
numerator via the difference of squares, exposing the true
net growth $5n$ in the numerator while turning the denominator
into a positive sum $\sqrt{n^2+5n} + n$ that grows like $2n$,
turning the limit into a standard ratio of comparable growth rates.
