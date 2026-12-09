## Question

Check whether $w=(5,1)$ can be written as

$$
w=au+bv,
$$

where $u=(1,1)$ and $v=(2,-1)$. If so, find $a,b$, reconstruct $w$ from them, and explain the geometric meaning of the existence of such coefficients.

## Solution

We translate the vector equation $au + bv = w$ into a $2 \times 2$
linear system for the scalar weights $a$ and $b$, solve it, and
verify the reconstruction.

### 1. Solving for $a$ and $b$

Write $a(1, 1) + b(2, -1) = (5, 1)$ componentwise:

$$
\begin{cases}
a + 2b = 5, \\
a - b = 1
\end{cases}
$$

Subtract the second equation from the first:

$$
(a + 2b) - (a - b) = 5 - 1 \implies 3b = 4 \implies b = \frac{4}{3}
$$

Substitute $b = \frac{4}{3}$ into $a - b = 1$:

$$
a = 1 + \frac{4}{3} = \frac{7}{3}
$$

Yes, $w$ can be written as $w = \frac{7}{3}u + \frac{4}{3}v$.

### 2. Reconstructing $w$

Substitute $a = \frac{7}{3}$ and $b = \frac{4}{3}$ into $au + bv$:

$$
\frac{7}{3}(1, 1) + \frac{4}{3}(2, -1)
= \left(\frac{7}{3} + \frac{8}{3},\; \frac{7}{3} - \frac{4}{3}\right)
= \left(\frac{15}{3},\; \frac{3}{3}\right) = (5, 1) = w
$$

### 3. Geometric Meaning

Because $u = (1, 1)$ and $v = (2, -1)$ are not collinear, their directions
span the entire plane $\mathbb{R}^2$ as a skewed coordinate grid.
The unique pair $(a, b) = \left(\frac{7}{3}, \frac{4}{3}\right)$ means
we can reach the point $(5, 1)$ from the origin by moving $\frac{7}{3}$
steps along the direction of $u$ and $\frac{4}{3}$ steps along the
direction of $v$.
