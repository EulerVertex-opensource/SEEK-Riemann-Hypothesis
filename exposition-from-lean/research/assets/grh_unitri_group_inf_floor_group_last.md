---
type: lemma
title: "Intersection of the unitriangular and floor subgroups at the last frame position"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_top, grh_shape_n, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unitriGroup_inf_floorGroup_last"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "140-141"
  statement_hash: "50f74a523444"
  proof_hash: "b6ea39bb8914"
---

## Statement

Let $`A`$ be a commutative ring with involution. Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any $`A`$-valued matrix indexed on both axes by $`\kappa\sqcup\{z\}`$. Set $`n=\varrho+1`$, and let $`t=\varrho`$ be the natural-number value of the last position in $`\mathrm{Fin}(n)`$. In the group $`G`$ of invertible matrices preserving the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$ of $`T`$, write $`H_l`$ for the subgroup fixing the basis vectors whose indices have [floor](../definitions/grh_floor_of.md) below $`l`$ and $`Q_l`$ for the [unitriangular subgroup](grh_mem_unitri_group.md), for $`l\in\mathbb N`$. Then
```math
Q_{t+1}\cap H_t=H_n.
```

## Proof

An element of $`H_n`$ lies in $`H_t`$, and it lies in $`Q_n`$ because every column constrained in $`Q_n`$ is some $`e_a`$ or $`z`$, of [floor](../definitions/grh_floor_of.md) below $`n`$. Conversely, for $`g\in Q_n\cap H_t`$ only column $`z`$ remains to be checked. Write $`\mathrm{lev}`$ for the [level function](../definitions/grh_fi_level.md) on the split index set. Since $`\mathrm{fl}(z)=\mathrm{lev}(z)=\varrho< n`$, it is an identity column in all rows of level at least $`\varrho`$. In the rows $`e_a`$ it is an identity column as well, because $`g`$ fixes $`e_a^*`$ and preserves its pairing with $`e_a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L140-L141)

```lean
lemma unitriGroup_inf_floorGroup_last : unitriGroup (𝔰.top + 1) ⊓ GT 𝔰.top =
  T.GT 𝔰.n := by ext; grind
```
