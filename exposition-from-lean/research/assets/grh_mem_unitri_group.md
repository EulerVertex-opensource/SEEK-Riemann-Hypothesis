---
type: lemma
title: "Entrywise criterion for membership in the unitriangular subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fi_level, grh_floor_of, grh_shape_n, grh_split_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_unitriGroup"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "96-97"
  statement_hash: "a605c46aa762"
  proof_hash: "5bcf06460c08"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$, $`M=\kappa\sqcup\{z\}`$, and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$. The [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ of an index is $`a`$ at index $`a`$ in the first block, $`\varrho`$ throughout the middle block, and $`2\varrho-a`$ at index $`a`$ in the last block. Its [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ is $`a`$ at index $`a`$ in either outer block, $`n`$ at each index in $`\kappa`$, and $`\varrho`$ at $`z`$.

Let $`T`$ be an arbitrary $`M\times M`$ matrix over $`A`$, and let $`U(J_T)`$ be the group of invertible $`I\times I`$ matrices $`g`$ satisfying $`g^*J_Tg=J_T`$, where $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) of $`T`$ and $`g^*`$ denotes conjugate transpose. For every $`l\in\mathbb N`$ and every $`g\in U(J_T)`$, membership in the subgroup $`Q_l`$ unitriangular on the first $`l`$ frame vectors is equivalent to the following condition. For every $`i,j\in I`$, if $`\mathrm{lev}(j)\leq\mathrm{lev}(i)`$, then

```math
\bigl(\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< l\ \lor\ n< l\bigr)\ \Longrightarrow\ g_{ij}=\delta_{ij},
```

where $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix over $`A`$.

## Proof

This restates the definition: $`Q_l`$ consists of the elements of $`U(J_T)`$ whose underlying matrices agree with the identity at every entry $`(i,j)`$ satisfying the stated conjunction, written here as a nested implication.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L96-L97)

```lean
lemma mem_unitriGroup : g ∈ unitriGroup l ↔ ∀ i j, level j ≤ level i → floorOf j ⊔ level j < l ∨
  𝔰.n < l → g.1 i j = (1 : Matrix ..) i j := forall₂_congr (by simp)
```
