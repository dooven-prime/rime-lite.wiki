# Arithmetic: Division and Remainders

The division algorithm says that for an integer `a` and a positive integer
`b`, there are unique integers `q` and `r` such that `a = bq + r` and
`0 <= r < b`. Repeated division gives the Euclidean algorithm for computing a
greatest common divisor. Congruence modulo `m` groups integers that have the
same remainder after division by `m`.

For example:

```text
99 = 1*53 + 46
53 = 1*46 + 7
46 = 6*7 + 4
7  = 1*4 + 3
4  = 1*3 + 1
3  = 3*1 + 0
```

The last nonzero remainder is `gcd(99, 53) = 1`. For modular arithmetic,
`29` and `5` represent the same residue modulo `12`, since `29 = 2*12 + 5`.

## Sources

- Al Doerr and Ken Levasseur, [Greatest Common Divisors and the Integers Modulo n](https://math.libretexts.org/Bookshelves/Combinatorics_and_Discrete_Mathematics/Applied_Discrete_Structures_%28Doerr_and_Levasseur%29/11%3A_Algebraic_Structures/11.04%3A_Greatest_Common_Divisors_and_the_Integers_Modulo_n), Euclidean algorithm and modular arithmetic.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
