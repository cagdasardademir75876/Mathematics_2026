## Question

Given the sphere

$$
x^2+y^2+z^2=25
$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

We substitute the plane equation $z = c$ into the sphere
$x^2 + y^2 + z^2 = 25$ and examine the sign of the remaining
right-hand side $25 - c^2$.

### Intersection with $z = 3$

Substitute $z = 3$ into $x^2 + y^2 + z^2 = 25$:

$$
x^2 + y^2 + 3^2 = 25
$$

$$
x^2 + y^2 + 9 = 25
$$

$$
x^2 + y^2 = 16
$$

- **Equation of the intersection curve in $\mathbb{R}^3$:**

$$
\begin{cases}
x^2 + y^2 = 16, \\
z = 3.
\end{cases}
$$

- **Shape and radius:** A **circle** in the horizontal plane $z = 3$,
  centered at $(0, 0, 3)$ with radius $r = \sqrt{16} = 4$.

### General Behavior for $z = c$ Depending on $c$

For an arbitrary horizontal plane $z = c$, substituting into the sphere gives:

$$
x^2 + y^2 = 25 - c^2
$$

- **$|c| < 5$ (i.e., $-5 < c < 5$):** Since $25 - c^2 > 0$, the plane
  cuts through the interior of the sphere in a **circle** centered at
  $(0, 0, c)$ of radius:

$$
r(c) = \sqrt{25 - c^2}
$$

  The circle is widest at the equator $c = 0$ ($r = 5$) and shrinks
  as $|c|$ approaches $5$.
- **$|c| = 5$ (i.e., $c = 5$ or $c = -5$):** Since $25 - c^2 = 0$, the plane
  is **tangent** to the sphere at a **single point**:
  the north pole $(0, 0, 5)$ or south pole $(0, 0, -5)$.
- **$|c| > 5$ (i.e., $c > 5$ or $c < -5$):** Since $25 - c^2 < 0$, the plane
  lies completely outside the sphere and the intersection is **empty**.
