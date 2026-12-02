## Question

Analyze

$$
\left(\frac23\right)^n,\qquad \left(\frac32\right)^n,\qquad (-1)^n,\qquad \frac{(-1)^n}{n}.
$$

For each sequence, describe the type of behavior and justify your answer.

## Solution

We examine each sequence as $n \to \infty$ by checking whether
its terms settle toward a single finite value, grow unboundedly,
or bounce between distinct values without converging.

### 1. $\left(\frac{2}{3}\right)^n$ — Convergent to $0$ (Monotonic Decay)

Since $0 < \frac{2}{3} < 1$, repeated multiplication by $\frac{2}{3}$
shrinks the terms steadily toward $0$:

$$
\lim_{n\to\infty}\left(\frac{2}{3}\right)^n = 0
$$

It is strictly decreasing and bounded below by $0$, so it converges to $0$.

### 2. $\left(\frac{3}{2}\right)^n$ — Divergent to $+\infty$ (Unbounded Growth)

Since $\frac{3}{2} > 1$, repeated multiplication by $\frac{3}{2}$
makes the terms grow without bound as $n$ increases:

$$
\lim_{n\to\infty}\left(\frac{3}{2}\right)^n = +\infty
$$

Because it grows larger than any real number for sufficiently large $n$,
the sequence diverges (to $+\infty$).

### 3. $(-1)^n$ — Divergent by Bounded Oscillation

For even $n$, $(-1)^n = 1$; for odd $n$, $(-1)^n = -1$.
The sequence alternates forever between $-1$ and $1$ without
approaching any single limit $L$:

- Even subsequence: $a_{2k} = 1 \to 1$
- Odd subsequence: $a_{2k+1} = -1 \to -1$

Because two subsequences have different limits ($1 \neq -1$),
the limit does not exist, so the sequence diverges (oscillates).

### 4. $\frac{(-1)^n}{n}$ — Convergent to $0$ (Damped Oscillation)

Although the sign alternates between $+1$ and $-1$ on every step,
the magnitude shrinks to $0$ as $n \to \infty$:

$$
\left|\frac{(-1)^n}{n}\right| = \frac{1}{n} \xrightarrow{n\to\infty} 0
$$

By the squeeze theorem ($-\frac{1}{n} \le \frac{(-1)^n}{n} \le \frac{1}{n}$),

$$
\lim_{n\to\infty}\frac{(-1)^n}{n} = 0
$$

Thus, oscillation around a limit still allows convergence
when the oscillation amplitude decays to $0$.
