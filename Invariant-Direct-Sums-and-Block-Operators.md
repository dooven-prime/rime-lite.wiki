# Invariant Direct Sums and Block Operators

A vector space $V$ is the direct sum of subspaces $W$ and $U$, written
$V=W\oplus U$, when every vector in $V$ has a unique expression as
$w+u$, with $w\in W$ and $u\in U$. The uniqueness distinguishes a direct
sum from a sum in which the subspaces overlap.

For a linear operator $T:V\to V$, a subspace $W$ is **invariant** if
$T(W)\subseteq W$. If both summands in $V=W\oplus U$ are invariant under
$T$, choose a basis of $W$ followed by a basis of $U$. In this basis the
matrix of $T$ has block-diagonal form:
$$
\begin{pmatrix}
T_W & 0 \\
0 & T_U
\end{pmatrix}.
$$
Each block describes the action restricted to one summand, and the zero
off-diagonal blocks express that vectors do not move between the summands.

One invariant subspace alone is not enough to conclude that the whole
operator splits into independent blocks. For example, on $\mathbb R^2$ let
$$
T=\begin{pmatrix}1&1\\0&2\end{pmatrix}.
$$
The line spanned by $e_1=(1,0)$ is invariant. But the complementary line
spanned by $e_2=(0,1)$ is not: $T(e_2)=e_1+2e_2$. Relative to this pair of
lines the matrix is upper triangular, not block diagonal. A block-diagonal
decomposition requires invariant complementary subspaces.

For a family of operators, a decomposition into invariant summands must be
invariant for every operator in that family before the family can be
simultaneously written in block-diagonal form in the adapted basis.

## Sources

- MIT Department of Mathematics, [Algebra I Student Notes](https://ocw.mit.edu/courses/res-18-011-algebra-i-student-notes-fall-2021/mit18_701f21_full_lec_new.pdf), Lecture 11, invariant splittings and block-diagonal form.
- Sheldon Axler, [Linear Algebra Done Right](https://linear.axler.net/), invariant subspaces and direct-sum decompositions.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
