---
type: lemma
title: "Square of the image of $\\sqrt{-d}$ under a ring homomorphism from $\\mathcal{O}_{\\mathbb{Q}(\\sqrt{-d})}$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_quad_field_2, grh_prime_seven_mod_eight, grh_quad_field_c0]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "QuadField.map_sqrtNegDInt_sq"
  module: "Lib.General.NumberTheory.QuadFieldSplitting"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/QuadFieldSplitting.lean"
  lines: "36-37"
---

## Statement

Let $`d`$ be a [prime congruent](../definitions/grh_prime_seven_mod_eight.md) to $`7`$ modulo $`8`$, let $`R`$ be a commutative ring, and let $`\varphi \colon \mathcal{O}_K \to R`$ be a ring homomorphism from the ring of integers of the [imaginary quadratic field](../definitions/grh_quad_field_2.md) $`K = \mathbb{Q}(\sqrt{-d})`$. Writing $`\sqrt{-d}_{\mathrm{int}} = 2 c_0 - 1 \in \mathcal{O}_K`$ (where $`c_0 = (1 + \sqrt{-d})/2`$ [↗](../definitions/grh_quad_field_c0.md)), we have

```math
\varphi(\sqrt{-d}_{\mathrm{int}})^2 = -d \in R.
```

## Proof

Since $`d \equiv 7 \pmod 8`$, we have $`d \equiv 3 \pmod 4`$, so the [definition](../definitions/grh_quad_field_c0.md) of $`c_0`$ applies. Under the inclusion $`\mathcal{O}_K \hookrightarrow K`$, the element $`2c_0-1`$ maps to $`2\cdot(1+i\sqrt{d})/2-1=i\sqrt{d}`$. Its square therefore maps to $`(i\sqrt{d})^2=-d`$. Injectivity gives $`\sqrt{-d}_{\mathrm{int}}^2=-d`$ in $`\mathcal{O}_K`$. Since $`\varphi`$ preserves squares and integer constants, $`\varphi(\sqrt{-d}_{\mathrm{int}})^2=\varphi(-d)=-d`$ in $`R`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/QuadFieldSplitting.lean#L36-L37)

```lean
lemma QuadField.map_sqrtNegDInt_sq :
  φ (sqrtNegDInt d) ^ 2 = -d := by simp [↓← map_pow, sqrtNegDInt_sq]
```
