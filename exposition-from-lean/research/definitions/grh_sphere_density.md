---
type: definition
title: "Sphere density in complex dimension $k$"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "sphereDensity"
  module: "Lib.DiscreteSeries.Haar.CompactDualMeasure"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Haar/CompactDualMeasure.lean"
  lines: "39-39"
  statement_hash: "22f52fa910ce"
  proof_hash: "73963a1fe8fe"
---

## Statement

For every $`k\in\mathbb N`$ and $`r\in\mathbb R`$, set $`m=\max(k-1,0)`$. We write $`\mathsf s_k(r)`$ for the real-valued sphere density

```math
\mathsf s_k(r)=\frac{2\pi^k}{m!}\,r^m.
```

Here $`0!=1`$ and $`r^0=1`$ for every real $`r`$, including $`r=0`$. In particular, the value is $`2`$ when $`k=0`$ and $`2\pi`$ when $`k=1`$, for every real $`r`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Haar/CompactDualMeasure.lean#L39-L39)

```lean
/-- The number 2π^k r^{k−1}/(k−1)!; for k ≥ 1 the sphere of radius ρ in ℂ^k has area ρ times its
value at r = ρ². -/
@[simp] abbrev sphereDensity k (r : ℝ) := 2 * .pi ^ k / (k - 1).factorial * r ^ (k - 1)
```
