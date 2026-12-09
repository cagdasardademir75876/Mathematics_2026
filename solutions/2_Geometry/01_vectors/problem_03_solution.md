## Question

For $v=(3,4)$ find a unit vector $e$ with the same direction and orientation. Check that $\|e\|=1$, reconstruct $v$ in the form $v=\|v\|e$, and explain what changes during normalization and what remains unchanged.

## Solution

We compute the Euclidean length $\|v\|$ and divide $v$ by this
positive scalar to scale its magnitude down to $1$ without altering
its direction or orientation.

### 1. Finding the Unit Vector $e$

First compute the norm of $v = (3, 4)$:

$$
\|v\| = \sqrt{3^2 + 4^2} = \sqrt{9 + 16} = \sqrt{25} = 5
$$

Divide $v$ by $\|v\| = 5$:

$$
e = \frac{v}{\|v\|} = \frac{1}{5}(3, 4) = \left(\frac{3}{5},\; \frac{4}{5}\right)
$$

### 2. Checking $\|e\| = 1$ and Reconstructing $v$

- **Unit-length check:**

$$
\|e\| = \sqrt{\left(\frac{3}{5}\right)^2 + \left(\frac{4}{5}\right)^2}
= \sqrt{\frac{9}{25} + \frac{16}{25}} = \sqrt{\frac{25}{25}} = 1
$$

- **Reconstruction $v = \|v\|e$:**

$$
\|v\|e = 5\left(\frac{3}{5},\; \frac{4}{5}\right) = (3, 4) = v
$$

### 3. What Changes vs. What Remains Unchanged

- **What changes:** The **magnitude (length)** of the vector changes
  from $\|v\| = 5$ to $\|e\| = 1$.
- **What remains unchanged:** Because we multiply by the strictly
  positive scalar $\frac{1}{\|v\|} = \frac{1}{5} > 0$, both the
  **line of action (direction)** and the **pointing sense (orientation)**
  stay identical to those of $v$.
