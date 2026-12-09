## Question

Given a point $P=(4,1)$ and a line through the origin with direction $v=(1,2)$. Using projection, find the closest point on the line, the distance from $P$ to the line, and verify that the appropriate vector is perpendicular to the direction of the line.

## Solution

Let $u = \overrightarrow{OP} = (4, 1)$ be the position vector of $P$.
The closest point $Q$ on the line through the origin in direction $v$
is the orthogonal projection of $u$ onto $v$.

### 1. Closest Point $Q$ on the Line

Compute $u \cdot v$ and $v \cdot v$ for $u = (4, 1)$ and $v = (1, 2)$:

$$
u \cdot v = 4(1) + 1(2) = 6, \qquad v \cdot v = 1^2 + 2^2 = 5
$$

Project $u$ onto $v$:

$$
\overrightarrow{OQ} = \mathrm{proj}_v\,u = \frac{u \cdot v}{v \cdot v}v
= \frac{6}{5}(1, 2) = \left(\frac{6}{5},\; \frac{12}{5}\right)
$$

Thus the closest point on the line is $Q = \left(\frac{6}{5},\; \frac{12}{5}\right)$.

### 2. Distance from $P$ to the Line

Form the perpendicular error vector $\overrightarrow{QP} = u - \overrightarrow{OQ}$:

$$
\overrightarrow{QP} = (4, 1) - \left(\frac{6}{5},\; \frac{12}{5}\right)
= \left(\frac{20 - 6}{5},\; \frac{5 - 12}{5}\right) = \left(\frac{14}{5},\; -\frac{7}{5}\right)
$$

The shortest distance $d$ from $P$ to the line is $\|\overrightarrow{QP}\|$:

$$
d = \sqrt{\left(\frac{14}{5}\right)^2 + \left(-\frac{7}{5}\right)^2}
= \sqrt{\frac{196 + 49}{25}} = \sqrt{\frac{245}{25}}
= \frac{\sqrt{49 \cdot 5}}{5} = \frac{7\sqrt{5}}{5}
$$

### 3. Perpendicularity Verification

Check the dot product of $\overrightarrow{QP}$ with the line's direction $v = (1, 2)$:

$$
\overrightarrow{QP} \cdot v = \frac{14}{5}(1) + \left(-\frac{7}{5}\right)(2)
= \frac{14}{5} - \frac{14}{5} = 0
$$

The dot product is $0$, verifying that the shortest-distance segment $QP$
meets the line at a right angle.
