## Question

For $u=(1,2,-1)$ and $v=(2,-1,3)$ compute $u\cdot v$ and determine whether the vectors are perpendicular. Then find $a$ so that $w=(2,-1,a)$ is perpendicular to $u$, and check the result.

## Solution

We use the algebraic dot product $x \cdot y = x_1 y_1 + x_2 y_2 + x_3 y_3$
and the geometric orthogonality criterion $x \cdot y = 0$.

### 1. Computing $u \cdot v$ and Testing Perpendicularity

Compute the dot product of $u = (1, 2, -1)$ and $v = (2, -1, 3)$:

$$
u \cdot v = 1(2) + 2(-1) + (-1)(3) = 2 - 2 - 3 = -3
$$

Because $u \cdot v = -3 \neq 0$, the vectors $u$ and $v$ are **not perpendicular**
(they form an obtuse angle since $u \cdot v < 0$).

### 2. Finding $a$ so that $w \perp u$

Set the dot product $u \cdot w$ equal to $0$ for $w = (2, -1, a)$:

$$
u \cdot w = 1(2) + 2(-1) + (-1)(a) = 0
$$

$$
2 - 2 - a = 0 \implies -a = 0 \implies a = 0
$$

Thus $w = (2, -1, 0)$.

### 3. Verification

Substitute $a = 0$ into $u \cdot w$:

$$
u \cdot w = (1, 2, -1) \cdot (2, -1, 0) = 1(2) + 2(-1) + (-1)(0) = 2 - 2 + 0 = 0
$$

The dot product is $0$, confirming $w \perp u$.
