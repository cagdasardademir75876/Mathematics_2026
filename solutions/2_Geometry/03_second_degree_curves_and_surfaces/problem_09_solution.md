## Question

Consider

$$
\frac{x^2}{9}+\frac{y^2}{4}+\frac{z^2}{16}=1.
$$

Give the semiaxis lengths, describe the cross-section $z=0$, and explain how the cross-sections $z=c$ change for $|c|<4$.

## Solution

We read the three semiaxes from the denominators of the ellipsoid
and slice the surface with horizontal planes $z = c$ to see how
the 2D cross-sections vary with height.

### Semiaxis Lengths

Comparing with $\frac{x^2}{a^2} + \frac{y^2}{b^2} + \frac{z^2}{c_0^2} = 1$:

- **Semiaxis along $x$:** $a = \sqrt{9} = 3$
- **Semiaxis along $y$:** $b = \sqrt{4} = 2$
- **Semiaxis along $z$:** $c_0 = \sqrt{16} = 4$

### Cross-Section $z = 0$

Setting $z = 0$ gives:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1
$$

In the $xy$-plane, this is the largest horizontal **ellipse**,
centered at $(0, 0, 0)$ with semiaxes $a = 3$ (along $x$)
and $b = 2$ (along $y$).

### Behavior of Cross-Sections $z = c$ for $|c| < 4$

For a fixed height $z = c$ with $|c| < 4$:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1 - \frac{c^2}{16}
$$

Let $k = 1 - \frac{c^2}{16} > 0$. Dividing both sides by $k$ gives:

$$
\frac{x^2}{9k} + \frac{y^2}{4k} = 1
$$

- Every slice for $|c| < 4$ is an **ellipse** in the plane $z = c$
  centered at $(0, 0, c)$, with semiaxes
  $a(c) = 3\sqrt{1 - \frac{c^2}{16}}$ and $b(c) = 2\sqrt{1 - \frac{c^2}{16}}$.
- Because both semiaxes scale by the same factor $\sqrt{k}$,
  every slice keeps the same $3:2$ aspect ratio.
- As $|c|$ increases from $0$ toward $4$, $k$ decreases smoothly
  from $1$ to $0$, so the ellipses shrink and collapse to
  single tangent points $(0, 0, \pm 4)$ at $|c| = 4$
  (and are empty for $|c| > 4$).
