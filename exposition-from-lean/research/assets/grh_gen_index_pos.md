---
type: lemma
title: "Positivity of the generalized index on units"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gen_index_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "genIndex_pos"
  module: "Lib.General.Measure.HaarModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/HaarModulus.lean"
  lines: "78-78"
---

## Statement

Let $`R`$ be a locally compact commutative topological ring and let $`a \in R^\times`$ be a unit. Then the [generalized index](../definitions/grh_gen_index_2.md) satisfies $`\mathrm{ind}_R(a) > 0`$.

## Proof

By definition, on a unit $`a \in R^\times`$, $`\mathrm{genIndex}(a) = \mathrm{distribHaarChar}_R(a)^{-1}`$. Since the distributive Haar character takes strictly positive values, its inverse is strictly positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/HaarModulus.lean#L78-L78)

```lean
lemma genIndex_pos (a : Rˣ) : 0 < genIndex a.1 := by simp [genIndex, distribHaarChar_pos]
```
