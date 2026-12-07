---
type: lemma
title: "Support of the local unitary embedding at a split finite place"
status: draft
source:
  kind: note
depends_on: [grh_gf_mem_supported_on]
uses_definitions: [grh_at_split, grh_fin_place, grh_loc_field, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "atSplit_mem_supportedOn"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "127-127"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`w`$ be a split [finite place](../definitions/grh_fin_place.md) of $`E`$ ($`\bar{w} \neq w`$). For every $`g \in \mathrm{GL}_n(E_w)`$, its image $`\mathrm{atSplit}_w(g)`$ [↗](../definitions/grh_at_split.md) belongs to $`\mathrm{supportedOn}(n, \{w\})`$ [↗](../definitions/grh_supported_on.md).

## Proof

By construction of $`\mathrm{atSplit}_w`$, its local component at any finite place $`u`$ with $`u \neq w`$ and $`\bar{u} \neq w`$ is $`1`$, which is precisely the [condition for membership](../assets/grh_gf_mem_supported_on.md) in $`\mathrm{supportedOn}(n, \{w\})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L127-L127)

```lean
@[simp] lemma atSplit_mem_supportedOn : atSplit hw g ∈ supportedOn n {w} := by aesop
```
