---
type: lemma
title: "Measurability of vectors of a given gauge size"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_2, grh_level_2, grh_gauge, grh_vecs_of_size]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Gauge.measurableSet_vecsOfSize"
  module: "New.RealPlace.FlatCharts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/FlatCharts.lean"
  lines: "92-93"
  statement_hash: "87e28ecd61be"
  proof_hash: "3ef73886e7f2"
---

## Statement

Let $`A`$ be a commutative ring with involution, equipped with a topology, a measure space structure, and a [place structure](../definitions/grh_place_2.md). Let $`\iota`$ be a finite set, let $`\mathfrak{s}`$ be a shape, and fix $`m,j\in\mathbb{N}`$. Let $`T`$ be a form of shape $`\mathfrak{s}`$ over $`A`$ whose split Gram matrix is Hermitian and invertible. Let $`F\in\mathcal L(\iota,T,m)`$ be a [level](../definitions/grh_level_2.md), and let $`\Gamma`$ be a [gauge](../definitions/grh_gauge.md) on $`F`$. Write $`B_j\subseteq A`$ for its scalar size set. For every finite set $`n`$, the set
```math
B_j^n=\{v\in A^n : \forall a\in n,\ v(a)\in B_j\}
```
is measurable in the product $`\sigma`$-algebra on $`A^n`$, where $`A^n`$ denotes the space of functions from $`n`$ to $`A`$.

## Proof

The compactness condition of the gauge gives compactness of $`B_j`$. The place structure makes $`A`$ Polish and hence Hausdorff, so $`B_j`$ is closed. The same structure identifies the measurable sets of $`A`$ with its Borel sets, so $`B_j`$ is measurable.

By the definition of the [vectors of size](../definitions/grh_vecs_of_size.md) $`j`$, the set $`B_j^n`$ is the intersection, over $`a\in n`$, of the sets $`\mathrm{ev}_a^{-1}(B_j)`$, where $`\mathrm{ev}_a(v)=v(a)`$. Each coordinate evaluation is measurable by the definition of the product $`\sigma`$-algebra. Each inverse image is therefore measurable, and their intersection is measurable because $`n`$ is finite. If $`n`$ is empty, the intersection is all of $`A^n`$, which is measurable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/FlatCharts.lean#L92-L93)

```lean
lemma measurableSet_vecsOfSize {n} [Fintype n] :
  MeasurableSet (Γ.vecsOfSize (n := n) j) := .univ_pi' fun _ ↦ (Γ.isCompact_ofSize j).measurableSet
```
