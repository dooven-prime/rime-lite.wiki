# Boolean Support and Numeric Matrix Products

The **support** of a matrix records which entries are nonzero and forgets
their values. For a matrix $A$, write $\operatorname{supp}(A)_{ij}=1$ when
$A_{ij}\ne0$ and $0$ otherwise. Its support can be viewed as a directed
graph: a nonzero entry is an edge from its row index to its column index.

Let $A$ be an $m\times n$ matrix and $B$ an $n\times p$ matrix over a
field. The ordinary product is
$$
(AB)_{ij}=\sum_{k=1}^n A_{ik}B_{kj}.
$$
The Boolean product of their support patterns instead uses logical AND for
each intermediate index and OR to combine the possibilities:
$$
(\operatorname{supp}(A)\odot\operatorname{supp}(B))_{ij}
=\bigvee_{k=1}^n(\operatorname{supp}(A)_{ik}\wedge\operatorname{supp}(B)_{kj}).
$$
This Boolean entry is 1 exactly when there is at least one two-step support
path from $i$ through some $k$ to $j$.

Every nonzero entry of the ordinary product requires such a path, so
$$
\operatorname{supp}(AB)\leq
\operatorname{supp}(A)\odot\operatorname{supp}(B)
$$
entrywise. The reverse implication can fail because the ordinary product
sums values with signs or other field elements, which can cancel. For
example,
$$
A=\begin{pmatrix}1&1\end{pmatrix},\qquad
B=\begin{pmatrix}1\\-1\end{pmatrix}.
$$
There are two support paths from the row of $A$ to the column of $B$, but
$AB=1-1=0$. The Boolean support product is 1 while the support of the numeric
product is 0.

If all entries are nonnegative real numbers, no such cancellation is
possible, and a support path does imply a positive product entry. The field
or semiring and its addition law therefore matter when interpreting a support
graph.

## Sources

- Eric Lehman, F. Thomson Leighton, and Albert R. Meyer, [Mathematics for Computer Science, Chapter 9, Problem 9.10](https://ocw.mit.edu/courses/6-042j-mathematics-for-computer-science-spring-2015/mit6_042js15_textbook.pdf), Boolean matrix multiplication and relation composition.
- MIT OpenCourseWare, [Linear Algebra: Matrix Operations](https://ocw.mit.edu/courses/3-016-mathematics-for-materials-scientists-and-engineers-fall-2005/pages/lecture-notes/), matrix multiplication and entrywise formulas.

Further reading on RIME: [repository](https://github.com/dooven-prime/rime-lite).
