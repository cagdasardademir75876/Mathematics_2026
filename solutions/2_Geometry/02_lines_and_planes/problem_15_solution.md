## Question

Let

$$
L:p+tv,\qquad \Pi:n\cdot x=d.
$$

State the conditions distinguishing the three cases: one intersection point, parallel with no common points, and the line contained in the plane. Then illustrate each case with your own simple numerical example.

## Solution

Substituting $\mathbf{x} = \mathbf{p} + t\mathbf{v}$ into the plane
equation $\mathbf{n} \cdot \mathbf{x} = d$ yields the scalar linear
equation:

$$
(\mathbf{n} \cdot \mathbf{v})\,t = d - \mathbf{n} \cdot \mathbf{p}
$$

The three geometric positions correspond directly to whether
$\mathbf{n} \cdot \mathbf{v}$ and $d - \mathbf{n} \cdot \mathbf{p}$ vanish.

### 1. Summary of the Three Cases

- **Case 1 — One intersection point (line crosses the plane):**
  - **Condition:** $\mathbf{n} \cdot \mathbf{v} \neq 0$ (the direction
    vector $\mathbf{v}$ is not perpendicular to the normal $\mathbf{n}$).
  - **Consequence:** There is a unique parameter value
    $t = \frac{d - \mathbf{n} \cdot \mathbf{p}}{\mathbf{n} \cdot \mathbf{v}}$
    giving a single intersection point.
- **Case 2 — Parallel with no common points (strictly parallel):**
  - **Condition:** $\mathbf{n} \cdot \mathbf{v} = 0$ **and**
    $\mathbf{n} \cdot \mathbf{p} \neq d$.
  - **Consequence:** $\mathbf{v}$ is parallel to the plane, but the
    base point $\mathbf{p}$ does not lie in $\Pi$, so $0 \cdot t = d - \mathbf{n} \cdot \mathbf{p} \neq 0$
    has no solution.
- **Case 3 — Line contained in the plane:**
  - **Condition:** $\mathbf{n} \cdot \mathbf{v} = 0$ **and**
    $\mathbf{n} \cdot \mathbf{p} = d$.
  - **Consequence:** $\mathbf{v}$ is parallel to the plane and the
    base point $\mathbf{p}$ lies in $\Pi$, so $0 \cdot t = 0$ holds
    for all $t \in \mathbb{R}$.

### 2. Numerical Examples (Using Plane $\Pi: z = 0$, so $\mathbf{n} = (0, 0, 1)$, $d = 0$)

- **Example for Case 1 (One intersection point):**
  Let $L_1: (0, 0, 2) + t(0, 0, 1)$.
  Here $\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (0, 0, 1) = 1 \neq 0$.
  Setting $z = 2 + t = 0$ gives $t = -2$, so $L_1$ intersects $\Pi$
  at the single point $(0, 0, 0)$.
- **Example for Case 2 (Parallel with no common points):**
  Let $L_2: (0, 0, 2) + t(1, 0, 0)$.
  Here $\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (1, 0, 0) = 0$,
  while $\mathbf{n} \cdot \mathbf{p} = 2 \neq 0 = d$.
  Every point on $L_2$ has $z = 2$, so $L_2 \cap \Pi = \emptyset$.
- **Example for Case 3 (Line contained in the plane):**
  Let $L_3: (1, 2, 0) + t(1, 0, 0)$.
  Here $\mathbf{n} \cdot \mathbf{v} = (0, 0, 1) \cdot (1, 0, 0) = 0$,
  and $\mathbf{n} \cdot \mathbf{p} = 0 = d$.
  Every point $(1 + t, 2, 0)$ satisfies $z = 0$, so $L_3 \subset \Pi$.
