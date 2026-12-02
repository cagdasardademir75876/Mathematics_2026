## Question

For

$$
\frac{x^2}{16}-\frac{y^2}{9}=1,
$$

find the intercepts with the $x$-axis, the asymptotes, and make a sketch. Explain why the asymptotes describe the behavior of the curve far from the center.

## Solution

We read $a^2 = 16$ and $b^2 = 9$ from the canonical hyperbola
$\frac{x^2}{a^2} - \frac{y^2}{b^2} = 1$ to find the vertices
and asymptote slopes.

### Intercepts with the $x$-Axis and Asymptotes

Set $y = 0$ to find the $x$-intercepts (vertices):

$$
\frac{x^2}{16} = 1 \implies x = \pm 4 \implies (-4, 0) \text{ and } (4, 0)
$$

Set the right-hand side to $0$ to find the asymptotes:

$$
\frac{x^2}{16} - \frac{y^2}{9} = 0
$$

$$
\frac{y^2}{9} = \frac{x^2}{16} \implies y = \pm \frac{3}{4}x
$$

### Sketch

              y
               \     |     /
                \    |    /   y = (3/4)x
              '. \   |   / .'
      ----------'-+--+--+-'----------x
              .-'/  -4  4 \'.
             '  /    |     \ '
               /     |      \ y = -(3/4)x

### Why Asymptotes Describe Behavior Far from the Center

Solve the hyperbola equation for $y$:

$$
y = \pm \frac{3}{4}x \sqrt{1 - \frac{16}{x^2}}
$$

When $|x|$ becomes very large (far from the center),
the term $\frac{16}{x^2}$ approaches $0$:

$$
\sqrt{1 - \frac{16}{x^2}} \approx 1
$$

Thus $y \approx \pm \frac{3}{4}x$, meaning the branches
approach the two straight asymptote lines arbitrarily closely
at large distances from the origin.
