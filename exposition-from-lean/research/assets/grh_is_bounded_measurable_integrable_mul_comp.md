---
type: lemma
title: "Integrability of a product with a bounded strongly measurable composition"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_bounded_measurable]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsBoundedMeasurable.integrable_mul_comp"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "40-42"
---

## Statement

Let $`Z`$ and $`W`$ be measurable spaces, $`\nu`$ a measure on $`W`$, $`F : Z \to \mathbb{C}`$ a [bounded strongly measurable function](../definitions/grh_is_bounded_measurable.md), $`c : W \to \mathbb{C}`$ a $`\nu`$-integrable function, and $`j : W \to Z`$ a measurable map. Then the product $`a \mapsto c(a) F(j(a))`$ is $`\nu`$-integrable.

## Proof

Since $`F`$ is bounded and strongly measurable and $`j`$ is measurable, the composition $`F \circ j`$ is also bounded and strongly measurable, hence lies in $`L^\infty(\nu)`$. The product of an $`L^1(\nu)`$ function $`c`$ with an $`L^\infty(\nu)`$ function $`F \circ j`$ is integrable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L40-L42)

```lean
lemma IsBoundedMeasurable.integrable_mul_comp {F : Z → ℂ} (h : IsBoundedMeasurable F) {c} (i :
  Integrable c ν) j (m : Measurable j := by
    fun_prop) : Integrable (fun a ↦ c a * F (j a)) ν := i.mul_of_top_left (h.comp j).memLp_top
```
