---
type: proposition
title: "From the construction estimates to Dirichlet zeros"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Corollary 12.2, p. 55"
depends_on: [signed_determinant_comparison, analytic_implication_grh, admissible_data_every_scale]
uses_definitions: [permissible_pair, hypothesis_s, determinant_bound_d, hypothesis_aloc_weyl_model, hypothesis_aloc_seesaw_kernels, hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, hypothesis_f0_admissible_filling, hypothesis_f1_period_series, hypothesis_f2_near_pair_lattice, hypothesis_f3_expansion_by_links, hypothesis_f4_cutoff_frame_box, hypothesis_f5_conjugacy_average, hypothesis_f6_open_reduction_moment, hypothesis_f7_trace_and_degree, hypothesis_c_i_target_multiplicity, hypothesis_c_r_arithmetic_twists, hypothesis_c_g_gluing_exchange, hypothesis_c_f_rank_one_values, hypothesis_c_k_rallis_exchanges, hypothesis_c_aux_auxiliary_path]
tags: [part2_determinant, main_result]
---
Suppose that for each [permissible pair](../definitions/permissible_pair.md) $(q_0,d)$ and each $0<\eta<1/100$,
every sufficiently large integer $x$ admits at least one datum from
the construction of Theorem 3.1 at $(q_0,d,\eta,x)$
for which the hypotheses of Theorems A, B and C hold simultaneously.
Then every Dirichlet $L$-function is nonzero in $\Re s>1/2$, with the
principal pole at $1$ excepted, and its zeros in $0<\Re s<1$ lie on
$\Re s=1/2$. In particular, every nontrivial zero of $\zeta(s)$ has real
part $1/2$.

## Proof

Fix $(q_0,d)$ and $\eta$. At each integer $x$ above the threshold for these
parameters choose one such datum $D$. Theorem 12.1 gives
(D) on this very datum, with the signed sum in
(2.5) and the scales of (3.1).
This verifies Hypothesis S. Theorem 1.1 gives
the stated nonvanishing and the assertion about zeros.
