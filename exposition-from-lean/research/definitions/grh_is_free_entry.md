---
type: definition
title: "Free matrix positions in the first row block"
status: draft
depends_on: [grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsFreeEntry"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "80-81"
  statement_hash: "5aae6e1b4cd4"
  proof_hash: "a6d553a9fa37"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$ hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished element $`k_0\in\kappa`$. Put $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. We consider pairs $`(a,i)`$ with row index $`a\in F`$ and column index $`i`$ in the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$, the disjoint union of the three blocks $`\{e_b:b\in F\}`$, $`\kappa\sqcup\{z\}`$, and $`\{e_b^*:b\in F\}`$. Here $`z`$ labels the singleton summand of the middle block. For a column $`i=e_b`$ or $`i=e_b^*`$, we say that $`(a,i)`$ is a free position exactly when $`a< b`$. Every position with a middle-block column is a free position.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L80-L81)

```lean
/-- The matrix positions (a,i), a among the first ϱ rows, with column e_j or e*_j for j>a, or
any column of the middle block. -/
def IsFreeEntry :
  Fin 𝔰.ϱ × 𝔰.BesselIndex → Prop | (a, .inl b) | (a, eStar b) => a < b | (_, .inr (.inl _)) => True
```
