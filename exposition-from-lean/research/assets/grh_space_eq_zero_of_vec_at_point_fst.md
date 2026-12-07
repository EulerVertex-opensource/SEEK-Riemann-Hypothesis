---
type: lemma
title: "Vanishing at one infinite place forces the original vector to vanish"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_2, grh_vec_at_point, grh_to_adele_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.eq_zero_of_vecAtPoint_fst"
  module: "Lib.Adelic.Reduction.FirstMinimum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/FirstMinimum.lean"
  lines: "21-22"
---

## Statement

Let $`V`$ be a [Hermitian space](../definitions/grh_space_2.md) over a CM number field $`E`$, let $`a \in E^n`$, and let $`w`$ be an infinite place of $`E`$. If the archimedean component at $`w`$ of the vector $`V.\mathrm{vecAtPoint}(a)`$ [↗](../definitions/grh_vec_at_point.md) vanishes, then $`a = 0`$.

## Proof

By definition, $`V.\mathrm{vecAtPoint}(a) = x_V^{-1}\iota(a)`$, where $`x_V`$ is the chosen adelic matrix of $`V`$ and the [diagonal embedding](../definitions/grh_to_adele_2.md) $`\iota`$ is applied coordinatewise. Multiplying on the left by $`x_V`$ preserves vanishing at the infinite place $`w`$, so $`(\Phi_w(a_i))_i = 0`$. Since the complex embedding $`\Phi_w \colon E \hookrightarrow \mathbb{C}`$ is injective, $`a_i = 0`$ for every $`i`$, hence $`a = 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/FirstMinimum.lean#L21-L22)

```lean
lemma eq_zero_of_vecAtPoint_fst {a w} (h : (V.vecAtPoint a · |>.1 w) = 0) : a = 0 := by
  simpa [vecAtPoint] using (by simp_all [mulVec] : ((V.x.1 *ᵥ V.vecAtPoint a) · |>.1 w) = 0)
```
