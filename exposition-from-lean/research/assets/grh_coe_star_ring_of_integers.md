---
type: lemma
title: "Complex conjugation commutes with the inclusion of the ring of integers"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "coe_star_ringOfIntegers"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "209-209"
---

## Statement

Let $`E`$ be a CM number field. For every $`x \in \mathcal{O}_E`$, the coercion to $`E`$ of the complex conjugate $`\bar{x} \in \mathcal{O}_E`$ equals the complex conjugate in $`E`$ of the coercion of $`x`$.

## Proof

By construction of the star-ring structure on $`\mathcal{O}_E`$, complex conjugation on $`\mathcal{O}_E`$ is the restriction of complex conjugation on $`E`$, so the identity holds by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L209-L209)

```lean
@[simp, norm_cast] lemma coe_star_ringOfIntegers (x : 𝓞 E) : star x = star x.val := rfl
```
