---
type: lemma
title: "Degree of a good-type character"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10.4, \"The cost of projecting to good types\", p. 35"
depends_on: [fitted_primary_character]
uses_definitions: [admissible_datum, datum_spaces_and_maps, hypothesis_f7_trace_and_degree]
tags: [part2_determinant, section10_spreading]
---
At prime $p_i=q$, each of the $f$ fields has $q$ elements.
The prime-wise good idempotent $e_i^{\rm pr}$ is the sum over tuples of labels
of degree $r$ that are allowed at every place and primitive at
at least one place. Allowed means monic squarefree with no root
at zero or at an $M_0$-th root of unity in the field, where
$M_0=q_2$ is the exclusion modulus of §8.
Primitive means irreducible with a root of order $q^r-1$.

For a squarefree label with factor degrees $d_j$, $\sum_jd_j=r$,

$$
\chi(1)=\frac{\prod_{h=1}^{r}(q^h-1)}{\prod_j(q^{d_j}-1)},
\qquad \frac{\chi(1)^2}{|\mathrm{GL}_r(\mathbb F_q)|}
\ge q^{-r}\prod_{h=1}^r(1-q^{-h})\ge w_q,
\qquad w_q=(1-r/q)q^{-r}.
$$
Thus the positive coefficient at the identity of each character
idempotent is at least $w_q$.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The source cites Green [green, §8, Theorem 14 and p. 444] for the degree of the Green character:

For each irreducible factor $p$ of a squarefree label, write
$d=\deg p$ and choose a root in $\mathbb F_{q^d}^\times$.
The faithful identification of this cyclic group with its dual
commutes with raising to $q$, so the degree-$d$ Frobenius
orbit of roots gives a degree-$d$ orbit of characters. The
Hall function $\tau_p$ used in the level projector equals the one-box Green
character of this orbit, in the positive-degree normalization, by
Lemma F.3.
Green's theorem [green, §8, Theorem 14 and p. 444]
gives its degree $\prod_{h=1}^{d-1}(q^h-1)$.
Distinct irreducible factors give distinct orbits. Since the
label is squarefree, parabolic induction of these characters is
the irreducible character indexed by the set of those orbits,
each with partition $(1)$; distinct labels give distinct characters.
The label function is precisely this induction product by construction.
For factor degrees $d_j$, $\sum_j d_j=r$, the inducing parabolic
has index $\prod_{h=1}^r(q^h-1)/\prod_j\prod_{h=1}^{d_j}(q^h-1)$
by the flag count. Multiplying by the inducing degree yields *[the display that follows in the source is the one stated above]*
