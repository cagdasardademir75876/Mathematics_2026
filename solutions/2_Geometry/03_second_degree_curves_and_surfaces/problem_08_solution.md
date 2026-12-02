## Question

Reduce

$$
x^2+y^2+z^2-4x+2y-6z-2=0
$$

to canonical form. Find the center and radius. Give two points on the sphere and check them in the equation.

## Solution

We group the $x$-, $y$-, and $z$-terms separately
and complete the square in all three variables.

### Completing the Square

Group variables and move $-2$ to the right-hand side:

$$
(x^2 - 4x) + (y^2 + 2y) + (z^2 - 6z) = 2
$$

Complete the square for each variable by adding
$\left(\frac{-4}{2}\right)^2 = 4$,
$\left(\frac{2}{2}\right)^2 = 1$,
and $\left(\frac{-6}{2}\right)^2 = 9$ to both sides:

$$
(x^2 - 4x + 4) + (y^2 + 2y + 1) + (z^2 - 6z + 9) = 2 + 4 + 1 + 9
$$

Factor each trinomial into a perfect square:

$$
(x - 2)^2 + (y + 1)^2 + (z - 3)^2 = 16
$$

### Center and Radius

Comparing with $(x - x_0)^2 + (y - y_0)^2 + (z - z_0)^2 = R^2$:

- **Center:** $(2, -1, 3)$
- **Radius:** $R = \sqrt{16} = 4$

### Two Points on the Sphere and Verification

Moving $4$ units along the $x$-axis and $z$-axis from $(2, -1, 3)$
gives $P_1 = (6, -1, 3)$ and $P_2 = (2, -1, 7)$.

- **Check $P_1 = (6, -1, 3)$:**

$$
6^2 + (-1)^2 + 3^2 - 4(6) + 2(-1) - 6(3) - 2
$$

$$
= 36 + 1 + 9 - 24 - 2 - 18 - 2 = 0
$$

- **Check $P_2 = (2, -1, 7)$:**

$$
2^2 + (-1)^2 + 7^2 - 4(2) + 2(-1) - 6(7) - 2
$$

$$
= 4 + 1 + 49 - 8 - 2 - 42 - 2 = 0
$$

Both points satisfy the equation, confirming the center and radius.
