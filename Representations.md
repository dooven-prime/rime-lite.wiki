# Linear Representations

A representation of a group `G` on a vector space `V` is a homomorphism
`rho: G -> GL(V)`. It turns each abstract group element into an invertible
linear map, while preserving multiplication: `rho(gh) = rho(g)rho(h)`.
The vector space and the chosen representation are part of the data.

For a finite group acting on a finite set `X`, the permutation action on
`C[X]` is a basic example: each group element permutes the basis vectors
labelled by points of `X`. If the group is finite and the field has
characteristic zero, Maschke's theorem implies that every finite-dimensional
representation is a direct sum of irreducible representations. The
characteristic assumption matters; the conclusion need not hold over an
arbitrary field.

## Sources

- Jean-Pierre Serre, [Linear Representations of Finite Groups](https://link.springer.com/book/10.1007/978-1-4684-9458-7).
- Brian C. Hall, [Lie Groups, Lie Algebras, and Representations](https://link.springer.com/book/10.1007/978-3-319-13467-3).

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
