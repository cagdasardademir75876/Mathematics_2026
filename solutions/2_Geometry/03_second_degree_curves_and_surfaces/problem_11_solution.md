## Question

Compare

$$
x^2+y^2-z^2=1
$$

and

$$
x^2+y^2-z^2=-1.
$$

For several values $z=c$, check whether the cross-section exists and what its radius is. Based on this, describe qualitatively the difference between the surfaces and make sketches.

## Solution

We rearrange each equation into $x^2 + y^2 = r(c)^2$
for horizontal planes $z = c$ to examine whether a circular
cross-section exists at height $c$ and how its radius varies.

### 1. $x^2 + y^2 - z^2 = 1$ (Hyperboloid of One Sheet)

At $z = c$, the cross-section equation is:

$$
x^2 + y^2 = 1 + c^2
$$

- **$z = 0$:** $x^2 + y^2 = 1$ — exists, **circle of radius $r = 1$** (narrowest waist).
- **$z = \pm 1$:** $x^2 + y^2 = 2$ — exists, **circle of radius $r = \sqrt{2}$**.
- **$z = \pm 2$:** $x^2 + y^2 = 5$ — exists, **circle of radius $r = \sqrt{5}$**.

Because $1 + c^2 \ge 1 > 0$ for every $c \in \mathbb{R}$,
a circular cross-section exists at **all heights** $z = c$,
forming a **single connected tube** with a narrowest waist of radius $1$ at $z = 0$.

            z
            |   \       /
            |    )     (    <- single connected sheet
    --------+---(-------)---
            |    )     (    <- waist r = 1 at z = 0
            |   /       \

### 2. $x^2 + y^2 - z^2 = -1$ (Hyperboloid of Two Sheets)

At $z = c$, the cross-section equation is:

$$
x^2 + y^2 = c^2 - 1
$$

- **$z = 0$:** $x^2 + y^2 = -1$ — **does not exist** (empty).
- **$z = \pm \frac{1}{2}$:** $x^2 + y^2 = -\frac{3}{4}$ — **does not exist** (empty).
- **$z = \pm 1$:** $x^2 + y^2 = 0$ — exists, **single point** $(0, 0, \pm 1)$ ($r = 0$).
- **$z = \pm 2$:** $x^2 + y^2 = 3$ — exists, **circle of radius $r = \sqrt{3}$**.

There are **no points** in the gap $-1 < z < 1$.
The surface splits into **two separate bowl-like sheets**:
an upper sheet for $z \ge 1$ and a lower sheet for $z \le -1$.

            z
            |    \     /
            |     '._.'     <- upper sheet (z >= 1)
    --------+---------------  <- empty gap (-1 < z < 1)
            |     .-'-.
            |    /     \    <- lower sheet (z <= -1)
