---
type: lemma
title: "The floor Weyl element belongs to the floor subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_floor_weyl, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorWeyl_mem_floorGroup"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "193-193"
  statement_hash: "b5648e288725"
  proof_hash: "78a8d7bd6315"
---

## Statement

Let $`A`$ be a commutative ring with involution $`a\mapsto\bar a`$. Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$. Write $`J_T`$ for the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity blocks pairing the $`e`$ and $`e^*`$ blocks of size $`\varrho`$. Let $`U(J_T)`$ be the group of invertible matrices $`g`$ on this full basis satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose. The [floor](../definitions/grh_floor_of.md) of $`e_{a+1}`$ and $`e^*_{a+1}`$ is $`a`$ for $`0\le a<\varrho`$, the floor of $`z`$ is $`\varrho`$, and the floor of each basis vector indexed by $`\kappa`$ is $`\varrho+1`$. Let $`H_l\le U(J_T)`$ be the subgroup fixing every basis vector of floor strictly less than $`l`$.

For every $`l\in\mathbb N`$ and $`c\in A`$, the [Weyl element at floor](../definitions/grh_floor_weyl.md) $`l`$ $`s_l(c)`$ belongs to $`H_l`$. If $`l<\varrho`$ and $`c`$ is a unit, $`s_l(c)`$ sends $`e_{l+1}`$ to $`c e^*_{l+1}`$ and $`e^*_{l+1}`$ to $`\bar c^{-1}e_{l+1}`$ and fixes all other basis vectors. If $`l\ge\varrho`$ or $`c`$ is a nonunit, $`s_l(c)`$ is the identity.

## Proof

The Weyl element $`s_l(c)`$ changes only the columns at the two indices of floor $`l`$, and only when $`l<\varrho`$ and $`c`$ is a unit. So every column of floor below $`l`$ is an identity column.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L193-L193)

```lean
@[simp] lemma floorWeyl_mem_floorGroup {c} : floorWeyl l c ∈ T.GT l := fun _ ↦ by simp; lia
```
