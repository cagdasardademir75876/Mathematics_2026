## Question

A certain surface has the following properties:
- the cross-section $z=0$ is a point,
- for $z>0$, the cross-sections $z=\mathrm{const}$ are circles with increasing radius,
- vertical cross-sections through the $Oz$ axis are parabolas.

Propose a simple equation for such a surface and justify your choice.

## Solution

We combine the horizontal circle condition $x^2 + y^2 = r(z)^2$
with the parabolic profile condition in vertical planes through $Oz$
to construct an algebraic equation from its geometric properties.

### Proposed Equation

$$
z = x^2 + y^2
$$

(a circular paraboloid opening upward with vertex at the origin).

### Justification of All Three Properties

1. **Cross-section $z = 0$ is a single point:**
   Setting $z = 0$ gives $x^2 + y^2 = 0$.
   Over the real numbers, the only solution is $(x, y, z) = (0, 0, 0)$,
   which is a single point.

2. **For $z > 0$, horizontal slices $z = c$ are circles with increasing radius:**
   Setting $z = c > 0$ gives:

$$
x^2 + y^2 = c
$$

   This is a circle centered on the $z$-axis with radius $r(c) = \sqrt{c}$.
   Since $\sqrt{c}$ is strictly increasing for $c > 0$,
   the circle radius grows as $z$ increases (and for $z < 0$ the slice is empty).

3. **Vertical cross-sections through the $Oz$ axis are parabolas:**
   Any vertical plane containing the $Oz$ axis can be parametrized
   by $(x, y) = (t\cos\alpha,\, t\sin\alpha)$ for a fixed angle $\alpha$.
   Substituting into $z = x^2 + y^2$ yields:

$$
z = t^2(\cos^2\alpha + \sin^2\alpha) = t^2
$$

   In every vertical plane through $Oz$ (including the coordinate planes
   $x = 0$ where $z = y^2$ and $y = 0$ where $z = x^2$),
   the cross-section is an upward-opening parabola.
