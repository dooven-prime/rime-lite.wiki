# Synchronizing Automata and Pair Merging

A deterministic finite automaton is synchronizing if some input word sends
every state to one state. A useful reduction studies unordered pairs of
distinct states: a pair is mergeable if some word maps both members to the
same state. If every pair is mergeable, the automaton is synchronizing; one
can repeatedly merge two states in the current image until only one remains.

For a two-state example with states `{p,q}`, suppose an input `a` sends both
states to `p`. Then `a` is a reset word, and the only unordered pair `{p,q}`
has an edge to the merged state under `a` in the pair automaton.

The pair construction answers whether merging is possible. It does not by
itself give the shortest global reset word by independently summing shortest
pair paths: after applying a word, the current image and its pairs may have
changed. Bounds on shortest reset words require additional arguments.

## Sources

- Mikhail V. Volkov, [Synchronization of Finite Automata](https://doi.org/10.4213/rm10005e), *Russian Mathematical Surveys* 77:5 (2022), 819–891.
- David Eppstein, [Reset Sequences for Monotonic Automata](https://doi.org/10.1016/S0304-3975(90)90147-3), pair-based methods for synchronization.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
