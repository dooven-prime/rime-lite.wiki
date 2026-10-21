# Incidence Structures

An incidence structure consists of types of objects together with a relation
that says which objects are incident. In a point-line geometry, for example,
the relation records whether a point lies on a line. An incidence matrix
records this relation with a `1` for incident pairs and a `0` otherwise.

The projective plane over the two-element field provides a finite example.
Its points are the one-dimensional subspaces of `F_2^3`; its lines are the
two-dimensional subspaces; a point is incident with a line when the first
subspace is contained in the second. There are seven points and seven lines.
The resulting `7 x 7` incidence matrix is a compact encoding of the
point-line relation.

Incidence data preserve the selected relation, not every feature of a
geometric realization. An incidence matrix alone does not encode distances,
angles, or a particular embedding. Additional conclusions require additional
structure and hypotheses.

## Sources

- Martin Aigner and Günter M. Ziegler, [Proofs from THE BOOK](https://link.springer.com/book/10.1007/978-3-662-57265-8), finite projective planes and incidence.
- J. W. P. Hirschfeld, [Projective Geometries over Finite Fields](https://global.oup.com/academic/product/projective-geometries-over-finite-fields-9780198535362), subspaces and incidence over finite fields.
- [Finite projective planes as incidence matrices](https://planet2.math.uwaterloo.ca/finiteprojectiveplane), University of Waterloo.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
