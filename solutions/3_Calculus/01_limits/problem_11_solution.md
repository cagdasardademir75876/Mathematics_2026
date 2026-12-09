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

Setting $z = c$ rewrites each equation as $x^2 + y^2 = r(c)^2$,
allowing us to see at which heights circular cross-sections exist
and whether the surface stays connected or splits into two pieces.

### 1. First Surface: $x^2 + y^2 - z^2 = 1$

For $z = c$, the cross-section is $x^2 + y^2 = 1 + c^2$:

- **$c = 0$:** $x^2 + y^2 = 1$ — circle of radius $r = 1$ (minimum waist).
- **$c = \pm 1$:** $x^2 + y^2 = 2$ — circle of radius $r = \sqrt{2}$.
- **$c = \pm 2$:** $x^2 + y^2 = 5$ — circle of radius $r = \sqrt{5}$.

Because $1 + c^2 \ge 1 > 0$ for **every** $c \in \mathbb{R}$, a circular
cross-section exists at every height. The surface is a single
connected waisted tube (**hyperboloid of one sheet**).

            z
            |  \       /
            |   )     (    <- narrowest at z = 0 (r = 1), widens both ways
    --------+--(-------)--
            |   )     (
            |  /       \

### 2. Second Surface: $x^2 + y^2 - z^2 = -1$

For $z = c$, the cross-section is $x^2 + y^2 = c^2 - 1$:

- **$c = 0$:** $x^2 + y^2 = -1$ — **does not exist** (empty).
- **$c = \pm \frac{1}{2}$:** $x^2 + y^2 = -\frac{3}{4}$ — **does not exist** (empty).
- **$c = \pm 1$:** $x^2 + y^2 = 0$ — **single point** $(0, 0, 1)$ and $(0, 0, -1)$ ($r = 0$).
- **$c = \pm 2$:** $x^2 + y^2 = 3$ — circle of radius $r = \sqrt{3}$.

No points exist in the gap $-1 < z < 1$. The surface consists of
**two separate bowls** (**hyperboloid of two sheets**), one for
$z \ge 1$ and one for $z \le -1$.

            z
            |  \       /
            |   '.___.'    <- upper sheet (z >= 1)
            |      1
    --------+--------------
            |     -1
            |   .-"""-.    <- lower sheet (z <= -1)
            |  /       \
