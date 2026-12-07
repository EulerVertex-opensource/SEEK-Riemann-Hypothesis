---
type: definition
title: "Evaluation of a finite adele at a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_loc_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "evalAt"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "80-80"
---

## Statement

Let $`E`$ be a number field and let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$. The evaluation map $`\mathrm{evalAt}_w \colon \mathbb{A}_{E,f} \to E_w`$ is the ring homomorphism from the [finite adele ring](../definitions/grh_af.md) to the [completion](../definitions/grh_loc_field.md) $`E_w`$ sending a finite adele $`x`$ to its component $`x_w`$ at $`w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L80-L80)

```lean
def evalAt : 𝔸f E →+* LocField w := evalRingHom (fun v ↦ LocField v) w
```
