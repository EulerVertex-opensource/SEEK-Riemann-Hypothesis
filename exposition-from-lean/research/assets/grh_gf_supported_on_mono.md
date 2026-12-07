---
type: lemma
title: "Monotonicity of finite adelic unitary support subgroups"
status: draft
source:
  kind: note
depends_on: [grh_gf_mem_supported_on]
uses_definitions: [grh_fin_place, grh_gf, grh_supported_on]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf.supportedOn_mono"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "75-75"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`S \subseteq T`$ be sets of [finite places](../definitions/grh_fin_place.md) of $`E`$. Then $`\mathrm{supportedOn}(n, S)`$ [↗](../definitions/grh_supported_on.md) $`\le \mathrm{supportedOn}(n, T)`$ as subgroups of $`G_f(E, n)`$ [↗](../definitions/grh_gf.md).

## Proof

By the [membership criterion for supported subgroups](../assets/grh_gf_mem_supported_on.md), if $`g \in \mathrm{supportedOn}(n, S)`$ and $`w`$ satisfies $`w \notin T`$ and $`\bar{w} \notin T`$, then $`w \notin S`$ and $`\bar{w} \notin S`$ since $`S \subseteq T`$, so $`g_w = 1`$. Hence $`g \in \mathrm{supportedOn}(n, T)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L75-L75)

```lean
lemma Gf.supportedOn_mono {T} : S ⊆ T → supportedOn n S ≤ supportedOn n T := by grind
```
