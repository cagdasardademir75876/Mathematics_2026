## Question

Find a parametric equation of the line that is the intersection of

$$
x+y+z=3,\qquad x-y+z=1.
$$

Find its direction vector in two ways: from the system of equations and from the cross product of the normal vectors. Compare the results.

## Solution

We solve the two-plane linear system to express the intersection
line parametrically, then verify that the algebraic direction vector
is collinear with the cross product of the plane normals.

### 1. Algebraic Approach: Solving the System

Subtract the second plane equation from the first:

$$
(x + y + z) - (x - y + z) = 3 - 1
$$

$$
2y = 2 \implies y = 1
$$

Substitute $y = 1$ into the first equation $x + y + z = 3$:

$$
x + 1 + z = 3 \implies x + z = 2 \implies x = 2 - z
$$

Choose $z = t$ ($t \in \mathbb{R}$) as the free parameter:

$$
\begin{cases}
x = 2 - t, \\
y = 1, \\
z = t
\end{cases}
\iff (x, y, z) = (2, 1, 0) + t(-1, 0, 1)
$$

From the parametric system, a direction vector is:

$$
\mathbf{v}_{\text{alg}} = (-1, 0, 1)
$$

### 2. Geometric Approach: Cross Product of Normal Vectors

The normal vectors of the two planes are:

$$
\mathbf{n}_1 = (1, 1, 1), \qquad \mathbf{n}_2 = (1, -1, 1)
$$

Compute $\mathbf{v}_{\text{geo}} = \mathbf{n}_1 \times \mathbf{n}_2$:

$$
\mathbf{v}_{\text{geo}} = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 1 & 1 \\ 1 & -1 & 1 \end{matrix} \right|
$$

$$
\mathbf{v}_{\text{geo}} = \bigl(1(1) - 1(-1),\; 1(1) - 1(1),\; 1(-1) - 1(1)\bigr) = (2, 0, -2)
$$

### 3. Comparison of the Results

Compare $\mathbf{v}_{\text{alg}} = (-1, 0, 1)$ and $\mathbf{v}_{\text{geo}} = (2, 0, -2)$:

$$
\mathbf{v}_{\text{geo}} = -2\,\mathbf{v}_{\text{alg}}
$$

The two vectors are nonzero scalar multiples of each other, meaning
they point along the exact same line (opposite orientations and
different lengths, which describe the same geometric intersection line).
