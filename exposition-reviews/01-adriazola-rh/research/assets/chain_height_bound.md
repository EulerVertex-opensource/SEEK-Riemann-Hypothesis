---
type: proposition
title: "Height bound for the full chain"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.4, eq. (11.12), p. 50"
depends_on: [chain_gram_factorization, single_lift_height_gain]
uses_definitions: [admissible_datum, datum_spaces_and_maps, height_predicate, main_height]
tags: [part2_determinant, section11_lower_determinant]
---
For the regular twist $\eta_\iota$,

$$
\operatorname{ht}\left(\frac{Z(1)}{Z(\eta_\iota)}\right)
\le d_T(b+V-H). \tag{11.12}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

Each $Q_{ij}$ contains $\delta$ ramified ratios, and $1\le j-i\le m$,
so their inverse heights cost at most $m^2\delta x_1\le b$ before
raising to the power $d_T$. Summing (11.10) over
the same $m$ twists $\eta_\iota^j$, using $mkA_0=H$, gives *[the display that follows in the source is the one stated above]*
