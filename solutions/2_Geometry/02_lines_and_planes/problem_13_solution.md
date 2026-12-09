## Question

Find the point on the plane $x+2y+2z=4$ closest to $P=(3,0,0)$. Give the distance and check that the segment joining the two points is perpendicular to the plane.

## Solution

The closest point $Q$ on the plane to $P$ is the orthogonal
projection of $P$ onto the plane, found by intersecting the
normal line through $P$ with the plane.

### 1. Closest Point $Q$ on the Plane

The plane $x + 2y + 2z = 4$ has normal vector $\mathbf{n} = (1, 2, 2)$.
The line through $P = (3, 0, 0)$ in the direction of $\mathbf{n}$ is:

$$
(x, y, z) = (3 + t,\; 2t,\; 2t)
$$

Substitute into the plane equation $x + 2y + 2z = 4$:

$$
(3 + t) + 2(2t) + 2(2t) = 4
$$

$$
3 + 9t = 4 \implies 9t = 1 \implies t = \frac{1}{9}
$$

Substitute $t = \frac{1}{9}$ into the line equation to get $Q$:

$$
Q = \left(3 + \frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right) = \left(\frac{28}{9},\; \frac{2}{9},\; \frac{2}{9}\right)
$$

### 2. Distance from $P$ to the Plane

Compute the displacement vector $\overrightarrow{PQ} = Q - P$:

$$
\overrightarrow{PQ} = \left(\frac{28}{9} - 3,\; \frac{2}{9} - 0,\; \frac{2}{9} - 0\right) = \left(\frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right)
$$

The distance $d$ is the length $\|\overrightarrow{PQ}\|$:

$$
d = \sqrt{\left(\frac{1}{9}\right)^2 + \left(\frac{2}{9}\right)^2 + \left(\frac{2}{9}\right)^2}
= \sqrt{\frac{1 + 4 + 4}{81}} = \sqrt{\frac{9}{81}} = \frac{3}{9} = \frac{1}{3}
$$

*(Equivalently, using the point-to-plane formula:
$d = \frac{|1(3) + 2(0) + 2(0) - 4|}{\sqrt{1^2 + 2^2 + 2^2}} = \frac{|-1|}{3} = \frac{1}{3}$.)*

### 3. Perpendicularity Check

Notice that:

$$
\overrightarrow{PQ} = \left(\frac{1}{9},\; \frac{2}{9},\; \frac{2}{9}\right) = \frac{1}{9}(1, 2, 2) = \frac{1}{9}\mathbf{n}
$$

Because $\overrightarrow{PQ}$ is a nonzero scalar multiple of the
plane's normal vector $\mathbf{n} = (1, 2, 2)$, the segment $PQ$
is perpendicular to the plane.
