## Question

Find the equation of the plane containing

$$
(x,y,z)=(1,0,2)+t(1,1,-1)
$$

and the point $P=(0,2,1)$. Check that both the entire line and the point lie in the plane you obtain.

## Solution

We construct two linearly independent direction vectors inside
the plane—one along the given line and one connecting a point on
the line to $P$—and take their cross product to obtain a normal vector.

### 1. Finding Two Direction Vectors and a Normal Vector

From the line $(x, y, z) = (1, 0, 2) + t(1, 1, -1)$:

- A point on the line is $Q = (1, 0, 2)$.
- The line's direction vector is $\mathbf{v}_1 = (1, 1, -1)$.

Form a second vector in the plane from $Q = (1, 0, 2)$ to $P = (0, 2, 1)$:

$$
\mathbf{v}_2 = P - Q = (0 - 1,\; 2 - 0,\; 1 - 2) = (-1, 2, -1)
$$

Compute the normal vector $\mathbf{n} = \mathbf{v}_1 \times \mathbf{v}_2$:

$$
\mathbf{n} = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -1 \\ -1 & 2 & -1 \end{matrix} \right|
$$

$$
\mathbf{n} = \bigl(1(-1) - (-1)(2),\; (-1)(-1) - 1(-1),\; 1(2) - 1(-1)\bigr)
$$

$$
\mathbf{n} = (-1 + 2,\; 1 + 1,\; 2 + 1) = (1, 2, 3)
$$

### 2. Equation of the Plane

Using the normal vector $\mathbf{n} = (1, 2, 3)$ and the point $Q = (1, 0, 2)$:

$$
1(x - 1) + 2(y - 0) + 3(z - 2) = 0
$$

$$
x - 1 + 2y + 3z - 6 = 0 \implies x + 2y + 3z = 7
$$

### 3. Verification

- **Check the point $P = (0, 2, 1)$:**

$$
0 + 2(2) + 3(1) = 0 + 4 + 3 = 7
$$

  $P$ satisfies the plane equation.
- **Check the entire line $(x, y, z) = (1 + t,\; t,\; 2 - t)$ for all $t \in \mathbb{R}$:**

$$
(1 + t) + 2(t) + 3(2 - t) = 1 + t + 2t + 6 - 3t = 7
$$

  The parameter $t$ cancels out identically, proving that every point
  on the line lies in the plane $x + 2y + 3z = 7$.
