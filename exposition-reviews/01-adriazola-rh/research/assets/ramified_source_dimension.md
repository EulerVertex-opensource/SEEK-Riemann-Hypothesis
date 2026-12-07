---
type: lemma
title: "Dimension of the ramified source"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 9.1, eq. (9.3), p. 19"
depends_on: []
uses_definitions: [admissible_datum, datum_spaces_and_maps, ramified_source_operators]
tags: [part2_determinant, section9_short_forms]
---
With $S=\bigcap_w\ker S_w$ the ramified source at the $f$ chosen places $w\mid N$,

$$
d_S\ge\left(1-\frac f{N-1}\right)d_X\ge d_X/2. \tag{9.3}
$$
Here $f/(N-1)\le b^{-8}\le1/2$. This factor of two will enter only at the end of the index calculation.

*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The same operators control the change of dimension. A vector fixed by $T_w$ descends to the level enlarged by that translation. The relative index is at least $N-1$, since its first $N-1$ powers have distinct cosets. At the enlarged free level every class has as many lifts as the relative index. Evaluation on classes therefore gives $\dim\ker(1-T_w)\le d_X/(N-1)$. For two endomorphisms, $B$ maps $\ker(AB)$ to $\ker A$ with kernel contained in $\ker B$. Iteration and rank-nullity now give *[the display that follows in the source is the one stated above]*
