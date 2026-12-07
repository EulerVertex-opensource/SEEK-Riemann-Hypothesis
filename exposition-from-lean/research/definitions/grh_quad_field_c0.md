---
type: definition
title: "The algebraic integer $(1 + \\sqrt{-d})/2$ in $\\mathbb{Q}(\\sqrt{-d})$ for $d \\equiv 3 \\pmod 4$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quad_field_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "QuadField.c₀"
  module: "Lib.General.NumberTheory.QuadField"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadField.lean"
  lines: "117-118"
---

## Statement

Let $`d \in \mathbb{N}`$ satisfy $`d \equiv 3 \pmod 4`$, and let $`K = \mathbb{Q}(i\sqrt{d})`$ be the [imaginary quadratic field](../definitions/grh_quad_field_2.md) attached to $`d`$, with generator $`\sqrt{-d} = i\sqrt{d}`$.

The element

```math
c_0 = \frac{1 + \sqrt{-d}}{2} \in \mathcal{O}_K
```

is defined as an element of the ring of integers $`\mathcal{O}_K`$ of $`K`$. It is integral over $`\mathbb{Z}`$ because it is a root of the monic integer polynomial $`X^2 - X + \frac{d + 1}{4} \in \mathbb{Z}[X]`$ (using $`(\sqrt{-d})^2 = -d`$ and $`4 \mid d + 1`$).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadField.lean#L117-L118)

```lean
def c₀ : 𝓞 (QuadField d) := ⟨(1 + sqrtNegD d) / 2, X ^ 2 - X + (d.succ / 4).cast, by monicity!,
  by simp; grind [sqrtNegD_sq]⟩
```
