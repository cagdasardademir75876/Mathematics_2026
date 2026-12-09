## Question

Decompose $u=(3,4)$ into components parallel and perpendicular to $v=(1,2)$. Check

$$
u=u_{\parallel}+u_{\perp},\qquad u_{\perp}\cdot v=0.
$$

Explain why these are two independent checks of correctness.

## Solution

We obtain the parallel component $u_{\parallel}$ by projecting $u$
onto $v$, define the perpendicular component as $u_{\perp} = u - u_{\parallel}$,
and verify both algebraic reconstruction and geometric orthogonality.

### 1. Computing $u_{\parallel}$ and $u_{\perp}$

Compute $u \cdot v$ and $v \cdot v$ for $u = (3, 4)$ and $v = (1, 2)$:

$$
u \cdot v = 3(1) + 4(2) = 11, \qquad v \cdot v = 1^2 + 2^2 = 5
$$

The component of $u$ parallel to $v$ is:

$$
u_{\parallel} = \mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v}v
= \frac{11}{5}(1, 2) = \left(\frac{11}{5},\; \frac{22}{5}\right)
$$

The component of $u$ perpendicular to $v$ is:

$$
u_{\perp} = u - u_{\parallel} = (3, 4) - \left(\frac{11}{5},\; \frac{22}{5}\right)
= \left(\frac{15 - 11}{5},\; \frac{20 - 22}{5}\right) = \left(\frac{4}{5},\; -\frac{2}{5}\right)
$$

### 2. Checking Both Conditions

- **Sum check ($u = u_{\parallel} + u_{\perp}$):**

$$
u_{\parallel} + u_{\perp} = \left(\frac{11}{5} + \frac{4}{5},\; \frac{22}{5} - \frac{2}{5}\right)
= \left(\frac{15}{5},\; \frac{20}{5}\right) = (3, 4) = u
$$

- **Orthogonality check ($u_{\perp} \cdot v = 0$):**

$$
u_{\perp} \cdot v = \frac{4}{5}(1) + \left(-\frac{2}{5}\right)(2) = \frac{4}{5} - \frac{4}{5} = 0
$$

### 3. Why These Are Two Independent Checks

- **Arithmetic consistency:** $u = u_{\parallel} + u_{\perp}$ verifies that
  the two pieces actually add back to the original vector $u$ (catching
  subtraction or fraction errors), which would still hold even if a wrong
  projection factor were used.
- **Geometric alignment:** $u_{\perp} \cdot v = 0$ verifies that the split
  occurred at a true $90^\circ$ angle relative to $v$ (confirming the
  projection scalar $\frac{11}{5}$ was exact rather than an arbitrary multiple of $v$).
