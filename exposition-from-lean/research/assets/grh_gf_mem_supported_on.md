---
type: lemma
title: "Membership in the finite adelic unitary subgroup supported on a set of places"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_gf, grh_gf_at_place, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf.mem_supportedOn"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "64-65"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, let $`S`$ be a set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`g \in`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md). Then $`g`$ belongs to the [supported subgroup](../definitions/grh_supported_on.md) $`\mathrm{supportedOn}(n, S)`$ if and only if for every finite place $`w`$ with $`w \notin S`$ and $`\bar{w} \notin S`$, the [local component](../definitions/grh_gf_at_place.md) $`g_w`$ equals $`1`$.

## Proof

This follows directly by unfolding the definition of $`\mathrm{supportedOn}(n, S)`$ in terms of the local components at places outside $`S \cup \bar{S}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L64-L65)

```lean
@[simp low] lemma Gf.mem_supportedOn : g ∈ supportedOn n S ↔ ∀ w ∉ S, star w ∉ S →
  g.atPlace w = 1 := by simp
```
