---
type: definition
title: "Cutoff property"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsCutoff"
  module: "Lib.General.Measure.SubgroupIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/SubgroupIntegral.lean"
  lines: "28-28"
  statement_hash: "e461b3c9fd9e"
  proof_hash: "ea8e303d92bf"
---

## Statement

Let $`H`$ and $`X`$ be measurable spaces equipped with a scalar multiplication operation $`(h,x)\mapsto h\cdot x`$ from $`H\times X`$ to $`X`$. Let $`\nu`$ be a measure on $`H`$, and let $`\beta\colon X\to[0,\infty]`$. We say that $`\beta`$ is a cutoff for $`\nu`$ if $`\beta`$ is measurable and, for every $`x\in X`$,

```math
\int_H^{-} \beta(h\cdot x)\,\mathrm d\nu(h)=1.
```

Here $`\int_H^{-}`$ denotes the lower Lebesgue integral: for an arbitrary function $`f\colon H\to[0,\infty]`$,

```math
\int_H^{-} f(h)\,\mathrm d\nu(h)=\sup\left\{\int_H s\,\mathrm d\nu : s\colon H\to[0,\infty]\text{ is a measurable simple function with }s\le f\text{ pointwise}\right\},
```

where a measurable simple function $`s\colon H\to[0,\infty]`$ has finite range and measurable fibers $`s^{-1}(\{c\})`$, with $`\int_H s\,\mathrm d\nu=\sum_{c\in s(H)} c\,\nu(s^{-1}(\{c\}))`$ (using $`0\cdot\infty=0`$). Only $`\beta`$ is required to be measurable; no measurability is assumed for the scalar multiplication $`(h,x)\mapsto h\cdot x`$ or for the orbit functions $`h\mapsto\beta(h\cdot x)`$. When the orbit section $`h\mapsto\beta(h\cdot x)`$ is measurable, this lower Lebesgue integral agrees with the ordinary Lebesgue integral against $`\nu`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/SubgroupIntegral.lean#L28-L28)

```lean
/-- The property that β: X → [0, ∞] is measurable and ∫_H β(hx) dν(h) = 1 for every x in X. -/
@[to_additive IsAddCutoff] def IsCutoff β := Measurable β ∧ ∀ x : X, ∫⁻ h, β (h • x) ∂ν = 1
```
