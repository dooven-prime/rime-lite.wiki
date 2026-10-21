# Transport Equations

Transport equations describe how a quantity moves through space. In the
constant-speed one-dimensional equation

```text
u_t + c u_x = 0
```

with constant speed `c`, the solution is transported along characteristic
lines `x - ct = constant`. If the initial condition is `u(x, 0) = f(x)`,
then `u(x, t) = f(x - ct)`: the profile moves without changing shape.

This differs from the heat equation, which smooths a profile by diffusion.
Both describe change over time, but the equations encode different
mechanisms and have different solution behavior.

## Sources

- Jiří Lebl, [Differential Equations for Engineers, First Order Linear PDE](https://math.libretexts.org/Bookshelves/Differential_Equations/Differential_Equations_for_Engineers_%28Lebl%29/1%3A_First_order_ODEs/1.9%3A_First_Order_Linear_PDE).
- Lawrence C. Evans, [Partial Differential Equations](https://bookstore.ams.org/gsm-19-r/), transport and conservation laws.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
