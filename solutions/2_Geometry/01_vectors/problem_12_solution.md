## Question

Given $A=(1,0,2)$, $B=(2,1,0)$, and $C=(0,3,1)$. Construct two vectors lying in the plane, find a vector perpendicular to both, and check the perpendicularity using dot products.

## Solution

We form two non-collinear displacement vectors anchored at $A$
that lie inside the plane $ABC$, and take their cross product
to obtain a normal vector $\mathbf{n}$.

### 1. Two Vectors Lying in the Plane

$$
\overrightarrow{AB} = B - A = (2 - 1,\; 1 - 0,\; 0 - 2) = (1, 1, -2)
$$

$$
\overrightarrow{AC} = C - A = (0 - 1,\; 3 - 0,\; 1 - 2) = (-1, 3, -1)
$$

### 2. Finding a Perpendicular (Normal) Vector $\mathbf{n}$

Compute $\mathbf{n} = \overrightarrow{AB} \times \overrightarrow{AC}$:

$$
\mathbf{n} = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & -2 \\ -1 & 3 & -1 \end{matrix} \right|
= \bigl(1(-1) - (-2)(3),\; (-2)(-1) - 1(-1),\; 1(3) - 1(-1)\bigr)
$$

$$
\mathbf{n} = (-1 + 6,\; 2 + 1,\; 3 + 1) = (5, 3, 4)
$$

### 3. Checking Perpendicularity Using Dot Products

- **With $\overrightarrow{AB} = (1, 1, -2)$:**

$$
\mathbf{n} \cdot \overrightarrow{AB} = 5(1) + 3(1) + 4(-2) = 5 + 3 - 8 = 0
$$

- **With $\overrightarrow{AC} = (-1, 3, -1)$:**

$$
\mathbf{n} \cdot \overrightarrow{AC} = 5(-1) + 3(3) + 4(-1) = -5 + 9 - 4 = 0
$$

Both dot products equal $0$, confirming that $\mathbf{n} = (5, 3, 4)$
is perpendicular to both vectors and therefore normal to the plane $ABC$.
