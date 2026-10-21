# Commutators of Operators

For two elements `A` and `B` of an associative algebra, their (Lie) commutator
is `[A,B] = AB - BA`. It vanishes exactly when these two elements commute.
The commutator is bilinear and antisymmetric and, with this operation, an
associative algebra becomes a Lie algebra.

For example, let `A = [[0, 1], [0, 0]]` and `B = [[0, 0], [1, 0]]`. Then
`AB = [[1, 0], [0, 0]]`, `BA = [[0, 0], [0, 1]]`, and
`[A,B] = [[1, 0], [0, -1]]`, which is nonzero. The computation compares
these two products; it does not by itself define a reachability score or an
index named `R2`.

The term “commutator” also has group-theoretic conventions, such as
`aba^{-1}b^{-1}`. Readers should check which convention a source adopts.

## Sources

- Brian C. Hall, [Lie Groups, Lie Algebras, and Representations](https://link.springer.com/book/10.1007/978-3-319-13467-3), introductory discussion of Lie algebras and brackets.
- Sheldon Axler, [Linear Algebra Done Right](https://linear.axler.net/), linear operators and multiplication.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
