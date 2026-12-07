---
type: lemma
title: "Measurability of the floor subgroup of a unitary group"
status: draft
source:
  kind: note
depends_on: [grh_mem_floor_group]
uses_definitions: [grh_place_2, grh_split_gram, grh_floor_of]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "measurableSet_floorGroup"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "305-306"
  statement_hash: "b3ca895cf29a"
  proof_hash: "2e886625868f"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology and a measure-space structure. Fix a shape $`\mathfrak s=(\varrho,\kappa,k_0)`$, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$, and fix $`l\in\mathbb N`$. Assume that $`A`$ carries a [place structure](../definitions/grh_place_2.md) for the given ring, involution, topology, and measure space. Let $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$ and let $`T`$ be any $`I_{\mathrm{mid}}\times I_{\mathrm{mid}}`$ matrix over $`A`$.

Set $`I_{\mathrm{Bessel}}=[\varrho]\sqcup(I_{\mathrm{mid}}\sqcup[\varrho])`$, where $`[\varrho]=\{0,\ldots,\varrho-1\}`$. Let $`J_T`$ be the [split Gram matrix](../definitions/grh_split_gram.md), the block matrix on $`I_{\mathrm{Bessel}}`$ with $`T`$ in the middle diagonal block, identity blocks pairing the two outer copies of $`[\varrho]`$, and zeros elsewhere. Write $`U(J_T)=\{g\in\mathrm{GL}_{I_{\mathrm{Bessel}}}(A):g^*J_Tg=J_T\}`$ for its unitary group, with $`g^*`$ denoting conjugate transpose. The [floor](../definitions/grh_floor_of.md) $`\mathrm{fl}:I_{\mathrm{Bessel}}\to\mathbb N`$ assigns $`a`$ to the index $`a`$ in either outer copy, $`\varrho+1`$ to every index in $`\kappa`$, and $`\varrho`$ to $`z`$.

The floor subgroup
```math
H_l=\{g\in U(J_T): g_{ij}=\delta_{ij}\text{ for every }i,j\in I_{\mathrm{Bessel}}\text{ with }\mathrm{fl}(j)< l\}
```
is measurable in $`U(J_T)`$ with its inherited measurable structure. Here $`\delta_{ij}`$ is the $`(i,j)`$ entry of the identity matrix over $`A`$. When $`l=0`$, there are no column constraints and $`H_0=U(J_T)`$.

## Proof

Each entry map $`g\mapsto g_{ij}`$ is continuous and $`A`$ is Hausdorff, so $`H_l`$, cut out by the equations $`g_{ij}=\delta_{ij}`$ with $`\mathrm{fl}(j)< l`$, is closed in $`U(J_T)`$. The place structure makes the measurable structure on $`U(J_T)`$ the Borel structure of its topology, so $`H_l`$ is measurable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L305-L306)

```lean
lemma measurableSet_floorGroup : MeasurableSet (T.GT l : Set T.G) :=
  (isClosed_of_entries_eq_one mem_floorGroup).measurableSet
```
