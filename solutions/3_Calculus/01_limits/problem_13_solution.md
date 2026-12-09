## Question

Given the sphere

$$x^2+y^2+z^2=25$$

and the plane $z=3$, find the equation of the intersection curve and its radius. Then describe what happens for $z=c$ depending on $c$.

## Solution

We substitute $z = 3$ into the sphere equation to find the circle of
intersection at height $3$, and then generalize to an arbitrary
horizontal plane $z = c$ to classify all possible intersections.

### 1. Intersection at $z = 3$

Substitute $z = 3$ into $x^2 + y^2 + z^2 = 25$:

$$x^2 + y^2 + 3^2 = 25$$

$$x^2 + y^2 + 9 = 25 \implies x^2 + y^2 = 16$$

- **Equation of the intersection curve:**

$$\begin{cases} x^2 + y^2 = 16, \\ z = 3 \end{cases}$$

- **Geometric shape and radius:** A **circle** in the plane $z = 3$,
  centered at $(0, 0, 3)$, with radius $r = \sqrt{16} = 4$.

### 2. General Case: Plane $z = c$ Depending on $c$

Substitute $z = c$ into $x^2 + y^2 + z^2 = 25$:

$$x^2 + y^2 = 25 - c^2$$

Since the sphere has radius $R = 5$, the outcome depends on comparing
$\vert{}c\vert{}$ with $5$:

- **$\vert{}c\vert{} < 5$ ($-5 < c < 5$):** Here $25 - c^2 > 0$. The plane cuts
  through the interior of the sphere, producing a **circle** in the
  plane $z = c$ centered at $(0, 0, c)$ with radius
  $r(c) = \sqrt{25 - c^2}$ (largest at the equator $c = 0$ with $r = 5$,
  shrinking smoothly as $\vert{}c\vert{} \to 5$).
- **$\vert{}c\vert{} = 5$ ($c = 5$ or $c = -5$):** Here $25 - c^2 = 0$, so
  $x^2 + y^2 = 0$. The plane is **tangent** to the sphere and
  intersects it at a **single point**: the north pole $(0, 0, 5)$ or
  the south pole $(0, 0, -5)$.
- **$\vert{}c\vert{} > 5$ ($c > 5$ or $c < -5$):** Here $25 - c^2 < 0$. Because
  $x^2 + y^2 \ge 0$ for all real $x, y$, there are **no real solutions**—the
  plane misses the sphere completely (empty intersection).
