---
type: lemma
title: "Extensionality for the finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place, grh_gf, grh_gf_at_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Gf.ext"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "49-49"
---

## Statement

Let $`E`$ be a CM number field, let $`n`$ be a finite index set, and let $`g, k \in`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md). If the [local components](../definitions/grh_gf_at_place.md) $`g_w = k_w`$ agree at every [finite place](../definitions/grh_fin_place.md) $`w`$ of $`E`$, then $`g = k`$.

## Proof

For each matrix entry $`(i, j)`$, equality of the local matrices $`g_w = k_w`$ at every finite place $`w`$ gives $`\mathrm{ev}_w(g_{ij}) = \mathrm{ev}_w(k_{ij})`$ for every finite place $`w`$. Because elements of the finite adele ring $`\mathbb{A}_{E,f}`$ are tuples in a restricted product indexed by the finite places of $`E`$, equality at every coordinate yields $`g_{ij} = k_{ij}`$. Hence the underlying matrices of $`g`$ and $`k`$ in $`M_n(\mathbb{A}_{E,f})`$ agree. Since an invertible matrix has a unique inverse, their images in $`\mathrm{GL}_n(\mathbb{A}_{E,f})`$ are equal, and because $`G_f(E, n)`$ is a subgroup of $`\mathrm{GL}_n(\mathbb{A}_{E,f})`$, it follows that $`g = k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L49-L49)

```lean
@[ext] lemma Gf.ext : (∀ w, g.atPlace w = k.atPlace w) → g = k := Subtype.ext ∘ GL_ext_evalAt
```
