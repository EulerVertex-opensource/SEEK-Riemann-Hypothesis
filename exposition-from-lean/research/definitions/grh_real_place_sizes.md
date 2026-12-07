---
type: definition
title: "Numerical size conditions at a real place"
status: draft
depends_on: [grh_shape_2, grh_shape_n, grh_shape_r, grh_shape_k, grh_split_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "RealPlaceSizes"
  module: "New.RealPlace.ComplexGauge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/ComplexGauge.lean"
  lines: "18-25"
  statement_hash: "0f5cf04d0d69"
  proof_hash: "0bfab937c581"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) consisting of a natural number $`\varrho`$ counting the hyperbolic planes, a finite basis index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Set $`n=\varrho+1`$ and $`k=|\kappa|`$. Let $`r`$ be the cardinality of the basis index set of the whole space, the [split index set](grh_split_index.md) $`\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$, where the singleton indexes the vector $`z`$.

For $`\rho\in\mathbb{R}`$, $`s\in\mathbb{N}`$, and $`b\in\mathbb{R}`$, we say that $`(\rho,s,b)`$ satisfies the real-place size conditions for $`\mathfrak{s}`$ if the following seven conditions hold:

```math
\begin{aligned}
\rho &= b^{6n+2},\\
8r &\le \rho,\\
k &= s+3n+2,\\
10^9n^3 &< s,\\
n^7 &\le k,\\
10^8 &\le \varrho,\\
2 &\le b.
\end{aligned}
```

The first condition uses a real base and a natural-number exponent. The second and seventh conditions are inequalities in $`\mathbb{R}`$, with $`r`$ viewed as a real number in the second. The third through sixth conditions use arithmetic and comparison in $`\mathbb{N}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/ComplexGauge.lean#L18-L25)

```lean
/-- The numerical hypotheses at a real place: ρ = b^(6n+2) ≥ 8r with b ≥ 2, |κ| = s + 3n + 2 ≥
n⁷, s > 10⁹n³ and ϱ ≥ 10⁸. Here ϱ counts the hyperbolic planes of the `Shape`, n = ϱ + 1, κ
indexes the basis of the summand X₀ and r is the rank of the whole space. -/
structure RealPlaceSizes (𝔰 : Shape) ρ s (b : ℝ) where
  rho_eq : ρ = b ^ (6 * 𝔰.n + 2)
  eight_mul_r_le_rho : 8 * 𝔰.r ≤ ρ
  k_eq : 𝔰.k = s + 3 * 𝔰.n + 2
  mul_cube_lt_s : 10 ^ 9 * 𝔰.n ^ 3 < s
  pow_seven_le_k : 𝔰.n ^ 7 ≤ 𝔰.k
  ten_pow_le_varrho : 10 ^ 8 ≤ 𝔰.ϱ
  two_le_b : 2 ≤ b
```
