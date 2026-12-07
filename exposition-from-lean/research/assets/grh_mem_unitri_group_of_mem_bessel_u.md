---
type: lemma
title: "The Bessel unipotent subgroup is contained in every $Q_l$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_fi_level, grh_floor_of, grh_bessel_u]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_unitriGroup_of_mem_besselU"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "118-118"
  statement_hash: "941ac27bd92c"
  proof_hash: "b352b2759013"
---

## Statement

Let $`A`$ be a commutative ring with involution, and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, $`\kappa`$ a finite index set, and $`k_0\in\kappa`$. Write $`M=\kappa\sqcup\{z\}`$ and $`I=\{0,\ldots,\varrho-1\}\sqcup M\sqcup\{0,\ldots,\varrho-1\}`$, where each outer copy is indexed by $`0,\ldots,\varrho-1`$. Let $`T`$ be any $`M\times M`$ matrix over $`A`$, and let $`U(J_T)`$ be the group of invertible $`I\times I`$ matrices satisfying $`g^*J_Tg=J_T`$, where $`g^*`$ is the conjugate transpose and $`J_T`$ is the [split Gram matrix](../definitions/grh_split_gram.md) with middle block $`T`$ and identity pairings between the two outer blocks.

Define the [level](../definitions/grh_fi_level.md) $`\mathrm{lev}`$ to be $`a`$ on index $`a`$ of the first block, $`\varrho`$ on $`M`$, and $`2\varrho-a`$ on index $`a`$ of the last block. Define the [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}`$ to be $`a`$ on index $`a`$ of either outer block, $`\varrho`$ at $`z`$, and $`\varrho+1`$ on $`\kappa`$. The [Bessel unipotent subgroup](../definitions/grh_bessel_u.md) $`\mathsf U`$ consists of the matrices in $`U(J_T)`$ with $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, where $`\delta_{ij}`$ denotes the corresponding entry of the identity matrix. For $`l\in\mathbb N`$, the subgroup $`Q_l`$ consists of the matrices in $`U(J_T)`$ with $`g_{ij}=\delta_{ij}`$ whenever

```math
\mathrm{lev}(j)\le\mathrm{lev}(i)\quad\text{and}\quad\bigl(\max\{\mathrm{fl}(j),\mathrm{lev}(j)\}< l\ \text{or}\ \varrho+1< l\bigr).
```

For every $`l\in\mathbb N`$ and every $`g\in U(J_T)`$, if $`g\in\mathsf U`$, then $`g\in Q_l`$.

## Proof

Every entry $`(i,j)`$ constrained in $`Q_l`$ satisfies $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$, so it is already an identity entry for $`g\in\mathsf U`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L118-L118)

```lean
@[simp] lemma mem_unitriGroup_of_mem_besselU : g ∈ besselU → g ∈ unitriGroup l := by grind
```
