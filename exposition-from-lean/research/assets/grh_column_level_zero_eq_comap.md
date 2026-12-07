---
type: lemma
title: "The Stage-Zero Column Level as a Pullback of the Principal Congruence Subgroup"
status: draft
source:
  kind: note
depends_on: [grh_incl_h_fin_mem_lat_stabilizer, grh_reduction_incl_h_fin_eq_one_iff]
uses_definitions: [grh_column_level, grh_filling, grh_level_of_2, grh_data_2, grh_incl_h_fin, grh_filling_g_fin, grh_chosen_place, grh_congruence_gl, grh_chosen_level, grh_data_chosen]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.columnLevel_zero_eq_comap"
  module: "New.Filling.FillingData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/FillingData.lean"
  lines: "144-149"
  statement_hash: "fde3fadf9351"
  proof_hash: "885a2d300b74"
---

## Statement

For every parameter record $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, let $`E`$ be the CM field of $`D`$ and $`S=\mathrm{filling}(D)`$ the [filling datum attached](../definitions/grh_filling.md) to $`D`$. Let $`\iota`$ be the [finite adelic inclusion](../definitions/grh_incl_h_fin.md) of $`U(X_0)(\mathbb A_{E,f})`$ into $`G^{\mathrm{lat}}_f`$, the [finite adelic unitary group](../definitions/grh_filling_g_fin.md) of $`Y_0`$ written in the lattice basis. Let $`K(g)`$ be the principal congruence subgroup of $`S`$, the kernel of reduction at the chosen places, viewed as a subgroup of $`G^{\mathrm{lat}}_f`$. Then, as subgroups of $`U(X_0)(\mathbb A_{E,f})`$,

```math
K^{\mathrm{col}}_0=\iota^{-1}\bigl(K(g)\bigr).
```

## Proof

Let $`O`$ be the subring of $`\mathbb A_{E,f}`$ consisting of the adeles integral at every finite place. Here $`K^{\mathrm{col}}_0`$ is the [column congruence subgroup](../definitions/grh_column_level.md) at stage $`0`$. Write $`I=I_{X_0}`$ for the basis index set of $`X_0`$ and $`k_0`$ for its distinguished last index. Let $`\pi_f`$ be the image of the element $`\pi`$ of $`D`$ in $`\mathbb A_{E,f}`$ and let $`\mathcal P_i`$ be the set of places underlying the [chosen places above](../definitions/grh_chosen_place.md) $`g_i`$ for $`i\in\{0,1\}`$. Fix $`k\in U(X_0)(\mathbb A_{E,f})`$.

By the definition of $`K^{\mathrm{col}}_0`$, membership in the stage-zero column level requires two conditions. The factor given by the [row congruence subgroup](../definitions/grh_congruence_gl.md) requires $`k\in\mathrm{GL}_I(O)`$ and

```math
k_{k_0j}-\delta_{k_0j}\in O\pi_f\qquad\text{for every }j\in I,
```

where $`\delta_{k_0j}`$ is the $`(k_0,j)`$ entry of the identity matrix. Here $`\mathrm{GL}_I(O)`$ means that both the matrix and its inverse have entries in $`O`$. The other factor, the [congruence subgroup at the chosen places](../definitions/grh_chosen_level.md) $`K_{\mathrm{chosen}}`$, is the [congruence level subgroup](../definitions/grh_level_of_2.md) for the trivial subgroup of the product of residue-field general linear groups. By the definitions of this level subgroup and of the simultaneous reduction $`\mathrm{red}_{\mathbf w}`$, membership in that factor means that $`k`$ is in the integral unitary subgroup and that its reduction is the identity at every index of the form $`(i,w)`$ with $`w\in \mathcal P_i`$. The integrality requirement is already included in the row condition above, since $`k`$ is unitary. Thus $`k`$ lies in the column level exactly when it satisfies the integral row condition and reduces to the identity at every such pair $`(i,w)`$.

By the definition of $`K(g)`$, $`\iota(k)`$ lies in $`K(g)`$ exactly when it lies in the lattice stabilizer $`K^{\mathrm{lat}}`$ and its reduction there is the identity. The construction of $`\mathrm{filling}(D)`$ gives $`S`$ the shape with index set $`I`$ and distinguished index $`k_0`$, the place families $`\mathcal P_i`$, and the principal finite idele $`\pi`$, whose underlying adele is $`\pi_f`$. Hence [the lattice stabilizer criterion for the finite adelic embedding](grh_incl_h_fin_mem_lat_stabilizer.md) identifies the stabilizer condition with precisely the integral row condition above. Under that condition, [the comparison of identity reductions before and after the lattice-basis inclusion](grh_reduction_incl_h_fin_eq_one_iff.md) identifies the $`(i,w)`$ component of the identity-reduction condition for $`\iota(k)`$ with the condition that $`k`$ reduce to the identity at $`w`$. Equality to the identity in the product is componentwise. Its indices are the same pairs $`(i,w)`$ used by the [projection to the underlying places](../definitions/grh_data_chosen.md), which sends each pair to its underlying place $`w`$.

Both subgroup memberships are therefore equivalent to the same two conditions for every $`k`$. Hence the two subgroups are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/FillingData.lean#L144-L149)

```lean
/-- The level group `Data.columnLevel` on X₀ is the preimage of the principal congruence subgroup
K(g) under the embedding of the finite adelic points of U(X₀) in those of U(Y₀). -/
lemma Data.columnLevel_zero_eq_comap : D.columnLevel 0 =
  D.filling.principalLevel.comap D.filling.inclHFin := by
  ext; simp [columnLevel, Filling.principalLevel, _root_.funext_iff,
    D.filling.reduction_inclHFin_eq_one_iff, levelOf, Sigma.forall,
    D.filling.inclHFin_mem_latStabilizer, -Subtype.forall]
  use by tauto, fun ⟨c, b⟩ ↦ ⟨⟨c.1, b⟩, c⟩
```
