---
type: lemma
title: "Local valuation criterion for the conjugated last-column indicator"
status: draft
source:
  kind: note
depends_on: [grh_is_split_level_pi_places, grh_nat_cast_mem]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_data_x, grh_last_col_datum, grh_diag_point_n, grh_non_induced_places, grh_pi_places, grh_is_split_level_diag_n, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_is_split_level, grh_data_pi, grh_is_split_level_lift_fn, grh_gf_at_place]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.lastColDatum_conj_ne_zero_iff"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "84-95"
  statement_hash: "d92aea07bf70"
  proof_hash: "d9edd8eca785"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the associated [CM number field](../definitions/grh_data_e.md) and $`N`$ for its [chosen prime level](../definitions/grh_data_n_2.md). Fix a ring homomorphism $`\iota_N:\mathbb C\to\mathbb C_N`$, where $`\mathbb C_N`$ is the completed algebraic closure of $`\mathbb Q_N`$. Let $`S_N`$ be the set of [conjugates of the finite places induced](../definitions/grh_non_induced_places.md) by composing the chosen CM-type embeddings of $`E`$ with $`\iota_N`$. Assume that $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$, with split-level structure $`\Lambda`$. Thus $`S_N`$ is disjoint from its conjugate, each $`w\in S_N`$ has residue field of order $`N`$ and $`v_w(N)=\rho`$, and a finite place divides $`N`$ exactly when it or its conjugate belongs to $`S_N`$. Here $`v_w`$ is the multiplicative valuation on the completion $`E_w`$ and $`\rho=\exp(-1)`$ is the value of a uniformizer in the multiplicative value group with zero. Let $`\mathcal P_\pi`$ be the set of [finite places dividing](../definitions/grh_pi_places.md) the [chosen integer](../definitions/grh_data_pi.md) $`\pi`$.

For $`j\in\mathbb N`$, let $`I_{X_j}=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`j`$, with $`\mathrm{Fin}(n_j-1)=\{0,\dots,\max(n_j-1,0)-1\}`$ and $`*`$ the distinguished last index. Let $`d=d_{N,j}`$ be the [diagonal finite adelic unitary element at level](../definitions/grh_diag_point_n.md) $`N`$, obtained by applying the split-level homomorphism $`\iota_{S_N}`$ to the tuple of diagonal matrices on $`I_{X_j}`$ whose last diagonal entry is $`N`$ at $`w\in S_N\cap\mathcal P_\pi`$ and $`1`$ at $`w\in S_N\setminus\mathcal P_\pi`$, with all other diagonal entries equal to $`1`$. Write $`e_*`$ for the last standard basis vector over $`(\mathbb Z/N\mathbb Z)^{S_N}`$. The complex-valued function $`\mathbf 1^{\mathrm{col}}_{e_*}`$, the [last-column indicator](../definitions/grh_last_col_datum.md), is the indicator of matrices over $`\prod_{w\in S_N}E_w`$ whose entries are integral and whose last column reduces to $`e_*`$ in the residue fields identified with $`\mathbb Z/N\mathbb Z`$.

For every $`j\in\mathbb N`$ and every $`k\in G_f(E,I_{X_j})`$, the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) for the identity form on $`I_{X_j}`$, the value of this indicator on the underlying matrix of $`(d^{-1}kd)_{S_N}`$, the components at the places of $`S_N`$, is nonzero if and only if for every finite place $`w\in S_N`$ all three conditions below hold. Write $`k_w`$ and $`(k^{-1})_w`$ for the local matrices at $`w`$, $`\bar w`$ for the conjugate place, and $`I`$ for the identity matrix.

- For every $`b,c\in I_{X_j}`$, $`v_w((k_w)_{bc})\le 1`$.
- If $`\bar w\in\mathcal P_\pi`$, then for every $`b\in I_{X_j}`$, $`v_{\bar w}(((k^{-1})_{\bar w}-I)_{*b})\le\rho`$.
- If $`w\in\mathcal P_\pi`$, then for every $`b\in I_{X_j}`$, $`v_w((k_w-I)_{*b})\le\rho`$.

## Proof

Fix $`j`$ and $`k`$. By the definitions of the last-column indicator and of the [inflation](../definitions/grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda`$, and by membership in the integral subring of a product of completions, the indicator is nonzero exactly when, at every $`w\in S_N`$, the component $`C_w=(d^{-1}kd)_w`$ has integral entries and its last column reduces to the last standard basis vector. Indeed, the defining value in this case is $`1\in\mathbb C`$, and in every other case it is $`0`$. For integral entries, the valuation criterion for equality under split-level reduction tests the last-column reduction by requiring $`v_w(((C_w)_{b*}-\delta_{b*})/N)\le 1`$ for every $`b\in I_{X_j}`$. The representatives of the residues $`0`$ and $`1`$ are $`0`$ and $`1`$ because $`N`$ is prime. Since the image of $`N`$ is nonzero in $`E_w`$ and $`v_w(N)=\rho`$, multiplicativity gives the equivalent test

```math
v_w((C_w-I)_{b*})\le\rho \qquad (b\in I_{X_j}).
```

Every $`w\in S_N`$ divides $`N`$, since [the level belongs to every prime ideal in the split set](grh_nat_cast_mem.md). Since $`\mathcal P_\pi`$ [is a split level](grh_is_split_level_pi_places.md) at $`N`$, its last condition gives $`w\in\mathcal P_\pi`$ or $`\bar w\in\mathcal P_\pi`$, and its first condition makes these two possibilities mutually exclusive.

Fix $`w\in S_N`$ and put $`A=k_w`$. Since $`g\mapsto g_w`$ is a group homomorphism and restriction to the split places recovers the original matrix, $`C_w=d_w^{-1}A d_w`$ with $`d_w`$ the $`w`$-component of the [diagonal matrix](../definitions/grh_is_split_level_diag_n.md) $`\mathrm{diag}(1_{\mathrm{Fin}(n_j-1)},N_{\mathcal P_\pi})`$. Suppose first that $`w\in\mathcal P_\pi`$. The diagonal entry of $`d_w`$ at $`*`$ is $`N`$ and the other diagonal entries are $`1`$. Multiplying on the left and right by the respective diagonal matrices gives

```math
(C_w)_{bc}=A_{bc}\ (b,c\ne *),\qquad (C_w)_{**}=A_{**},\qquad
(C_w)_{*c}=A_{*c}/N\ (c\ne *),\qquad (C_w)_{b*}=N A_{b*}\ (b\ne *).
```

For $`c\ne *`$, integrality of $`(C_w)_{*c}`$ is equivalent to $`v_w(A_{*c})\le\rho`$, which also implies integrality of $`A_{*c}`$ because $`\rho\le 1`$. For $`b\ne *`$, the last-column test is $`v_w(N A_{b*})\le\rho`$, equivalent to $`v_w(A_{b*})\le 1`$ by cancellation of the positive value $`\rho`$. This test also ensures integrality of $`(C_w)_{b*}`$. Integrality of the unchanged entries is precisely their integrality in $`A`$, and the diagonal part of the last-column test is $`v_w(A_{**}-1)\le\rho`$. Together these equivalences give exactly the first and third conditions of the statement at $`w`$. The second condition holds vacuously in this case.

Suppose instead that $`\bar w\in\mathcal P_\pi`$. Then $`d_w=I`$, so $`C_w=A`$. Its integrality gives the first condition, and the column test requires $`v_w((A-I)_{b*})\le\rho`$ for every $`b\in I_{X_j}`$. Applying the description of local components at conjugate places to $`k^{-1}`$ gives

```math
(k^{-1})_{\bar w}=\bigl(\overline{A}\bigr)^{\mathsf T},
```

where $`a\mapsto\bar a`$, $`E_w\to E_{\bar w}`$, is complex conjugation between completions, acting entrywise. This ring homomorphism preserves $`0`$ and $`1`$, so the $`(*,b)`$ entry of $`(k^{-1})_{\bar w}-I`$ is the conjugate of the $`(b,*)`$ entry of $`A-I`$. Since complex conjugation preserves the valuation on completions, these entries have the same valuation. Thus the column test is equivalent to the second condition, and the third condition holds vacuously. The two cases exhaust $`S_N`$, so imposing the local tests at every $`w\in S_N`$ gives the asserted equivalence.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L84-L95)

```lean
lemma Data.lastColDatum_conj_ne_zero_iff {j} (k : Gf _ (D.X j)) : l.lastColDatum lastBasisVector
  (atPlaces _ ((D.diagPointN j)⁻¹ * k * D.diagPointN j)).1 ≠ 0 ↔ ∀ w ∈ D.nonInducedPlaces, (∀ b c,
  v (k.atPlace w b c) ≤ 1) ∧ (star w ∈ D.piPlaces → ∀ b, v (((k⁻¹.atPlace (star w)).1 - 1) (.inr ())
  b) ≤ exp (-1)) ∧ (w ∈ D.piPlaces → ∀ b, v (((k.atPlace w).1 - 1) (.inr ()) b) ≤ exp (-1)) := by
  simp [Subtype.forall', l.3, liftFn_apply, mem_O_locProd, ← map_inv, ZMod.val_one, diagN,
    lastColDatum, ← forall_and, @forall_comm _ D.nonInducedPlaces, div_le_one₀, -Subtype.forall,
    reduction_eq_iff, @funext_iff (_ ⊕ _), k⁻¹.atPlace_star rfl, show ∀ b c w,
    atPlaces D.nonInducedPlaces k b c w = k.atPlace w b c by tauto]
  congr! 1; split <;> simp [inv_mul_cancel_of_invertible, *, l.3, inv_mul_le_one₀, mul_right_comm,
    D.isSplitLevel_piPlaces.1, ((D.isSplitLevel_piPlaces.4 _).1 (l.natCast_mem ..)).resolve_left]
  grind [mul_le_one', show exp (-1) ≤ 1 by tauto]
  simp [← v_conjLoc rfl (k.atPlace _ _ _ - 1)]
```
