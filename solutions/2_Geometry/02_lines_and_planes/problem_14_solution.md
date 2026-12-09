## Question

From the point $P=(0,0,1)$, two lines are drawn with direction vectors

$$
v_1=(2,1,-1),\qquad v_2=(2,1,0).
$$

For each line, analyze its position relative to the plane $z=0$.

For the line that intersects the plane, find the intersection point. For the other line, explain how you can recognize parallelism without solving an equation.

## Solution

We compare each line's direction vector against the normal vector
$\mathbf{n} = (0, 0, 1)$ of the plane $z = 0$ to distinguish
a transverse intersection from strict parallelism.

### 1. First Line: $L_1$ with $\mathbf{v}_1 = (2, 1, -1)$

Write the parametric equation of $L_1$ through $P = (0, 0, 1)$:

$$
(x, y, z) = (0, 0, 1) + t(2, 1, -1) = (2t,\; t,\; 1 - t)
$$

Since $\mathbf{n} \cdot \mathbf{v}_1 = (0, 0, 1) \cdot (2, 1, -1) = -1 \neq 0$,
$L_1$ is not parallel to the plane and intersects $z = 0$ at a unique point.
Set $z = 0$:

$$
1 - t = 0 \implies t = 1
$$

Substitute $t = 1$ to find the intersection point:

$$
(x, y, z) = (2(1),\; 1,\; 1 - 1) = (2, 1, 0)
$$

### 2. Second Line: $L_2$ with $\mathbf{v}_2 = (2, 1, 0)$

Write the parametric equation of $L_2$ through $P = (0, 0, 1)$:

$$
(x, y, z) = (0, 0, 1) + s(2, 1, 0) = (2s,\; s,\; 1)
$$

Along $L_2$, the $z$-coordinate stays constant at $z = 1 \neq 0$, so
$L_2$ is **strictly parallel** to the plane $z = 0$ and never intersects it.

### 3. Recognizing Parallelism Without Solving an Equation

- **Geometric dot-product test:** The plane $z = 0$ is horizontal with
  normal vector $\mathbf{n} = (0, 0, 1)$. Because
  $\mathbf{n} \cdot \mathbf{v}_2 = 0 \cdot 2 + 0 \cdot 1 + 1 \cdot 0 = 0$,
  the direction vector $\mathbf{v}_2$ is perpendicular to the normal
  vector—meaning $L_2$ moves purely horizontally with zero vertical
  component ($\Delta z = 0$).
- **Starting height check:** Since $L_2$ starts at $P = (0, 0, 1)$ at
  height $z = 1 \neq 0$ and its height never changes, it remains at
  constant distance $1$ above the plane $z = 0$ forever.
