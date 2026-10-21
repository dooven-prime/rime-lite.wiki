# Failure Modes in Empirical Evaluation

An evaluation can fail before it produces interpretable evidence. Examples
include unavailable infrastructure, malformed or missing outputs, a metric
that does not match the intended task, a sample that omits relevant cases,
and a change in model or procedure between runs. These conditions should be
reported separately from a valid observation that a system did not meet a
task criterion.

A useful report states the intended question, system and version, sample,
procedure, metric, exclusions, missing data, and limitations. If a service
fails before returning an answer, that event is not a zero score unless the
metric explicitly defines it that way. If only successful requests are
included in a score, report the denominator and the failure count as well.

## Sources

- Percy Liang et al., [Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110), 2022.
- Margaret Mitchell et al., [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993), 2019.
- NIST, [AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1), 2023.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).

