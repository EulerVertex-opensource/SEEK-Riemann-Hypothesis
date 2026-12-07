---
type: definition
title: "Conjugated CM-type embedding into a normed field"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "weightEmbedding"
  module: "Lib.ClassField.Places.UnramifiedCharacters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Places/UnramifiedCharacters.lean"
  lines: "109-109"
---

## Statement

Let $`E`$ be a field equipped with a [CM type](../definitions/grh_cm_type_2.md) $`\Phi`$, let $`F`$ be a normed field, let $`\iota : \mathbb{C} \to F`$ be a ring homomorphism, and let $`v`$ be an infinite place of $`E`$. The *weight embedding* $`\mathrm{weightEmbedding}(\iota, v) : E \to F`$ is the ring homomorphism
```math
x \longmapsto \iota\bigl(\Phi_v(\overline{x})\bigr),
```
obtained by composing the complex conjugation $`\mathrm{starRingEnd}_E`$ on $`E`$, the CM-type embedding $`\Phi_v : E \to \mathbb{C}`$ at $`v`$, and $`\iota`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Places/UnramifiedCharacters.lean#L109-L109)

```lean
noncomputable abbrev weightEmbedding (ι : ℂ →+* F) v :=
  (ι.comp (Φ v)).comp (starRingEnd E)
```
