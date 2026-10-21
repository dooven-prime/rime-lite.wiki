# Observables Along Dynamics

For a dynamical system with state space `X` and update map `T: X -> X`, an
observable is a function `h: X -> R` (or another measurement space). Starting
from `x_0`, the measured time series is `h(x_0), h(T(x_0)), h(T^2(x_0)), ...`.
The state evolves under `T`; the observable is the chosen measurement of that
state.

For the logistic map `T(x) = 4x(1-x)` on `[0,1]`, choosing `h(x) = x` records
the state itself. Choosing `h(x) = x(1-x)` records a different feature of
the same trajectory. A measurement can hide distinctions between states:
different states may have the same value under `h`.

An observed time series therefore depends on both the dynamics and the
measurement. Similar measurements do not by themselves show that two hidden
state evolutions are the same.

## Sources

- B. O. Koopman, [Hamiltonian Systems and Transformation in Hilbert Space](https://doi.org/10.1073/pnas.17.5.315), *PNAS* 17 (1931), 315–318.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
