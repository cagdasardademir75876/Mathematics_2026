## Question

The points are $A=(1,2,3)$ and $B=(4,-2,6)$.

1. Construct $\overrightarrow{AB}$.
2. Compute its length.
3. Compute the distance between the points using the coordinate formula.
4. Explain why both calculations give the same result.

## Solution

We form the displacement vector from $A$ to $B$ by subtracting
coordinates ($B - A$), compute its Euclidean norm, and compare
the result directly with the 3D distance formula.

### 1. Constructing $\overrightarrow{AB}$

Subtract the coordinates of the initial point $A$ from the terminal point $B$:

$$\overrightarrow{AB} = B - A = (4 - 1,\; -2 - 2,\; 6 - 3) = (3, -4, 3)$$

### 2. Length of $\overrightarrow{AB}$

Use the Euclidean norm $\Vert{}\mathbf{v}\Vert{} = \sqrt{v_x^2 + v_y^2 + v_z^2}$:

$$\Vert{}\overrightarrow{AB}\Vert{} = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{9 + 16 + 9} = \sqrt{34}$$

### 3. Distance Using the Coordinate Formula

Apply $d(A, B) = \sqrt{(x_B - x_A)^2 + (y_B - y_A)^2 + (z_B - z_A)^2}$:

$$d(A, B) = \sqrt{(4 - 1)^2 + (-2 - 2)^2 + (6 - 3)^2} = \sqrt{3^2 + (-4)^2 + 3^2} = \sqrt{34}$$

### 4. Why Both Calculations Give the Same Result

The components of $\overrightarrow{AB}$ are literally the coordinate
differences $(x_B - x_A,\; y_B - y_A,\; z_B - z_A)$. Taking the norm
$\Vert{}\overrightarrow{AB}\Vert{}$ squares and sums those exact differences
under a square root, which is the precise definition of the Euclidean
point-to-point distance formula.
