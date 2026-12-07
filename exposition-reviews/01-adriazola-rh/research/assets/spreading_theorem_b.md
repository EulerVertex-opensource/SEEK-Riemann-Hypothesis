---
type: theorem
title: "Spreading the source forms (Theorem B)"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 10, Theorem B, p. 31"
depends_on: [translate_from_two_hs_estimates, greedy_translate_selection, ramified_restriction_loss, projected_near_estimate, target_dimension_bound]
uses_definitions: [hypothesis_f0_admissible_filling, hypothesis_f1_period_series, hypothesis_f2_near_pair_lattice, hypothesis_f3_expansion_by_links, hypothesis_f4_cutoff_frame_box, hypothesis_f5_conjugacy_average, hypothesis_f6_open_reduction_moment, hypothesis_f7_trace_and_degree, datum_spaces_and_maps, admissible_datum]
tags: [part2_determinant]
---
Let $D$ be an [admissible datum](../definitions/admissible_datum.md), with the normalized maps $P_g$ ($g\in G$) and dimensions $d_S,d_T$. Under hypotheses F0--F7 of §10.6,

$$
d_T>0,\qquad
|t|d_S\le5d_T\log(1+2b^2),\qquad
\dim\sum_{g\in t}P_g(S)\ge(1-4/b^2)d_T \tag{10.1}
$$
for one finite set $t\subseteq G$.
The arithmetic hypotheses give the two estimates
(10.2) and (10.3) on the same scaled map.

The two estimates referred to are (10.2) and (10.3) of the source: $\|Q\Pi^{\rm sc}\mathrm{pr}_Z\|_{HS}^2\ge\dim Z-5b^{-4}d_X$ for $Z\subset X$, and $d_T\sum_{g\in G}\|\Pi^{{\rm sc}*}\rho(g)\Pi^{\rm sc}\|_{HS}^2\le|G|(1+9b^{-4})d_X^2$.

## Proof

The source proves Theorem B in Sections 10.1–10.5 (Hilbert–Schmidt translate selection, greedy selection, restriction loss, arithmetic origin of the moments, cutoff error), not reproduced here.
