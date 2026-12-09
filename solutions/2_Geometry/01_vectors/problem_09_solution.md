## Question

For $u=(1,2,0)$ and $v=(0,1,3)$ compute $u\times v$. Use dot products to check perpendicularity to both vectors, compute $v\times u$, and compare the results.

## Solution

We compute the cross product in $\mathbb{R}^3$ via its determinant
expansion, verify orthogonality to both inputs via dot products,
and check anti-commutativity when swapping $u$ and $v$.

### 1. Computing $u \times v$

For $u = (1, 2, 0)$ and $v = (0, 1, 3)$:

$$
u \times v = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 1 & 2 & 0 \\ 0 & 1 & 3 \end{matrix} \right|
= \bigl(2(3) - 0(1),\; 0(0) - 1(3),\; 1(1) - 2(0)\bigr)
= (6, -3, 1)
$$

### 2. Checking Perpendicularity with Dot Products

- **With $u = (1, 2, 0)$:**

$$
(u \times v) \cdot u = 6(1) + (-3)(2) + 1(0) = 6 - 6 + 0 = 0
$$

- **With $v = (0, 1, 3)$:**

$$
(u \times v) \cdot v = 6(0) + (-3)(1) + 1(3) = 0 - 3 + 3 = 0
$$

Both dot products equal $0$, confirming $u \times v$ is perpendicular to both $u$ and $v$.

### 3. Computing $v \times u$ and Comparing

Swap the order of the vectors:

$$
v \times u = \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 0 & 1 & 3 \\ 1 & 2 & 0 \end{matrix} \right|
= \bigl(1(0) - 3(2),\; 3(1) - 0(0),\; 0(2) - 1(1)\bigr)
= (-6, 3, -1)
$$

Comparing the two results:

$$
v \times u = -(u \times v)
$$

They have the **same length** ($\sqrt{6^2 + (-3)^2 + 1^2} = \sqrt{46}$)
and lie along the **same perpendicular line**, but point in **opposite
orientations** (reflecting the right-hand rule and anti-commutativity).
