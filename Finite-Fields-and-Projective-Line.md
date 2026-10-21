# Finite Fields and the Projective Line

A **finite field** is a field with finitely many elements. Its size is always
a prime power, written $q=p^n$ for a prime $p$ and positive integer $n$. The
field with $q$ elements is denoted $\mathbb F_q$. The smallest examples are
$\mathbb F_2=\{0,1\}$ and $\mathbb F_3=\{0,1,2\}$, with arithmetic
performed modulo 2 and 3 respectively.

The **projective line** over a field $F$ is the set of one-dimensional
subspaces of $F^2$. A point can be written in homogeneous coordinates as
$[x:y]$, where $(x,y)\ne(0,0)$ and
$[x:y]=[\lambda x:\lambda y]$ for each nonzero $\lambda\in F$.
Scaling the coordinates does not change the represented point.

When $F=\mathbb F_q$, every point has exactly one of the forms $[t:1]$ for
$t\in\mathbb F_q$, or $[1:0]$, conventionally called the point at
infinity. Thus the projective line has $q+1$ points. For example,
$\mathbf P^1(\mathbb F_2)$ consists of $[0:1]$, $[1:1]$, and $[1:0]$.

This construction adds one point at infinity to the affine line over the
field. It is a finite set with projective coordinates, not a drawing of an
ordinary Euclidean line; familiar notions such as distance do not follow from
the projective structure alone.

## Sources

- Andrew V. Sutherland, [Finite Fields, MIT 18.782 Lecture 3](https://ocw.mit.edu/courses/18-782-introduction-to-arithmetic-geometry-fall-2013/resources/mit18_782f13_lec3/).
- Andrew V. Sutherland, [Projective Geometry, MIT 18.782 Lecture 1](https://math.mit.edu/classes/18.782/2013fa/Lecture1Slides.pdf), homogeneous coordinates and projective points.
- J. W. P. Hirschfeld, [Projective Geometries over Finite Fields](https://global.oup.com/academic/product/projective-geometries-over-finite-fields-9780198535362), finite projective geometry.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
