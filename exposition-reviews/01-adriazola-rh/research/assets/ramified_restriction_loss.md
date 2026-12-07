---
type: lemma
title: "The loss from restricting to ramified forms"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.3, eq. (10.7), p. 33"
depends_on: [greedy_translate_selection, ramified_source_dimension]
uses_definitions: [admissible_datum, datum_spaces_and_maps]
tags: [part2_determinant, section10_spreading]
---
For the set $t$ of the greedy selection,

$$
d_X-d_S\le \frac{f}{N-1}d_X\le b^{-8}d_X, \tag{10.7}
$$
$$
\sum_{g\in t}P_g(S)=\sum_{g\in t}B_g(S),\qquad
\dim\sum_{g\in t}P_g(S)\ge(1-4/b^2)d_T.
$$
Consequently (10.1) (Theorem B) follows from (10.2)–(10.3).

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The scalar translations at the $f$ places dividing $\pi$ have
order dividing $N-1$. By the free-level dimension count
in (9.3), the intersection defining $S$ has

$$
d_X-d_S\le \frac{f}{N-1}d_X\le b^{-8}d_X,
$$

using $f\le b$ and $N-1\ge b^9$.

Choose a vector-space complement $X=S\oplus C$. For the
same set $t$, the dimension of
$\sum_g B_g(X)$ is at most that of $\sum_g B_g(S)$ plus
$|t|\dim C$. From (10.5), (10.7),

$$
|t|(d_X-d_S)\le 5 b^{-8}\log(1+2b^2)d_T
\le (2/b^2)d_T .
$$
The last inequality holds, for example, by
$\log(1+2b^2)\le 2b^2$ and $b^4\ge5$.
Multiplying the restricted maps by $c_Bc_{\rm ss}^{-1}$ does not
change their ranges. Therefore

$$
\sum_{g\in t}P_g(S)=\sum_{g\in t}B_g(S),\qquad
 \dim\sum_{g\in t}P_g(S)\ge(1-4/b^2)d_T.
$$

As $d_S\le d_X$, (10.5) also bounds $|t|d_S$.
This proves (10.1) from (10.2)--(10.3).
