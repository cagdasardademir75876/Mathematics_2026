## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

We translate each geometric property of the cross-sections into
algebraic conditions on $x$, $y$, and $z$ to construct the simplest
matching surface equation.

### 1. Proposed Equation

$$
z = x^2 + y^2
$$

### 2. Justification of Each Property

- **Cross-section at $z = 0$ is a single point:**
  Setting $z = 0$ yields $x^2 + y^2 = 0$. Since $x^2 \ge 0$ and
  $y^2 \ge 0$ for real $x, y$, the only solution is $(x, y, z) = (0, 0, 0)$,
  a single point at the origin.
- **Horizontal cross-sections for $z = c > 0$ are circles with increasing radius:**
  Setting $z = c > 0$ yields $x^2 + y^2 = c$, which is a circle
  centered on the $z$-axis with radius $r(c) = \sqrt{c}$.
  As $c > 0$ increases, $r(c) = \sqrt{c}$ strictly increases
  (and for $c < 0$, $x^2 + y^2 = c < 0$ has no real points).
- **Vertical cross-sections through the $Oz$ axis are parabolas:**
  Any vertical plane containing the $z$-axis can be parameterized
  by $(x, y) = (u \cos\theta, u \sin\theta)$ for a fixed angle $\theta$
  and signed radial coordinate $u \in \mathbb{R}$. Substituting into
  $z = x^2 + y^2$ gives:

$$
z = u^2(\cos^2\theta + \sin^2\theta) = u^2
$$

  (In particular, for $x = 0$ we get $z = y^2$, and for $y = 0$ we get
  $z = x^2$.) Every vertical slice through the $z$-axis is a parabola
  opening upward from the origin.
