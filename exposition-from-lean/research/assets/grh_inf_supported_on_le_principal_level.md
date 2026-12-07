---
type: lemma
title: "Principal level containment for integral unitary matrices supported away from the level"
status: draft
source:
  kind: note
depends_on: [grh_sub_one_mem_span_iff_at_place]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_supported_on, grh_kf, grh_principal_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inf_supportedOn_le_principalLevel"
  module: "Lib.Adelic.CuspForms.SmoothFormPairing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/SmoothFormPairing.lean"
  lines: "23-26"
  statement_hash: "13c817cfb3d2"
  proof_hash: "00bb19c3900a"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`a\in\mathcal O_E`$, and let $`S`$ be any set of finite places of $`E`$. Write $`\mathfrak p_w`$ for the nonzero prime ideal corresponding to a finite place $`w`$, and $`\bar w`$ for its conjugate under the CM involution. Suppose that for every $`w\in S`$, both $`a\notin\mathfrak p_w`$ and $`a\notin\mathfrak p_{\bar w}`$. Then
```math
K_0\cap G_{f,S}\subseteq K(a).
```
Here $`G_f`$ is the [group](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) of invertible matrices indexed by $`n`$ over the finite adeles $`\mathbb A_{E,f}`$ satisfying $`g^*g=1`$, where $`g^*`$ is the conjugate transpose for the induced CM involution. Let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place. Then the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) is $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, and the [subgroup supported](../definitions/grh_supported_on.md) on $`S`$ and its conjugate $`G_{f,S}`$ consists of the elements whose component at $`u`$ is the identity whenever $`u\notin S`$ and $`\bar u\notin S`$. The principal level $`K(a)`$ consists of the elements of $`K_0`$ whose entries in $`g-1`$ all belong to $`a\widehat{\mathcal O}_E`$, with $`a`$ viewed as a finite adele.

## Proof

Let $`g\in K_0\cap G_{f,S}`$. At a finite place $`u`$ with $`a\in\mathfrak p_u`$, the hypothesis gives $`u\notin S`$ and $`\bar u\notin S`$, so $`g_u=1`$; at every other finite place $`a`$ is a unit in $`\mathcal O_u`$ while $`g_u-1`$ is integral. By the place-by-place valuation criterion, every entry of $`g-1`$ therefore lies in $`a\widehat{\mathcal O}_E`$ (if $`a=0`$, then $`S=\varnothing`$ and $`g=1`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/SmoothFormPairing.lean#L23-L26)

```lean
lemma inf_supportedOn_le_principalLevel {S} (h : ∀ w ∈ S, a ∉ w.1 ∧ a ∉ (star w).1) :
  Kf .. ⊓ Gf.supportedOn n S ≤ principalLevel n a :=
  fun _ ⟨b, c⟩ ↦ ⟨b, by simp +contextual (disch := grind [star_star])
  [↓← mem_span_singleton_iff_exists_mul, ↓sub_one_mem_span_iff_atPlace b, Gf.mem_supportedOn.1 c]⟩
```
