---
type: lemma
title: "Local criterion for membership in the integral adelic general linear group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_eval_at, grh_fin_place, grh_int_gl_2, grh_kw]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_intGL_Ô"
  module: "Lib.Adelic.Adeles.LocalComponents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/LocalComponents.lean"
  lines: "27-28"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set, and let $`g \in \mathrm{GL}_n(\mathbb{A}_{E,f})`$. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles integral at every finite place. Write $`\widehat{\mathcal{O}}_E`$ for the subring of finite adeles integral at every finite place. Then $`g`$ lies in the [integral general linear subgroup](../definitions/grh_int_gl_2.md) $`\mathrm{intGL}_n(\widehat{\mathcal{O}}_E)`$ if and only if for every [finite place](../definitions/grh_fin_place.md) $`w`$ of $`E`$, the image of $`g`$ under [evaluation](../definitions/grh_eval_at.md) at $`w`$ belongs to the local integral subgroup $`K_w = \mathrm{intGL}_n(\mathcal{O}_{E,w})`$ [↗](../definitions/grh_kw.md).

## Proof

Membership of $`g`$ in $`\mathrm{intGL}_n(\widehat{\mathcal{O}}_E)`$ means that every entry of $`g`$ and $`g^{-1}`$ belongs to $`\widehat{\mathcal{O}}_E`$, which by definition of $`\widehat{\mathcal{O}}_E`$ means that at every finite place $`w`$, every entry of $`g_w`$ and $`(g_w)^{-1} = (g^{-1})_w`$ belongs to $`\mathcal{O}_{E,w}`$, that is, $`g_w \in K_w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/LocalComponents.lean#L27-L28)

```lean
lemma mem_intGL_Ô {g} : g ∈ intGL n (Ô E) ↔ ∀ w, g.map (evalAt w) ∈ Kw .. := by
  simp_all [Ô, ← map_inv, iff_def]
```
