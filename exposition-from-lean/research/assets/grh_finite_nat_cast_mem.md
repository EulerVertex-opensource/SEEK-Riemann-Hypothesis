---
type: lemma
title: "Finiteness of finite places containing a nonzero natural number"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "finite_natCast_mem"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "135-136"
---

## Statement

Let $`K`$ be a number field and let $`n \in \mathbb{N}`$ be nonzero. Then the set of [finite places](../definitions/grh_fin_place.md) $`v`$ of $`K`$ whose prime ideal in $`\mathcal{O}_K`$ contains the image of $`n`$ is finite.

## Proof

A nonzero prime ideal $`v`$ of $`\mathcal{O}_K`$ contains $`n`$ if and only if $`v`$ divides the principal ideal $`(n)`$. Since $`n \neq 0`$ and $`\mathcal{O}_K`$ has characteristic zero, the ideal $`(n)`$ is nonzero, and a nonzero ideal in a Dedekind domain has only finitely many prime factors.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L135-L136)

```lean
lemma finite_natCast_mem n [NeZero n] : {v : FinPlace K | Nat.cast n ∈ v.1}.Finite := by
  simp [← dvd_span_singleton, finite_factors, NeZero.ne]
```
