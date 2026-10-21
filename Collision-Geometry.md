# Collision Geometry and Discriminants

A collision occurs when distinct roots or solution branches of a parameterized
problem meet. For a polynomial, the discriminant is an expression in its
coefficients that vanishes when the polynomial has a repeated root. Thus the
equation “discriminant equals zero” describes a special locus in coefficient
space; which real roots occur on either side depends on the family and the
parameter path.

Consider `p_t(x) = x^2 - t`. Its discriminant is `4t`. For `t < 0`, there
are no real roots; at `t = 0`, the two roots meet at the repeated root `0`;
for `t > 0`, the roots are `-sqrt(t)` and `sqrt(t)`. The collision parameter
is the zero set of the discriminant in this one-dimensional family.

For higher-degree polynomials, a zero discriminant detects a repeated root
over an algebraic closure, but it does not by itself describe the local
geometry or multiplicity pattern. Those require additional analysis.

## Sources

- Andrew Sutherland, [MIT 18.782: Introduction to Arithmetic Geometry, Lecture 6](https://math.mit.edu/classes/18.782/2017sp/lectures/Lecture6.pdf), discriminants.
- David A. Cox, John Little, and Donal O'Shea, [Ideals, Varieties, and Algorithms](https://link.springer.com/book/10.1007/978-3-319-16721-3), elimination and discriminants.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
