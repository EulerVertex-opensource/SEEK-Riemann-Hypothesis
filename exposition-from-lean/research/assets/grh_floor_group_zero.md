---
type: lemma
title: "The zeroth floor subgroup is the whole unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "floorGroup_zero"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "132-132"
  statement_hash: "982b04cc3a81"
  proof_hash: "72bbf617133d"
---

## Statement

Let $`A`$ be a commutative ring with involution, let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$, and let $`T`$ be any square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ labels the added singleton. Let $`U(J_T)`$ be the group of invertible matrices $`g`$ on the split basis satisfying $`g^*J_Tg=J_T`$, where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) of $`T`$ and $`g^*`$ is the conjugate transpose. For $`l\in\mathbb N`$, let $`H_l`$ be the subgroup of $`U(J_T)`$ whose elements agree with the identity matrix in every column $`j`$ with $`\mathrm{fl}(j)< l`$, where $`\mathrm{fl}(j)`$ is the [floor of the Bessel basis index](../definitions/grh_floor_of.md) $`j`$. Then $`H_0=U(J_T)`$.

## Proof

Write $`\mathrm{fl}(j)`$ for the [floor](../definitions/grh_floor_of.md) of column $`j`$. Membership in the [floor subgroup](grh_mem_floor_group.md) $`H_0`$ requires identity columns at all indices with $`\mathrm{fl}(j)<0`$. Since floors are natural numbers, this condition is vacuous.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L132-L132)

```lean
@[simp] lemma floorGroup_zero : T.GT 0 = ⊤ := by grind
```
