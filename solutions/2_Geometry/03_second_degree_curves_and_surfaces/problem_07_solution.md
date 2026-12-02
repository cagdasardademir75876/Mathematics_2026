## Question

Determine the type of object described by:

1. $4x^2+9y^2=36$,
2. $x^2-y^2=1$,
3. $x^2-4y=0$,
4. $x^2+y^2+1=0$.

In the last case, explain why there are no real points.

## Solution

We rewrite each equation into standard canonical form
to identify its geometric type and check whether real solutions exist.

### 1. $4x^2 + 9y^2 = 36$

Divide both sides by $36$:

$$
\frac{x^2}{9} + \frac{y^2}{4} = 1
$$

Both squared terms have positive coefficients with unequal denominators,
so this is an **ellipse** centered at $(0, 0)$
with semiaxes $a = 3$ (along $x$) and $b = 2$ (along $y$).

### 2. $x^2 - y^2 = 1$

Written as

$$
\frac{x^2}{1} - \frac{y^2}{1} = 1,
$$

this is the difference of two squared terms equal to $1$,
which describes a **hyperbola** (an equilateral/rectangular hyperbola)
centered at $(0, 0)$ with vertices at $(\pm 1, 0)$
and asymptotes $y = \pm x$.

### 3. $x^2 - 4y = 0$

Rewrite the equation by isolating the linear term:

$$
x^2 = 4y \quad \left(\text{or } y = \frac{1}{4}x^2\right)
$$

Only $x$ is squared while $y$ is linear,
so this is a **parabola** with vertex at $(0, 0)$,
symmetric about the $y$-axis, opening upward.

### 4. $x^2 + y^2 + 1 = 0$

Rewrite as:

$$
x^2 + y^2 = -1
$$

This describes the **empty set** (no real geometric object).
For any real coordinates $(x, y) \in \mathbb{R}^2$,
squares of real numbers are non-negative:

$$
x^2 \ge 0 \quad \text{and} \quad y^2 \ge 0 \implies x^2 + y^2 \ge 0
$$

Because $x^2 + y^2$ cannot be negative,
there are no real points satisfying $x^2 + y^2 = -1$.
