---
type: lemma
title: "Floor group H_l is contained in unitriangular group Q_l"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_split_gram, grh_bessel_index, grh_floor_of, grh_fi_level, grh_shape_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_unitriGroup_of_mem_floorGroup"
  module: "Lib.DiscreteSeries.Bruhat.FloorGroups"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/FloorGroups.lean"
  lines: "143-143"
  statement_hash: "c33988a5a344"
  proof_hash: "09254fbf0649"
---

## Statement

Let $`A`$ be a commutative ring with involution, $`\mathfrak s=(\varrho,\kappa,k_0)`$ a shape, $`T`$ a square matrix over $`A`$ indexed by $`\kappa\sqcup\{z\}`$, and $`l`$ a natural number. Let $`U(J_T)`$ be the unitary group of the [split Gram matrix](../definitions/grh_split_gram.md) $`J_T`$, viewed as a subgroup of the general linear group over the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$. Let $`H_l`$ be the subgroup of $`U(J_T)`$ of elements $`g`$ whose matrix entries satisfy $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{fl}(j)< l`$, for all rows $`i`$, where $`\mathrm{fl}`$ is the [floor](../definitions/grh_floor_of.md). Let $`Q_l`$ be the subgroup of $`U(J_T)`$ of elements with $`g_{ij}=\delta_{ij}`$ whenever $`\mathrm{lev}(j)\le\mathrm{lev}(i)`$ and ($`\max(\mathrm{fl}(j),\mathrm{lev}(j))< l`$ or $`n< l`$), where $`\mathrm{lev}`$ is the [level](../definitions/grh_fi_level.md) and $`n=\varrho+1`$ is the [number of vectors in the frame](../definitions/grh_shape_n.md). Then every $`g\in H_l`$ lies in $`Q_l`$.

## Proof

Every entry $`(i,j)`$ constrained in $`Q_l`$ has $`\mathrm{fl}(j)< l`$. Either $`\mathrm{fl}(j)\le\max(\mathrm{fl}(j),\mathrm{lev}(j))< l`$, or $`n< l`$ and $`\mathrm{fl}(j)\le n`$ for every index. So it is an identity entry for $`g\in H_l`$; no use of the form is needed.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/FloorGroups.lean#L143-L143)

```lean
@[simp] lemma mem_unitriGroup_of_mem_floorGroup : g ∈ GT l → g ∈ unitriGroup l := by grind
```
