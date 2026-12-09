## Question

Given $u=(1,1,0)$ and $v=(1,0,1)$:

1. Use the sign of $u\cdot v$ to predict the type of angle.
2. Compute the angle.
3. Compare the result with the prediction.

## Solution

We relate the dot product $u \cdot v = \|u\|\,\|v\|\cos\theta$ to the sign
of $\cos\theta$ first, and then solve for $\theta \in [0, \pi]$.

### 1. Predicting the Angle Type from the Sign of $u \cdot v$

Compute $u \cdot v$:

$$
u \cdot v = 1(1) + 1(0) + 0(1) = 1
$$

Since $u \cdot v = 1 > 0$ and both vectors are nonzero, we have
$\cos\theta > 0$, which predicts an **acute angle** ($0^\circ \le \theta < 90^\circ$).

### 2. Computing the Exact Angle $\theta$

Compute the lengths of $u$ and $v$:

$$
\|u\| = \sqrt{1^2 + 1^2 + 0^2} = \sqrt{2}, \qquad
\|v\| = \sqrt{1^2 + 0^2 + 1^2} = \sqrt{2}
$$

Apply $\cos\theta = \frac{u \cdot v}{\|u\|\,\|v\|}$:

$$
\cos\theta = \frac{1}{\sqrt{2}\cdot\sqrt{2}} = \frac{1}{2}
$$

Taking $\arccos$ on $[0, \pi]$ gives:

$$
\theta = \arccos\left(\frac{1}{2}\right) = \frac{\pi}{3} = 60^\circ
$$

### 3. Comparison with the Prediction

The exact angle $\theta = 60^\circ$ ($\frac{\pi}{3}$ radians) lies
strictly between $0^\circ$ and $90^\circ$, confirming our prediction
of an acute angle from $u \cdot v > 0$.
