# Consumer-Relative State Abstraction

Whether a compressed state is sufficient depends on what a consumer must
observe or decide. A summary may preserve the answer to one query while
discarding information needed by another. “Sufficient” therefore needs a
specified consumer and a specified set of questions.

For example, if a consumer only asks whether the number of active flags is
even, a bit recording parity is enough to answer that query. It is not enough
to recover the full flag vector. If the system continues to transition, the
summary must also preserve whatever information is needed to update parity
after each permitted transition; a useful summary for a static query may fail
to summarize the dynamics.

In transition systems, bisimulation gives a stronger way to justify state
aggregation: related states must match the relevant observations and
transitions. The required equivalence depends on which observations and
transition labels the consumer can see.

## Sources

- Edmund M. Clarke, Orna Grumberg, and Doron A. Peled, [Model Checking](https://mitpress.ublish.com/book/model-checking-2e), transition systems and bisimulation.
- Christel Baier and Joost-Pieter Katoen, [Principles of Model Checking](https://mitpress.mit.edu/9780262026499/principles-of-model-checking/), state-space abstraction and behavioral equivalence.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
