# Coarse-Graining and Quotient Dynamics

Coarse-graining replaces detailed states with a smaller set of summaries.
Mathematically, let $S$ be a state space and let $h:S\to Z$ assign each
state its observed or coarse state. States with the same value of $h$ are
grouped together. This may reduce the description, but it can also discard
information relevant to future evolution.

Suppose the original system has a deterministic update $f:S\to S$. An exact
deterministic update $g:h(S)\to h(S)$ on the attained coarse states must satisfy
$$
g(h(x))=h(f(x)).
$$
Such a $g$ is well-defined precisely when any two states identified by $h$
remain identified after one update:
$$
h(x)=h(y)\quad\Longrightarrow\quad h(f(x))=h(f(y)).
$$
If this condition holds, the coarse state contains enough information to
predict the next coarse state. If it fails, the same current summary can lead
to different next summaries, so no deterministic update on $h(S)$ reproduces
the observation for every state in that fiber. Values outside $h(S)$ require
an additional choice if an update on all of $Z$ is wanted.

For a small example, let $S=\{a,b,c\}$, with $a$ and $b$ assigned the same
coarse label and $c$ assigned another. If $f(a)=a$ but $f(b)=c$, then the
coarse class containing $a$ and $b$ has two different next labels. The
aggregation is not an exact deterministic quotient of this update.

For a stochastic finite-state system, the analogous question is whether the
aggregated process is still Markov. A standard necessary-and-sufficient
condition for strong lumpability is that, for each pair of coarse blocks,
the total transition probability into the destination block is the same for
every original state in the source block. Merely grouping states does not
guarantee this property.

An exact quotient preserves the specified observations and transitions. It
does not automatically preserve details that were discarded, nor does an
approximate fit establish exact closure.

## Sources

- J. G. Kemeny and J. L. Snell, [Finite Markov Chains, Chapter 6](https://math.pku.edu.cn/teachers/yaoy/Fall2011/Kemeny-Snell_Chapter6.3-4.pdf), classical lumpability criteria.
- Marlin U. Thomas, [Some Simplifying Conditions for Markov Chain Modeling](https://doi.org/10.1287/educ.1120.0101), in *INFORMS TutORials in Operations Research: New Directions in Informatics, Optimization, Logistics, and Production*, pp. 184-203, 2012, Markov-chain aggregation and lumpability.
- Christel Baier and Joost-Pieter Katoen, [Principles of Model Checking](https://mitpress.mit.edu/9780262026499/principles-of-model-checking/), state abstraction and transition-system equivalence.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
