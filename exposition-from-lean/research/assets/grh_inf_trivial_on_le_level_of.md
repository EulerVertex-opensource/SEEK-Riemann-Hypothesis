---
type: lemma
title: "Integral adelic unitary matrices trivial at the specified places lie in the congruence level"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_level_of_2, grh_kf, grh_trivial_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "inf_trivialOn_le_levelOf"
  module: "Lib.Adelic.Unitary.CongruenceLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/CongruenceLevel.lean"
  lines: "130-131"
  statement_hash: "44dbdee2aff5"
  proof_hash: "e1d6cc9a681c"
---

## Statement

Let $`N`$ be a finite matrix index set, $`I`$ an arbitrary index set, and $`E`$ a CM number field. Let $`\mathbf w=(w_i)_{i\in I}`$ be a family in the set of finite places $`\Sigma_f`$ of $`E`$, the set of nonzero prime ideals of the ring of integers of $`E`$. For a finite place $`v`$, write $`E_v`$ for the completion and $`\kappa_v`$ for the residue field of its ring of integers. Let $`H\leq\prod_{i\in I}\mathrm{GL}_N(\kappa_{w_i})`$ be a subgroup.

Write $`\mathbb A_{E,f}`$ for the ring of finite adeles and $`\widehat{\mathcal O}_E`$ for the subring of adeles integral at every finite place. Set $`G_f=\{g\in\mathrm{GL}_N(\mathbb A_{E,f})\mid g^*g=1\}`$, where $`g^*`$ is the conjugate transpose for the involution induced by CM conjugation. Let $`K_0=G_f\cap\mathrm{GL}_N(\widehat{\mathcal O}_E)`$ inside $`\mathrm{GL}_N(\mathbb A_{E,f})`$ be the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md). For a set $`S`$ of finite places, let $`G_f^{S}`$ be the subgroup of $`G_f`$ trivial at all places of $`S`$, consisting of elements whose local component in $`\mathrm{GL}_N(E_v)`$ is the identity for every $`v\in S`$. Let $`\mathrm{red}_{\mathbf w}\colon K_0\to\prod_{i\in I}\mathrm{GL}_N(\kappa_{w_i})`$ be the simultaneous reduction, sending an element to its reductions modulo the places $`w_i`$. Write $`K(\mathbf w,H)`$ for the [congruence level](../definitions/grh_level_of_2.md), the image of $`\mathrm{red}_{\mathbf w}^{-1}(H)`$ under the inclusion $`K_0\hookrightarrow G_f`$. Then
```math
K_0\cap G_f^{\mathrm{range}(\mathbf w)}\subseteq K(\mathbf w,H).
```

## Proof

An element of $`K_0`$ whose components at all the places $`w_i`$ are the identity reduces to the identity at every $`w_i`$, and the identity of the product lies in $`H`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/CongruenceLevel.lean#L130-L131)

```lean
lemma inf_trivialOn_le_levelOf : Kf .. ⊓ trivialOn n (.range w) ≤ levelOf w H :=
  fun _ k ↦ ⟨⟨_, k.1⟩, H.ker_le_comap _ (funext fun _ ↦ reduceAt_eq_one_of_atPlace (by aesop)), rfl⟩
```
