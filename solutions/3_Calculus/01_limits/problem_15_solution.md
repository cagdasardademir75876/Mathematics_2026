## Question

Consider the two equations:

$$
4x^2+9y^2-8x+36y+4=0,
$$

$$
4x^2+y^2=z^2.
$$

For the first equation, reduce it to canonical form, recognize the curve, give its most important features, and make a sketch.

For the second equation, do not begin by using a ready-made name for the surface. First describe the cross-sections $z=c$ and the cross-sections by the planes $x=0$ and $y=0$, paying attention to the different scales along the axes. Only then identify the surface and make a sketch.

## Solution

We complete the square to put the first equation into canonical
form, and analyze cross-sections along different axis scales
before naming the second surface.

### 1. First Equation: $4x^2 + 9y^2 - 8x + 36y + 4 = 0$

#### Canonical Form and Curve Type

Group $x$-terms and $y$-terms and move $+4$ to the right:

$$
4(x^2 - 2x) + 9(y^2 + 4y) = -4
$$

Complete the square inside each parenthesis
(adding $4 \cdot 1 = 4$ and $9 \cdot 4 = 36$ to the right):

$$
4(x^2 - 2x + 1) + 9(y^2 + 4y + 4) = -4 + 4 + 36
$$

$$
4(x - 1)^2 + 9(y + 2)^2 = 36
$$

Divide both sides by $36$:

$$
\frac{(x - 1)^2}{9} + \frac{(y + 2)^2}{4} = 1
$$

This is an **ellipse** in canonical form.

#### Key Features and Sketch

- **Center:** $(1, -2)$
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ along the $x$-direction
  and $b = \sqrt{4} = 2$ along the $y$-direction.
- **Extreme / axis-aligned points from center:**
  left/right at $(-2, -2)$ and $(4, -2)$;
  bottom/top at $(1, -4)$ and $(1, 0)$.

              y
              |    _.-""""""-._
            0 +  .'      *     '.
              | /        |       \
      --------+----------+--------+---x
           -2 | *----*---+---*----*
              | \   -2   |   4   /
           -4 +  '._     *     _.'
              |     '-.......-'
              |         -2

### 2. Second Equation: $4x^2 + y^2 = z^2$

#### Cross-Sections $z = c$

Setting $z = c$ gives:

$$
4x^2 + y^2 = c^2
$$

Divide by $c^2$ (for $c \neq 0$) to see the scaling:

$$
\frac{x^2}{(c/2)^2} + \frac{y^2}{c^2} = 1
$$

- For $c = 0$: $4x^2 + y^2 = 0 \implies (x, y, z) = (0, 0, 0)$,
  a **single point** at the origin.
- For $c \neq 0$: **ellipses** in the horizontal plane $z = c$
  centered at $(0, 0, c)$, with $x$-semiaxis $\frac{|c|}{2}$
  and $y$-semiaxis $|c|$. Because the $x$-coefficient is $4$ while
  the $y$-coefficient is $1$, each horizontal slice is twice as wide
  along $y$ as it is along $x$.

#### Cross-Sections by $x = 0$ and $y = 0$

- **Plane $x = 0$ ($yz$-plane):** Substituting $x = 0$ gives
  $y^2 = z^2$, so $z = \pm y$. This is a pair of **intersecting lines**
  at $\pm 45^\circ$ slopes in the $yz$-plane.
- **Plane $y = 0$ ($xz$-plane):** Substituting $y = 0$ gives
  $4x^2 = z^2$, so $z = \pm 2x$. This is a pair of **intersecting lines**
  passing through the origin with steeper slopes $\pm 2$ in the $xz$-plane
  (because $|z|$ grows twice as fast with $|x|$ as with $|y|$).

#### Surface Identification and Sketch

Because horizontal slices are **ellipses** whose semiaxes scale
linearly with $|z|$ from a single point at $(0, 0, 0)$ (with unequal
scaling along $x$ and $y$), and vertical slices through the origin
are pairs of intersecting lines, the surface is an **elliptic cone**
with vertex at $(0, 0, 0)$ and axis along the $z$-axis.

            z
            |   \       /
            |    \  *  /    <- elliptic slice (wider in y than x)
    --------+-----'.*.'-----
            |    /     \
            |   /       \
