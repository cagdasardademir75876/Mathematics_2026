## Question

Reduce

$$
4x^2+9y^2-16x+18y-11=0
$$

to canonical form. Give the center and semiaxis lengths. Check that substituting the coordinates of the center into the left-hand side gives a value consistent with the form you obtained.

## Solution

We group like variables, factor out leading coefficients,
and complete the square in both $x$ and $y$.

### Completing the Square

Group $x$-terms and $y$-terms and move $-11$ to the right:

$$
4(x^2 - 4x) + 9(y^2 + 2y) = 11
$$

Complete the square inside each parenthesis
(adding $4 \cdot 4 = 16$ and $9 \cdot 1 = 9$ to the right):

$$
4(x^2 - 4x + 4) + 9(y^2 + 2y + 1) = 11 + 16 + 9
$$

$$
4(x - 2)^2 + 9(y + 1)^2 = 36
$$

Divide both sides by $36$ to obtain canonical form:

$$
\frac{(x - 2)^2}{9} + \frac{(y + 1)^2}{4} = 1
$$

### Center and Semiaxis Lengths

Comparing with $\frac{(x - h)^2}{a^2} + \frac{(y - k)^2}{b^2} = 1$:

- **Center:** $(h, k) = (2, -1)$
- **Semiaxis lengths:** $a = \sqrt{9} = 3$ (along $x$)
  and $b = \sqrt{4} = 2$ (along $y$)

### Consistency Check at the Center

From the completed-square identity, the original left-hand side equals:

$$
4x^2 + 9y^2 - 16x + 18y - 11 = 4(x - 2)^2 + 9(y + 1)^2 - 36
$$

At the center $(x, y) = (2, -1)$, both squared terms vanish,
so the canonical form predicts a value of $-36$.
Substituting $(2, -1)$ directly into the original left-hand side:

$$
4(2)^2 + 9(-1)^2 - 16(2) + 18(-1) - 11
$$

$$
= 16 + 9 - 32 - 18 - 11 = -36
$$

The value $-36$ matches the constant term from the
completed-square form, confirming the calculation.
