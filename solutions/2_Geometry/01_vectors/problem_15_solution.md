## Question

Given

$$
a=(1,2,1),\qquad b=(2,4,2),\qquad c=(2,0,3).
$$

For each pair, compute

$$
\frac{u\cdot v}{\|u\|\,\|v\|}.
$$

Order the pairs by increasing angle between the vectors. Explain why for $a$ and $b$ the value is $1$ even though the vectors have different lengths.

## Solution

We compute the Euclidean norms and pairwise dot products to evaluate
$\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|}$ for all three pairs,
then order them using the fact that $\cos\theta$ decreases as
$\theta \in [0, \pi]$ increases.

### 1. Norms and Pairwise Cosine Values

First compute the norm of each vector:

$$
\|a\| = \sqrt{1^2 + 2^2 + 1^2} = \sqrt{6}
$$

$$
\|b\| = \sqrt{2^2 + 4^2 + 2^2} = \sqrt{24} = 2\sqrt{6}
$$

$$
\|c\| = \sqrt{2^2 + 0^2 + 3^2} = \sqrt{13}
$$

Now compute $\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|}$ for each pair:

- **Pair $(a, b)$:**

$$
a \cdot b = 1(2) + 2(4) + 1(2) = 12
$$

$$
\cos\theta_{ab} = \frac{12}{\sqrt{6}\cdot 2\sqrt{6}} = \frac{12}{12} = 1
$$

- **Pair $(a, c)$:**

$$
a \cdot c = 1(2) + 2(0) + 1(3) = 5
$$

$$
\cos\theta_{ac} = \frac{5}{\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

- **Pair $(b, c)$:**

$$
b \cdot c = 2(2) + 4(0) + 2(3) = 10
$$

$$
\cos\theta_{bc} = \frac{10}{2\sqrt{6}\sqrt{13}} = \frac{5}{\sqrt{78}} \approx 0.5661
$$

### 2. Ordering by Increasing Angle

Because $\cos\theta$ is strictly decreasing on $[0, \pi]$, larger cosine
values correspond to smaller angles:

$$
\theta_{ab} < \theta_{ac} = \theta_{bc}
$$

- **Smallest angle:** $(a, b)$ with $\theta_{ab} = 0^\circ$ ($\cos\theta_{ab} = 1$).
- **Tied larger angle:** $(a, c)$ and $(b, c)$ with
  $\theta_{ac} = \theta_{bc} = \arccos\left(\frac{5}{\sqrt{78}}\right) \approx 55.5^\circ$.

### 3. Why $\cos\theta_{ab} = 1$ Despite Different Lengths

Notice that $b = 2a$, so $b$ points in the **exact same direction and
orientation** as $a$ (an angle of $0^\circ$ between them). In the formula
$\frac{a \cdot b}{\|a\|\,\|b\|}$, dividing by $\|a\|\,\|b\|$ normalizes
both vectors to unit length, canceling out their magnitudes ($2$ in the
numerator cancels against $\|b\| = 2\|a\|$ in the denominator) so the
ratio depends **only on direction**, not on length.
