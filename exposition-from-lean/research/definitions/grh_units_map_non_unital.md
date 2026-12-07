---
type: definition
title: "The induced homomorphism on units for a non-unital ring homomorphism"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "unitsMapNonUnital"
  module: "Lib.PadicHodge.Crystalline.NonUnitalUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/NonUnitalUnits.lean"
  lines: "38-39"
---

## Statement

Let $`K`$ and $`R`$ be rings and let $`f : K \to_{\mathrm{nu}} R`$ be a non-unital ring homomorphism (preserving $`0`$, $`+`$, and $`\cdot`$, but not necessarily $`1`$). The map $`\mathrm{unitsMapNonUnital}(f) : K^\times \to R^\times`$ is the group homomorphism on unit groups induced by the multiplicative monoid homomorphism $`x \mapsto 1 + f(x - 1)`$ from $`K`$ to $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/NonUnitalUnits.lean#L38-L39)

```lean
@[simps! apply_val] def unitsMapNonUnital {K R} [Ring K] [Ring R] (f : K →ₙ+* R) := Units.map
    ⟨⟨fun x ↦ 1 + f (x - 1), by simp⟩, by noncomm_ring [← map_mul, ← map_add, implies_true]⟩
```
