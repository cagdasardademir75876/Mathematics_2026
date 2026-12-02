## Question

Compare

$$
z=x^2+y^2
$$

and

$$
z=x^2-y^2.
$$

For each surface, describe the cross-sections $x=0$, $y=0$, and $z=c$, then make a qualitative sketch.

## Solution

We slice both surfaces with the coordinate planes $x = 0$, $y = 0$,
and horizontal planes $z = c$ to contrast a bowl-shaped
circular paraboloid with a saddle-shaped hyperbolic paraboloid.

### 1. $z = x^2 + y^2$ (Circular / Elliptic Paraboloid)

- **Cross-section $x = 0$:** $z = y^2$ — an **upward-opening parabola**
  in the $yz$-plane with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$:** $z = x^2$ — an **upward-opening parabola**
  in the $xz$-plane with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$:** $x^2 + y^2 = c$:
  - For $c > 0$: **circles** of radius $\sqrt{c}$ growing wider with height.
  - For $c = 0$: a single **point** at the origin $(0, 0, 0)$.
  - For $c < 0$: **empty** (no real points below $z = 0$).

            z
            |   .-------.
            |  (         )  <- circles for z = c > 0
            |   '-------'
            |    \     /
            |     \   /     <- parabolas in x=0, y=0
            |      '.'
    --------+-------0-------

### 2. $z = x^2 - y^2$ (Hyperbolic Paraboloid / Saddle)

- **Cross-section $x = 0$:** $z = -y^2$ — a **downward-opening parabola**
  in the $yz$-plane with vertex at $(0, 0, 0)$.
- **Cross-section $y = 0$:** $z = x^2$ — an **upward-opening parabola**
  in the $xz$-plane with vertex at $(0, 0, 0)$.
- **Cross-sections $z = c$:** $x^2 - y^2 = c$:
  - For $c > 0$: **hyperbolas** opening along the $x$-axis.
  - For $c = 0$: two **intersecting lines** $y = \pm x$.
  - For $c < 0$: **hyperbolas** opening along the $y$-axis.

            z
            |   \       /
            |    '.   .'    <- curves up along x (y=0)
            |     .-*-.
            |    /     \    <- curves down along y (x=0)
            |   /       \
    --------+---------------
