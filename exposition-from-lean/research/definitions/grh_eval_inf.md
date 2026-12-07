---
type: definition
title: "Evaluation at an infinite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_a]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "evalInf"
  module: "Lib.Adelic.Unitary.SpaceDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceDefs.lean"
  lines: "24-24"
---

## Statement

Let $`E`$ be a number field and let $`v`$ be an infinite place of $`E`$. The evaluation map $`\mathrm{evalInf}_v \colon \mathbb{A}_E \to \mathbb{C}`$ is the ring homomorphism from the [product ring](../definitions/grh_a.md) $`\mathbb{A}_E = \mathbb{C}^{V_E^\infty} \times \mathbb{A}_{E,f}`$ obtained by composing the first projection with evaluation at $`v`$. It sends $`(x_\infty, x_f)`$ to $`x_\infty(v)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceDefs.lean#L24-L24)

```lean
@[simps!] def evalInf (v : InfinitePlace E) : 𝔸 E →+* ℂ := (Pi.evalRingHom _ v).comp (.fst ..)
```
