# Interpolation

## Types of interpolation

- ??: Nearest neighbor (0th order).
- 2 points: Linear (1st order poly).
- 4 points: Cubic (3rd order poly).

In all of these, $\hat f$ means an interpolated value, while $f$ is a sampled value.

### Linear Interpolation (LERP)

To LERP between two values $P_0$ and $P_1$ with a weight $t \in [0, 1]$:

```math
P(t) = P_0 + t(P_1 - P_0)
\\
0 \le t \le 1
```

<!-- ```math
\hat f (a) = (1 - a) \cdot f(0) + a \cdot f(1)
\newline
0 \le a \le 1
``` -->

To find the interpolated value at $x$ between $x_1$ and $x_2$

<!-- ```math
\hat f(a) = f(x_1) - 
      \big(f(x_1) - f(x_2)\big) 
      \frac {a - x_1}{x_2 - x_1}
``` -->

```math
\hat f(x) = f(x_1) + \big(f(x_2) - f(x_1)\big)\frac{x_1 - x}{x_1 - x_2} 
\\
x_1 \le x \le x_2
```

<!-- I also saw this one while looking online:

```math
y = y_1 + (x - x_1) \frac {y_2 - y_1}{x_2 - x_1}
``` -->

### Quadratic Interpolation

Not often used. Linear interpolation is quicker than cubic, while cubic is more accurate. Quadratic, meanwhile, is the *worst* of both worlds.

### Cubic Interpolation

Any four points *at distinct $x$-values* have a unique cubic polynomial that intersects them. Thus, if we have four points of data $(x_0, y_0)$, $(x_1, y_1)$, $(x_2, y_2)$, and $(x_3, y_3)$, we can find a cubic polynomial that intersects each of them and use that cubic to interpolate values between them. 

The standard equation for a cubic polynomial is $f(x) = ax^3 + bx^2 + cx + d$, so we have to find values for $a, b, c, d$ such that $f(x_i) = y_i$. We can set up a system of equations to solve this:

```math
\begin{align*}
y_0 &= a x^3_0 + b x^2_0 + c x_0 + d \\ 
y_1 &= a x^3_1 + b x^2_1 + c x_1 + d \\ 
y_2 &= a x^3_2 + b x^2_2 + c x_2 + d \\ 
y_3 &= a x^3_3 + b x^2_3 + c x_3 + d \\ 
\end{align*}
```

Each of those equations is *linear*. (True, there are exponents&mdash;but only *known* values have exponents. No unknowns have exponents.) So we can represent the system of equations w/ a matrix multiplication:

```math
\begin{bmatrix}
x_0^3 & x_0^2 & x_0 & 1 \\
x_1^3 & x_1^2 & x_1 & 1 \\
x_2^3 & x_2^2 & x_2 & 1 \\
x_3^3 & x_3^2 & x_3 & 1 \\
\end{bmatrix} \begin{bmatrix}
a \\
b \\
c \\
d
\end{bmatrix} = \begin{bmatrix}
y_0 \\
y_1 \\
y_2 \\
y_3 \\
\end{bmatrix}
```

Solving this matrix equation will provide $a, b, c, d$ that defines the cubic. Let's represent that matrix equation above as $V \mathbf c = \mathbf y$. $V$ is invertible if all $x_i$ are distinct (according to Claude), so solving for $\mathbf c$ is really easy.

```math
\begin{align*}
 V \mathbf c &= \mathbf y \\
 \mathbf c &= V^{-1} \mathbf y
\end{align*}
```

> [!NOTE]
> The cubic intersecting $x_0 \le x_1 \le x_2 \le x_3$ can only interpolate values $x \in [x_0, x_3]$. (Using that cubic to predict values *outside* that range is called *extrapolation*.)

### Interpolation btwn $n$ points

#### $n-1$ degree polynomial

It's *possible* to create any $n-1$ degree polynomial to interpolation between $n$ points. However, on top of it getting more expensive, the polynomial you make starts to oscillate wildly between those points. So we never go higher than cubic polynomials.

#### Sections of cubics

Instead of interpolating $n$ points with a super high-degree polynomial, we'll just split the points into 4-point intervals and do cubic interpolation for each of those intervals.

## Continuity

- 0th order continuity: *function* is continuous (no holes).
- 1st order continuity: *slope* is continuous.
- 2nd order continuity: *"acceleration"* is continuous.
- $n^\text{th}$ order continuity: $f^{(n)}$ is continuous. (i.e., $n^{\text{th}}$ derivative is continuous.)

The higher the order of continuity, the smoother the curve will be.

For most things, we'll want 1st or 2nd order continuity.

## Interpolation across images

### Nearest Neighbor

- For a pixel in new size, *"back-map"* onto the original image and choose that original pixel's color.

### Bilinear

- Now in 2D, instead of *linear* we do *bilinear*&mdash;that is, we linearly interpolate in two directions.
- Very common.
- PROCESS: Suppose a pixel gets scaled up so that its left edge on the new image is $x_0$ and its right edge is $x_2$. Then, to find the color of some pixel on the new image at $x_1$ in the original (where $x_0 \le x_1 \le x_2$), you would do the following:
  - LERP vertically to get color at $x_0$.
  - LERP vertically to get color at $x_2$.
  - LERP horizontally to get color at $x_1$, the final color.
- ^ Alternatively, you can LERP horizontally twice then LERP vertically once.

### Bicubic

- Same idea as bilinear, but now using a $4 \times 4$ grid of neighbors.
  - Cubic interpolate vertically 4 times to get colors at the neighbors' edges, then horizontally between those.
  - ^ (Or vise versa...probably? (Parris wasn't sure.))
- \# of interpolations: **5**.
- More computationally expensive.
- Tends to produce sharper results.

### Generalizing bilinear

The bilinear approach we discussed above is specifically for a square. But it can be generalized to work for any quadrilateral. Now, instead of LERP-ing horizontally/vertically, you just LERP along the quadrilateral's edges.

The general form is this:

```math
f(x,y) - ax + by + cxy + d
```

We can use a similar strategy as we did with curve fitting (in cubic interpolation) to find an equation for four points.

# Image Warping

Now let's apply interpolation to image warping! We can change size, shape, etc. It's going to be funn...

## Geometric operations

Here's some possible geometric operations you can do:

- Transformations
- Resizing
- Adding/Correcting a warp.
- Texture mapping.
  - Warp image onto obj surface.
- Morphing
  - Transitioning (smoothly) from one image to the next.
  - e.g., between two faces: eyes, lips, and other features from the original image morph into the next image's.

