---
type: definition
title: "The $L^2$ Contraction Predicate for a Finite Family of Kernels"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsL2Contraction"
  module: "Lib.DiscreteSeries.Bruhat.BigCell"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bruhat/BigCell.lean"
  lines: "43-44"
  statement_hash: "f5ad0fdadd8a"
  proof_hash: "d685d0a07909"
---

## Statement

Let $`X`$ and $`Y`$ be measurable spaces, let $`I`$ be a finite index set, let $`m`$ be a measure on $`X`$, and let $`\mu`$ and $`n`$ be measures on $`Y`$. Let $`k\colon I\times X\times Y\to\mathbb C`$ be a family of kernels, with no measurability or integrability hypotheses on $`k`$. We say that $`k`$ satisfies the $`L^2`$-contraction predicate for $`(m,\mu,n)`$ if, for every function $`\varphi\colon Y\to\mathbb C`$ and every $`C\in\mathbb R`$, measurability of $`\varphi`$ and the pointwise bound $`|\varphi(y)|\le C`$ for every $`y\in Y`$ imply

```math
\int_X \sum_{i\in I}\left|\int_Y \varphi(y)k(i,x,y)\,d\mu(y)\right|^2\,dm(x)
\le \int_Y |\varphi(y)|^2\,dn(y).
```

Both outer integrals are lower Lebesgue integrals. Each is the supremum of the integrals of all measurable $`[0,\infty]`$-valued simple functions bounded pointwise by its integrand. This also defines the left-hand side when its integrand is nonmeasurable. The squared moduli and the finite sum in their integrands are taken in $`[0,\infty]`$, and an empty sum is zero. For each $`i`$ and $`x`$, the inner integral is the complex Bochner integral, taken to be zero when $`y\mapsto\varphi(y)k(i,x,y)`$ is not Bochner integrable with respect to $`\mu`$, by item 16 of the [total-function conventions](grh_formalization_conventions.md).


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bruhat/BigCell.lean#L43-L44)

```lean
/-- The L² bound ∫ ∑ᵢ |∫ φ(y) kᵢ(x, y) dμ(y)|² dm(x) ≤ ∫ |φ|² dn holds for every bounded
measurable φ : Y → ℂ. -/
def IsL2Contraction [Fintype I] m (μ n : Measure Y) (k : I → X → Y → ℂ) := ∀ φ C, Measurable φ →
  (∀ y, ‖φ y‖ ≤ C) → ∫⁻ x, ∑ i, ‖∫ y, φ y * k i x y ∂μ‖ₑ ^ 2 ∂m ≤ ∫⁻ y, ‖φ y‖ₑ ^ 2 ∂n
```
