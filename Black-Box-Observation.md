# Black-Box Observation and Limits

In black-box testing, an evaluator supplies inputs to a system and records
observable outputs without inspecting its implementation. This can test
specified behavior over a chosen set of cases. It generally cannot, by
itself, identify a unique internal mechanism: distinct implementations can
agree on every observation made so far.

For a simple illustration, two programs may both return `x + 1` for every
integer tested while using different internal algorithms. Agreement on a
finite test set supports a bounded behavioral statement about that set; it
does not prove implementation identity or correctness on untested inputs.
Evaluation reports should therefore identify the interface, sample, method,
observed outcomes, and limitations.

## Sources

- Percy Liang et al., [Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110), 2022.
- Margaret Mitchell et al., [Model Cards for Model Reporting](https://arxiv.org/abs/1810.03993), 2019.
- NIST, [AI Risk Management Framework 1.0](https://doi.org/10.6028/NIST.AI.100-1), 2023.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).

