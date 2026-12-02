## Question

Find $a$ so that

$$
f(x)=
\begin{cases}
ax+1,&x<2, \\
x^2-1,&x\ge2
\end{cases}
$$

is continuous at $x=2$. Explicitly compare the left-hand limit, right-hand limit, and function value.

## Solution

For $f(x)$ to be continuous at $x = 2$, the left-hand limit,
right-hand limit, and function value at $x = 2$ must all be equal:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^+} f(x) = f(2)
$$

### Evaluating the Three Quantities at $x = 2$

- **Left-hand limit ($x \to 2^-$):** For $x < 2$, we use $f(x) = ax + 1$:

$$
\lim_{x\to 2^-} f(x) = \lim_{x\to 2^-} (ax + 1) = 2a + 1
$$

- **Right-hand limit ($x \to 2^+$):** For $x > 2$, we use $f(x) = x^2 - 1$:

$$
\lim_{x\to 2^+} f(x) = \lim_{x\to 2^+} (x^2 - 1) = 2^2 - 1 = 3
$$

- **Function value ($f(2)$):** Since $x \ge 2$ uses $x^2 - 1$:

$$
f(2) = 2^2 - 1 = 3
$$

### Finding $a$ and Comparing All Three

Equating the left-hand limit to the right-hand limit and $f(2)$:

$$
2a + 1 = 3
$$

$$
2a = 2 \implies a = 1
$$

When $a = 1$:

- **Left-hand limit:** $\lim_{x\to 2^-} f(x) = 2(1) + 1 = 3$
- **Right-hand limit:** $\lim_{x\to 2^+} f(x) = 3$
- **Function value:** $f(2) = 3$

All three quantities equal $3$, so $f(x)$ is continuous at $x = 2$
for $a = 1$. If $a \neq 1$, then $2a + 1 \neq 3$, so the left-hand
limit disagrees with $\lim_{x\to 2^+} f(x)$ and $f(2)$, creating
a jump discontinuity at $x = 2$.
