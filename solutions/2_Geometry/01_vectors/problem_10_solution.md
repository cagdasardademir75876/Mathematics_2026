## Question

The points $A=(0,0,0)$, $B=(2,1,0)$, and $C=(1,3,2)$ form a triangle. Construct $\overrightarrow{AB}$ and $\overrightarrow{AC}$, compute the area of the parallelogram using the cross product, and then find the area of the triangle. Explain the factor $\frac12$.

## Solution

We form the two edge vectors starting at vertex $A$, take the norm
of their cross product to obtain the spanned parallelogram's area,
and divide by $2$ for the triangle.

### 1. Edge Vectors $\overrightarrow{AB}$ and $\overrightarrow{AC}$

$$
\overrightarrow{AB} = B - A = (2 - 0,\; 1 - 0,\; 0 - 0) = (2, 1, 0)
$$

$$
\overrightarrow{AC} = C - A = (1 - 0,\; 3 - 0,\; 2 - 0) = (1, 3, 2)
$$

### 2. Area of the Parallelogram and Triangle

Compute the cross product $\overrightarrow{AB} \times \overrightarrow{AC}$:

$$
\overrightarrow{AB} \times \overrightarrow{AC}
= \left| \begin{matrix} \mathbf{i} & \mathbf{j} & \mathbf{k} \\ 2 & 1 & 0 \\ 1 & 3 & 2 \end{matrix} \right|
= \bigl(1(2) - 0(3),\; 0(1) - 2(2),\; 2(3) - 1(1)\bigr)
= (2, -4, 5)
$$

The **area of the parallelogram** is the magnitude of this cross product:

$$
A_{\text{parallelogram}} = \|\overrightarrow{AB} \times \overrightarrow{AC}\|
= \sqrt{2^2 + (-4)^2 + 5^2} = \sqrt{4 + 16 + 25} = \sqrt{45} = 3\sqrt{5}
$$

The **area of triangle $ABC$** is half of the parallelogram's area:

$$
A_{\triangle ABC} = \frac{1}{2}\|\overrightarrow{AB} \times \overrightarrow{AC}\|
= \frac{3\sqrt{5}}{2}
$$

### 3. Geometric Explanation of the Factor $\frac{1}{2}$

If we complete the triangle $ABC$ into a parallelogram $ABDC$ with fourth
vertex $D = A + \overrightarrow{AB} + \overrightarrow{AC}$, the segment $BC$
is a **diagonal** of that parallelogram. A diagonal splits any
parallelogram into **two congruent triangles** ($\triangle ABC \cong \triangle DCB$),
so the area of $\triangle ABC$ is exactly $\frac{1}{2}$ the area of the
parallelogram spanned by $\overrightarrow{AB}$ and $\overrightarrow{AC}$.
