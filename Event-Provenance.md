# Event History and Provenance

An event record describes an occurrence or operation; provenance records
describe entities, activities, and their relations in the production of an
artifact. Keeping this history can answer questions that a current snapshot
cannot, such as which inputs and steps produced a particular result.

In event sourcing, a system records state changes as events and derives a
current view by replaying them. For a simple account, events `credit(10)` and
`debit(3)` produce a balance of `7` from an initial balance of `0`. Replaying
is reliable only when the event sequence is complete and the update rules are
well-defined; snapshots can be retained to speed reconstruction.

An audit log and a replayable event store are not automatically the same
thing. An audit trail may record selected actions without containing enough
information to rebuild all state. A provenance record also does not by itself
prove that a recorded process was correct.

## Sources

- W3C, [PROV Model Primer](https://www.w3.org/TR/prov-primer/), entities, activities, and provenance records.
- Martin Fowler, [Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html), event logs and state reconstruction.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
