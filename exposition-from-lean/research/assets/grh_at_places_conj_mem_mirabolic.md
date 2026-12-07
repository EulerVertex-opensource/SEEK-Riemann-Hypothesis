---
type: lemma
title: "Diagonal conjugation sends the column-level subgroup into the local mirabolic subgroup"
status: draft
source:
  kind: note
depends_on: [grh_last_col_datum_conj_ne_zero_iff, grh_mem_column_level, grh_level_of_le_kf, grh_mem_kf_iff]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_column_level, grh_diag_point_n, grh_mirabolic, grh_parameters_2, grh_data_2, grh_data_e, grh_data_n_2, grh_non_induced_places, grh_is_split_level, grh_data_x, grh_data_pi, grh_pi_places, grh_last_col_datum, grh_is_split_level_lift_fn, grh_int_gl_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.atPlaces_conj_mem_mirabolic"
  module: "New.Seesaw.LiftCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/LiftCharacters.lean"
  lines: "97-101"
  statement_hash: "9da8255cae35"
  proof_hash: "36d878a8d59a"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and $`D`$ [admissible data](../definitions/grh_data_2.md) for $`P`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) of $`D`$ and $`N`$ for the [prime level](../definitions/grh_data_n_2.md) selected by $`D`$. Fix an $`N`$-adic place $`\iota_N\colon\mathbb C\to\mathbb C_N`$, and let $`S_N`$ be the set of [conjugates of the finite places induced](../definitions/grh_non_induced_places.md) by composing the embeddings in the CM type of $`E`$ with $`\iota_N`$. Assume that $`S_N`$ is a [split level](../definitions/grh_is_split_level.md) of norm $`N`$. Thus $`S_N`$ is disjoint from its conjugate, every $`w\in S_N`$ has residue-field order $`N`$ and $`v_w(N)=\exp(-1)`$ in the multiplicative valuation, and the places above $`N`$ are exactly those in $`S_N`$ or its conjugate.

For each $`j\in\mathbb N`$, let $`I_{X_j}=\mathrm{Fin}(n_j-1)\sqcup\{*\}`$ be the [basis index set](../definitions/grh_data_x.md) at stage $`j`$, with distinguished last index $`*`$. Write $`G_f(E,I_{X_j})`$ for the [finite adelic unitary group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of the identity Hermitian form on this index set. Let $`K^{\mathrm{col}}_j`$ be the [column congruence subgroup](../definitions/grh_column_level.md), the subgroup at the chosen level whose last row is congruent to the last row of the identity modulo the [chosen algebraic integer](../definitions/grh_data_pi.md) $`\pi`$. Put $`R=\prod_{w\in S_N}E_w`$ and $`O=\prod_{w\in S_N}\mathcal O_w`$. Let $`d_{N,j}`$ be the [diagonal finite adelic unitary element at level](../definitions/grh_diag_point_n.md) $`N`$, the image under the split-level homomorphism $`\iota_{S_N}`$ of the element of $`\mathrm{GL}_{I_{X_j}}(R)`$ with component $`\mathrm{diag}(1,\ldots,1,N)`$ at $`w\in S_N`$ dividing $`\pi`$ and the identity at the other places in $`S_N`$.

For every $`j\in\mathbb N`$ and every $`k\in K^{\mathrm{col}}_j`$, with $`k`$ viewed in $`G_f(E,I_{X_j})`$, one has
```math
(d_{N,j}^{-1} k d_{N,j})_{S_N}\in K_1(N).
```
Here $`g\mapsto g_{S_N}`$ takes the components at the places in $`S_N`$, and $`K_1(N)`$ is the [mirabolic congruence subgroup](../definitions/grh_mirabolic.md), the image in $`\mathrm{GL}_{I_{X_j}}(R)`$ of the matrices in $`\mathrm{GL}_{I_{X_j}}(O)`$ whose entrywise reduction fixes the last standard basis vector in the column module over $`(\mathbb Z/N\mathbb Z)^{S_N}`$.

## Proof

Fix $`j`$ and $`k\in K^{\mathrm{col}}_j`$. Write $`d=d_{N,j}`$ and $`h(x)=(d^{-1}xd)_{S_N}`$ for $`x\in G_f(E,I_{X_j})`$. Let $`\mathcal P_\pi`$ be the set of [finite places dividing](../definitions/grh_pi_places.md) $`\pi`$, and write $`x_w`$ for the component of $`x`$ at $`w`$. Let $`e_*`$ be the last standard basis vector over $`B=(\mathbb Z/N\mathbb Z)^{S_N}`$.

For any $`x\in K^{\mathrm{col}}_j`$, [the local valuation criterion for the conjugated last-column indicator](grh_last_col_datum_conj_ne_zero_iff.md) gives three conditions to verify at each $`w\in S_N`$ for the last-column indicator $`\mathbf 1^{\mathrm{col}}_{e_*}`$ of $`h(x)`$ to be nonzero. First, $`x_w`$ must have integral entries. Indeed, [the local criterion for membership in the column level](grh_mem_column_level.md) puts $`x`$ in the chosen level, which lies in the integral subgroup $`K_0`$ by [the containment of congruence levels](grh_level_of_le_kf.md) in $`K_0`$. Then the [place-by-place test for membership](grh_mem_kf_iff.md) in $`K_0`$ puts $`x_w`$ in $`K_w=\mathrm{GL}_{I_{X_j}}(\mathcal O_w)`$, so its entries lie in $`\mathcal O_w`$. Second, if the conjugate place $`\bar w`$ belongs to $`\mathcal P_\pi`$, the last row of $`(x^{-1})_{\bar w}-I`$ must have entries of valuation at most $`\exp(-1)`$. This follows from the column-level criterion applied to $`x^{-1}`$, since $`K^{\mathrm{col}}_j`$ is a subgroup. Third, if $`w\in\mathcal P_\pi`$, the same bound must hold for the last row of $`x_w-I`$. This follows from the column-level criterion applied to $`x`$.

Let $`f`$ be the indicator on $`I_{X_j}`$-by-$`I_{X_j}`$ matrices over $`B`$ of having last column $`e_*`$. By definition, the [last-column indicator](../definitions/grh_last_col_datum.md) $`\mathbf 1^{\mathrm{col}}_{e_*}`$ is the [inflation](../definitions/grh_is_split_level_lift_fn.md) $`\mathrm{infl}_\Lambda(f)`$, where $`\Lambda`$ denotes the split-level structure of $`(S_N,N)`$; it evaluates $`f`$ on the entrywise reduction of an integral matrix and is zero on a nonintegral matrix. The preceding argument gives nonzero values of this indicator on both $`h(k)`$ and $`h(k^{-1})`$. Conjugation and $`x\mapsto x_{S_N}`$ preserve multiplication and inverses, so $`h(k^{-1})=h(k)^{-1}`$.

Since the inflated indicator is nonzero at both $`h(k)`$ and $`h(k)^{-1}`$, both matrices have entries in $`O`$. Their products in both orders equal the identity over $`R`$, hence also over $`O`$ by injectivity of $`O\hookrightarrow R`$. Thus the first matrix defines an element $`a\in\mathrm{GL}_{I_{X_j}}(O)`$ with image $`h(k)`$ in the [integral general linear subgroup](../definitions/grh_int_gl_2.md). By the inflation formula at $`h(k)`$, the reduction $`\bar a`$ satisfies $`f(\bar a)\ne 0`$, so its last column is $`e_*`$. Multiplying $`\bar a`$ by $`e_*`$ selects that column, so $`\bar a e_*=e_*`$. Consequently $`a`$ lies in the inverse image under reduction of the stabilizer of $`e_*`$, and its image $`h(k)`$ lies in $`K_1(N)`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/LiftCharacters.lean#L97-L101)

```lean
lemma Data.atPlaces_conj_mem_mirabolic {j} (k : D.columnLevel j) :
  atPlaces _ ((D.diagPointN j)⁻¹ * k.1 * D.diagPointN j) ∈ l.mirabolic :=
  have B (k) := (D.lastColDatum_conj_ne_zero_iff _).2 fun w _ ↦ ⟨(mem_Kf_iff.1 (levelOf_le_Kf k.2.1)
    w).isIntMatrix, (D.mem_columnLevel.1 k⁻¹.2).2 _, (D.mem_columnLevel.1 k.2).2 w⟩
  (exists_inclGL_eq (B k) (by simpa [mul_assoc] using! B k⁻¹)).imp (by simp [Units.smul_def, col])
```
