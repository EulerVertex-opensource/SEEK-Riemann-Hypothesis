---
type: definition
title: "Box size for a filling"
status: draft
depends_on: [grh_shape_n, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.boxSize"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "247-247"
  statement_hash: "fac8772f3d2f"
  proof_hash: "030ab6ffb14b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. For a [filling datum](grh_filling_2.md) $`S`$ for $`E`$ and $`\mathfrak{s}`$, let $`b\in\mathbb R`$ be its real scale and let $`n=\varrho+1`$ be the [number of vectors in the frame](grh_shape_n.md) $`(e_1,\ldots,e_\varrho,z)`$. The real-valued box size of $`S`$, denoted $`b^{2n^2}`$, is

```math
b^{2n^2}=b^{2(\varrho+1)^2},
```

where the exponent is a natural number.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L247-L247)

```lean
/-- The number b^(2(ϱ+1)²), the size of the boxes. -/
def boxSize := S.b ^ (2 * 𝔰.n ^ 2)
```
