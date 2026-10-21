# Cyclic Orbits of Ordered Configurations

Fix the convention that a tuple lists the labels occupying positions
`0, 1, ..., 4`, and let a right rotation act by
`rho(x0,x1,x2,x3,x4) = (x4,x0,x1,x2,x3)`. For
`x = (0,1,2,3,4)`, its orbit is

`(0,1,2,3,4) -> (4,0,1,2,3) -> (3,4,0,1,2) ->`
`(2,3,4,0,1) -> (1,2,3,4,0) -> (0,1,2,3,4)`.

Now swap the entries in positions 0 and 4, obtaining
`y = (4,1,2,3,0)`. Its orbit is

`(4,1,2,3,0) -> (0,4,1,2,3) -> (3,0,4,1,2) ->`
`(2,3,0,4,1) -> (1,2,3,0,4) -> (4,1,2,3,0)`.

The two orbits are disjoint: the first consists of the five rotations of
`x`, while `y` is not one of them. Both tuples have the same multiset of
entries, so a multiset-valued observation cannot distinguish them. A
rotation-invariant scalar function `f` satisfies `f(rho(x)) = f(x)`; this
does not imply that every transformation on tuples respects rotation
equivalence. For a transformation to descend to a quotient by that
equivalence, it must send equivalent inputs to equivalent outputs.

With five distinct labels there are `5!` ordered tuples, each rotation orbit
has size 5, and therefore there are `5!/5 = 24` rotation orbits. This count
uses the fact that the action is free for tuples with distinct entries; it
does not apply unchanged when entries repeat.

## Sources

- David W. Lyons, [Introduction to Groups and Geometries, Section 2.5: Group Actions](https://math.libretexts.org/Bookshelves/Abstract_and_Geometric_Algebra/Introduction_to_Groups_and_Geometries_%28Lyons%29/02%3A_Groups/2.05%3A_Group_actions), orbits and group actions.
- Joseph A. Gallian, [Contemporary Abstract Algebra](https://www.cengage.com/c/contemporary-abstract-algebra-10e-gallian/), orbit-stabilizer theorem.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
