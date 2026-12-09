## Question

Compare

$$
x^2+y^2=z^2
$$

and

$$
x^2+y^2=4.
$$

For each surface, describe the cross-sections $z=c$, $x=0$, and $y=0$, make a sketch, and explain why the radius of the cross-section depends on $z$ in the first case but is constant in the second.

## Solution

We slice both surfaces with horizontal planes $z = c$
and the coordinate planes $x = 0$ and $y = 0$ to compare
a double circular cone with a right circular cylinder.

### 1. $x^2 + y^2 = z^2$ (Circular Cone)

- **Cross-sections $z = c$:** Substituting $z = c$ gives
  $x^2 + y^2 = c^2$:
  - For $c \neq 0$: **circles** centered on the $z$-axis with radius $r = |c|$.
  - For $c = 0$: a **single point** at the origin $(0, 0, 0)$ ($r = 0$).
- **Cross-section $x = 0$ (in the $yz$-plane):**

$$
y^2 = z^2 \implies z = \pm y
$$

  Two **intersecting lines** passing through the origin.
- **Cross-section $y = 0$ (in the $xz$-plane):**

$$
x^2 = z^2 \implies z = \pm x
$$

  Two **intersecting lines** passing through the origin.

            z
            |   \     /
            |    \   /    <- radius grows linearly: r = |z|
    --------+-----'.'-----
            |    /   \
            |   /     \

### 2. $x^2 + y^2 = 4$ (Circular Cylinder)

- **Cross-sections $z = c$:** For every $c \in \mathbb{R}$,
  the cross-section is $x^2 + y^2 = 4$ in the plane $z = c$ —
  a **circle** of **constant radius $r = 2$** centered on the $z$-axis.
- **Cross-section $x = 0$ (in the $yz$-plane):**

$$
y^2 = 4 \implies y = \pm 2
$$

  Two **parallel vertical lines** in the $yz$-plane.
- **Cross-section $y = 0$ (in the $xz$-plane):**

$$
x^2 = 4 \implies x = \pm 2
$$

  Two **parallel vertical lines** in the $xz$-plane.

            z
            |   |     |
            |   |     |   <- constant radius r = 2
    --------+---+-----+---
            |   |     |
            |   |     |

### Why Radius Depends on $z$ in the Cone but Is Constant in the Cylinder

- In $x^2 + y^2 = z^2$, the height coordinate $z$ appears explicitly
  on the right-hand side, forcing the horizontal radius
  $\sqrt{x^2 + y^2} = |z|$ to change linearly with $z$.
- In $x^2 + y^2 = 4$, the variable $z$ **does not appear** in the equation,
  so $z$ is completely unconstrained: any point $(x, y)$ on the circle
  of radius $2$ can be translated vertically to any height $z$
  while keeping the same circle radius $2$.
