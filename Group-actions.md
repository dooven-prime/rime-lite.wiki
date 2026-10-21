# Group Actions and Orbits

A group action assigns a permutation of a set to each group element,
consistently with the group's multiplication. For an element `x`, its orbit
is the set of points reachable by applying all group elements to `x`.
Orbits partition the acted-on set: two points are in the same orbit exactly
when some group element sends one to the other.

For example, rotations of a square act on its four vertices. A quarter-turn
can send any vertex to any other, so the four vertices form one orbit. If the
acting group contained only the identity and a half-turn, there would instead
be two orbits, each containing opposite vertices.

The orbit-stabilizer theorem relates the size of an orbit to the subgroup
that fixes a point: for a finite group `G`,
`|G.x| = |G| / |Stab_G(x)|`. This is a counting statement about a specified
action, not a claim that all symmetries of an object have the same orbits.

## Sources

- Brian C. Hall, [Lie Groups, Lie Algebras, and Representations](https://link.springer.com/book/10.1007/978-3-319-13467-3), group actions and orbits.
- Joseph A. Gallian, [Contemporary Abstract Algebra](https://www.cengage.com/c/contemporary-abstract-algebra-10e-gallian/), group actions and the orbit-stabilizer theorem.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
