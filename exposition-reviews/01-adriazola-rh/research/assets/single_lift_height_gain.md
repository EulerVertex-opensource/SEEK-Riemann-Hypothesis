---
type: proposition
title: "The height gain in a single lift"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Section 11.3, eq. (11.10), p. 48"
depends_on: [main_pair_ratio_height, compression_height_bound, single_lift_compression_identity, theorem_c_scale_checks]
uses_definitions: [admissible_datum, datum_spaces_and_maps, height_predicate, main_height, hypothesis_c_g_gluing_exchange, hypothesis_c_f_rank_one_values, hypothesis_c_r_arithmetic_twists]
tags: [part2_determinant, section11_lower_determinant]
---
Under inputs G, F and R,

$$
\operatorname{ht}(\rho_{\eta_\iota^j}^{-1})\le k(6B_0-A_0)+10mx_1,
$$
and

$$
\operatorname{ht}\left(\frac{Z_j(1)}{Z_j(\eta_\iota)}\right)
\le d_T\,k(LB_0-A_0)=d_T\left(\frac{V}{m}-kA_0\right). \tag{11.10}
$$
*Notation in this statement is local to the cited part of the source; read it there (`research/papers/adriazola2026/paper.md`).*

## Proof

The three exchange products for the comparison operator are
products of squared critical values with modulus powers.
The unsigned exchange character contributes points $1\le z\le7(m/2)+k/2$,
the two signed flat characters points $1\le z\le m$ and
$1\le z\le m/2$. Reserve for the main-pair estimate the points
$7(m/2)<z\le7(m/2)+k/2$. Since $m$ and $k$ are even, there
are $k/2$ of these, and $7(m/2)+m+m/2=5m$ remaining
ramified points. The ratio of exchange products is therefore
$N_\eta^e(\prod_{a=1}^{k/2}R_{p_a}\prod_{b=1}^{5m}
R_{q_b})^2$, with the prescribed signs on the second product.
This is the partial $L$-value factorization of input G; taking
inverse heights, the squared product doubles the counts, giving

$$
\operatorname{ht}(\rho_{\eta_\iota^j}^{-1})
\le k(6B_0-A_0)+10mx_1.
$$
The scale inequality
$3A_{\rm gl}+rB_0+10mx_1+6kB_0\le kLB_0$
and (11.4), (11.5) now prove *[the display that follows in the source is the one stated above]*
