## Question

Find the projection of $u=(4,2)$ onto the direction $v=(1,1)$. Then compute

$$
r=u-\mathrm{proj}_v\,u
$$

and verify that $r\cdot v=0$. Explain this result geometrically.

## Solution

We use the orthogonal projection formula $\mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v}v$
to find the shadow of $u$ along $v$, then subtract it from $u$ to
isolate the orthogonal residual vector $r$.

### 1. Computing $\mathrm{proj}_v\,u$

Compute the dot products $u \cdot v$ and $v \cdot v$:

$$
u \cdot v = 4(1) + 2(1) = 6, \qquad v \cdot v = 1^2 + 1^2 = 2
$$

Substitute into the projection formula:

$$
\mathrm{proj}_v\,u = \frac{6}{2}(1, 1) = 3(1, 1) = (3, 3)
$$

### 2. Computing $r = u - \mathrm{proj}_v\,u$ and Verifying $r \cdot v = 0$

Subtract $\mathrm{proj}_v\,u = (3, 3)$ from $u = (4, 2)$:

$$
r = (4, 2) - (3, 3) = (1, -1)
$$

Check perpendicularity with $v = (1, 1)$:

$$
r \cdot v = 1(1) + (-1)(1) = 1 - 1 = 0
$$

### 3. Geometric Explanation

Dropping a perpendicular from the tip of $u$ onto the line spanned
by $v$ lands at the tip of $\mathrm{proj}_v\,u = (3, 3)$. The residual
$r = u - \mathrm{proj}_v\,u = (1, -1)$ is the perpendicular segment
connecting that foot on the line to the tip of $u$, forming a right
triangle with legs $\mathrm{proj}_v\,u$ (parallel to $v$) and $r$
(perpendicular to $v$) and hypotenuse $u$.
