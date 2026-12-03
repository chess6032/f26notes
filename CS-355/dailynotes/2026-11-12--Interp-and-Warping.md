# Interpolation

## Types of interpolation

- ??: Nearest neighbor (0th order).
- 2 points: Linear (1st order poly).
- 4 points: Cubic (3rd order poly).

### Linear Interpolation (LERP)

> TODO

### Quadratic Interpolation

Not often used. Linear interpolation is quicker than cubic, while cubic is more accurate. Quadratic, meanwhile, is the *worst* of both worlds.

### Cubic Interpolation

> TODO  
> I didn't get any of ts

The standard equation for a cubic polynomial is $f(x) = ax^3 + bx^2 + cx + d$. With four points $x_0, x_1, x_2, x_3$, we can find the cubic polynomial that intersects through each of those points. And to do that... we... uh... idk.

```math
\begin{bmatrix}
x_0^0 & x_0^1 & x_0^2 & x_0^3 \\
x_1^0 & x_1^1 & x_1^2 & x_1^3 \\
x_2^0 & x_2^1 & x_2^2 & x_2^3 \\
x_3^0 & x_3^1 & x_3^2 & x_3^3 \\
\end{bmatrix} \begin{bmatrix}
a \\
b \\
c \\
d
\end{bmatrix} = \begin{bmatrix}
f(x_0) \\
f(x_1) \\
f(x_2) \\
f(x_3) \\
\end{bmatrix}
```

This would give you a cubic polynomial that crosses those four points...or something...idk. BUT, it would only work for inputs $x$ where $x_1 \le x \le x_2$.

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

