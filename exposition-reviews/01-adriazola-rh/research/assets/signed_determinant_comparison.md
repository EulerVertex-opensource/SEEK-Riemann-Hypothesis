---
type: theorem
title: "Signed determinant comparison"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Theorem 12.1, pp. 54-55"
depends_on: [short_forms_and_index, spreading_theorem_b, selection_of_indexed_family, determinant_comparison_theorem_c, main_height_nonnegative]
uses_definitions: [admissible_datum, determinant_bound_d, signed_excess, main_height, index_le, covolume_le, hypothesis_aloc_weyl_model, hypothesis_aloc_seesaw_kernels, hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, hypothesis_f0_admissible_filling, hypothesis_f1_period_series, hypothesis_f2_near_pair_lattice, hypothesis_f3_expansion_by_links, hypothesis_f4_cutoff_frame_box, hypothesis_f5_conjugacy_average, hypothesis_f6_open_reduction_moment, hypothesis_f7_trace_and_degree, hypothesis_c_i_target_multiplicity, hypothesis_c_r_arithmetic_twists, hypothesis_c_g_gluing_exchange, hypothesis_c_f_rank_one_values, hypothesis_c_k_rallis_exchanges, hypothesis_c_aux_auxiliary_path]
tags: [part2_determinant, main_result]
---
For an admissible $D$ assume the construction hypotheses of
Theorems A, B and C as specified in
Sections 9, 10.6 and 11.8.
Then the signed excess of this datum satisfies (D).

## Proof

Use the set $t$ and the actual ordered family from (10.14).
The vector $y_i=P_{g_i}\phi_i$ has $g_i\in t$ and
$\phi_i\in\mathcal S\subset\mathcal I$, where $\mathcal S$ is the short
set of Theorem 9.1. Write $h=H-m\mathcal T_D+V$.
For a fixed $\sigma$, the matrix in (8.3) is the Gram matrix of
the columns $G_{\rm cl}^{1/2}v_\sigma(y_i)$ in an ordinary Euclidean
complex vector space. Gram--Schmidt gives a determinant equal to the
product of their squared orthogonal residual lengths, hence at most
$\prod_i N_\sigma(y_i)\le e^{nh}$. A dependent family has determinant
zero and satisfies the same inequality. This works for every $\sigma$
even when $h<0$. It proves $\operatorname{CovolumeLe}(y,c)$ with

$$
c=n(H-m\mathcal T_D+V). \tag{12.2}
$$
For the index, the same $\phi_i$ are integral, with the same witnesses
$g_i\in t$. The index estimate (9.1) therefore gives the budget $2|t|d_SU$.
The bound on $|t|d_S$ in (10.1), multiplied by $2U>0$, gives

$$
2|t|d_SU\le d_TJ,\qquad J=10U\log(1+2b^2). \tag{12.3}
$$
Increasing the budget in (8.2) preserves the local matrices,
so $\operatorname{IndexLe}(y,\Delta)$ holds with $\Delta=d_TJ$.

The vectors are independent and $(1-4/b^2)d_T\le n\le d_T$, exactly
the rank assumptions of Theorem C. Its completed basis retains these
original first $n$ columns. Substituting (12.2) and
(12.3) into (11.16) gives

$$
d_T(H-3V)\le n(H-m\mathcal T_D+V)+2d_TJ.
$$
The coefficient of $H$ after rearrangement is $n-d_T\le0$, giving

$$
nm\mathcal T_D\le(n-d_T)H+(n+3d_T)V+2d_TJ\le d_T(4V+2J). \tag{12.4}
$$
Admissibility gives $L\ge128$ and $b\ge3$, whence $4/b^2\le1/2$.
Theorem B gives $d_T>0$, so $0<d_T/2\le n\le d_T\le2n$.
Since $4V+2J\ge0$, division by $n$ bounds $m\mathcal T_D$ by $2(4V+2J)$.
Finally $1+2b^2\le b^3$ for $b\ge3$, so
$J\le30UL=30V$. It follows that

$$
m\mathcal T_D\le2(4+60)V=128faL^4\le faL^5 .
$$
