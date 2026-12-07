---
type: proposition
title: "One matrix for all allowed twists (Theorem A(b))"
status: draft
source:
  kind: original
  paper_id: adriazola2026
  location: "Proposition 9.6, p. 29"
depends_on: [simultaneous_local_clearing, local_error_budget, ramified_source_dimension]
uses_definitions: [hypothesis_aloc_weyl_model, hypothesis_aloc_seesaw_kernels, hypothesis_aloc_small_and_marked_primes, hypothesis_aloc_level_prime, index_le, datum_spaces_and_maps, m_fold_twist_and_integrality, main_height, clearing_index_divisibility]
tags: [part2_determinant]
---
Work under $\mathsf A_{\rm loc}$.
For any finite translate set $t$, any family of $y_i=P_{g_i}\phi_i$ with $g_i\in t$ and $\phi_i\in\mathcal I$ satisfies $\operatorname{IndexLe}(y,2|t|d_SU)$.

## Proof

Fix $p,\iota$. Lemma 9.5, restricted to $M_\iota\cap S$, and (9.14) prove existence of a common error witness. Use precisely the witness $e_p$ selected in $c_B$, with its corresponding ramified clearing modules. Apply its clearing property to the preimages belonging to a single translate $g$. Its matrix has determinant valuation at most $d_Xe_p$. Each cleared source row $v$ remains ramified. For every allowed twist choose the seesaw datum for that twist. The chain of $z_v$ has valuation at least $\gamma_p-e_p$, and $|c_B|_p=p^{\lfloor\gamma_p-e_p\rfloor}$. Thus the scaled chain is integral for all the twists. At primes outside $\mathcal P\cup\{N\}$ the same formula holds with zero exponent.

Projection and translation preserve this assertion. Indeed the finite group character formula writes each $|G|e_0(t')$ as a sum of character values times integer dimensions, hence as an algebraic integer. The lifted first-block translates preserve integral values, so summing their integral multiples stays in the lattice. By linearity each cleared row of the $y_i$ for this $g$ is integral under every allowed lift. Partition the indices by one witness $g_i$ each and place the matrices for the nonempty parts on the diagonal. Determinant valuations add. Thus $\delta_p=|t|d_X e_p$ works simultaneously at all $\iota$ above $p$. By the selected witness budget and (9.3), its total logarithmic cost is at most $2|t|d_SU$. The empty family uses the determinant $1$.
