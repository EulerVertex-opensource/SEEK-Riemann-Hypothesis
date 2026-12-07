---
type: definition
title: "The quadric measure defined by the flat chart"
status: draft
depends_on: [grh_flat_chart, grh_place_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Place.quadricMeasure"
  module: "Lib.General.Measure.Place"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/Place.lean"
  lines: "123-123"
  statement_hash: "b25123997d02"
  proof_hash: "95236a66bcb9"
uses_definitions: []
---

## Statement

Let $`A`$ be a commutative ring with involution $`x\mapsto\bar x`$, a topology, a measure space structure, and a [place structure](grh_place_2.md). Write $`A^- = \{a\in A : \bar a=-a\}`$. Let $`\mathrm{vol}_{A^-}`$ be the place’s additive Haar measure on $`A^-`$, let $`\delta\in A^\times`$ be its skew unit, and let $`\tau\in A`$ be its chosen element with $`\tau+\bar\tau=1`$. For a finite index set $`\iota`$, take any matrix $`T\in A^{\iota\times\iota}`$ and any $`b\in A^-`$. Set $`\Gamma=\delta^{-1}b`$, and let $`\lambda`$ be the product of the volume measures on $`A`$ and $`A^\iota`$. The [flat chart](grh_flat_chart.md) $`\varphi_{T,b}`$ on $`(A\times A^\iota)\times A^-`$ is

```math
\varphi_{T,b}((t,w),a)=\left(\mathrm{inv}_A(\bar t)\,\tau\left(\Gamma-\sum_{i\in\iota}\overline{w_i}(Tw)_i\right)+ta,\ t,\ w\right),\qquad (Tw)_i=\sum_{j\in\iota}T_{ij}w_j.
```

Here $`\mathrm{inv}_A(x)`$ is the ring inverse, which equals $`x^{-1}`$ for a unit and $`0`$ for a nonunit. The first two entries are the coordinates indexed by $`\{0,1\}`$, and $`w`$ gives the coordinates indexed by $`\iota`$. We write $`\delta_{T,b}`$ for the quadric measure, the pushforward measure on the ambient space $`A^{\{0,1\}\sqcup\iota}`$ given by

```math
\delta_{T,b}=(\varphi_{T,b})_*(\lambda\otimes\mathrm{vol}_{A^-}).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/Place.lean#L123-L123)

```lean
/-- The measure δ_Γ on the quadric h(v, v) = Γ: the image of dt dw dν(a) under the flat chart
`Place.flatChart`. -/
noncomputable abbrev quadricMeasure := (volume.prod skewMeasure).map (flatChart T b)
```
