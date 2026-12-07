---
type: lemma
title: "Norm identity $c_0(1 - c_0) = (d + 1)/4$ in $\\mathcal{O}_{\\mathbb{Q}(\\sqrt{-d})}$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quad_field_2, grh_quad_field_c0]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "QuadField.c₀_mul_one_sub"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "124-124"
---

## Statement

Let $`d \in \mathbb{N}`$ satisfy $`d \equiv 3 \pmod 4`$, and let $`c_0 = (1 + \sqrt{-d})/2`$ [↗](../definitions/grh_quad_field_c0.md) in the ring of integers of the [imaginary quadratic field](../definitions/grh_quad_field_2.md) $`\mathbb{Q}(\sqrt{-d})`$. Then

```math
c_0 (1 - c_0) = \frac{d + 1}{4} \in \mathcal{O}_{\mathbb{Q}(\sqrt{-d})}.
```

## Proof

Evaluating in $`\mathbb{Q}(\sqrt{-d})`$ using $`c_0 = (1 + \sqrt{-d})/2`$ and $`(\sqrt{-d})^2 = -d`$ gives
$`c_0(1 - c_0) = \frac{1 + \sqrt{-d}}{2} \cdot \frac{1 - \sqrt{-d}}{2} = \frac{1 - (-d)}{4} = \frac{d + 1}{4}`$,
which is an integer since $`4 \mid d + 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L124-L124)

```lean
lemma c₀_mul_one_sub : c₀ d * (1 - c₀ d) = ↑((d + 1) / 4) := by simp; grind [sqrtNegD_sq]
```
