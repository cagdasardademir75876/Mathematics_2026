## Question

Given

$$
A=(0,0,0),\qquad B=(1,2,0),\qquad C=(0,1,1),\qquad D=(2,5,1).
$$

1. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
2. Find $n=\overrightarrow{AB}\times\overrightarrow{AC}$.
3. Construct $\overrightarrow{AD}$ and check whether $\overrightarrow{AD}\cdot n=0$.
4. Based on this, decide whether $D$ lies in the plane determined by $A,B,C$, and justify the criterion.

## Solution

We construct a normal vector $n$ to the plane $ABC$ via the cross
product and test whether $\overrightarrow{AD}$ is orthogonal to $n$
using the scalar triple product $\overrightarrow{AD} \cdot n$.

### 1. Constructing $\overrightarrow{AB}$ and $\overrightarrow{AC}$

$$
\overrightarrow{AB} = B - A = (1, 2, 0), \qquad
\overrightarrow{AC} = C - A = (0, 1, 1)
$$

### 2. Finding $n = \overrightarrow{AB} \times \overrightarrow{AC}$

$$
n = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 1 \end{matrix} \right|
= \bigl(2(1) - 0(1),\; 0(0) - 1(1),\; 1(1) - 2(0)\bigr)
= (2, -1, 1)
$$

### 3. Constructing $\overrightarrow{AD}$ and Checking $\overrightarrow{AD} \cdot n = 0$

$$
\overrightarrow{AD} = D - A = (2, 5, 1)
$$

Compute the dot product $\overrightarrow{AD} \cdot n$:

$$
\overrightarrow{AD} \cdot n = 2(2) + 5(-1) + 1(1) = 4 - 5 + 1 = 0
$$

### 4. Decision and Justification

**Yes, $D$ lies in the plane determined by $A, B, C$.**

- **Justification:** Because $n = \overrightarrow{AB} \times \overrightarrow{AC} = (2, -1, 1) \neq \mathbf{0}$,
  the points $A, B, C$ are non-collinear and uniquely define a plane
  with normal vector $n$. A point $D$ lies in that same plane if and
  only if the displacement $\overrightarrow{AD}$ from $A$ to $D$ is
  perpendicular to the plane's normal vector $n$, which holds precisely
  when $\overrightarrow{AD} \cdot n = 0$.
