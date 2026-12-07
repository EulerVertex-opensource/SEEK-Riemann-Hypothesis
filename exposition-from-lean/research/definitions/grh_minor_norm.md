---
type: definition
title: "Normalized absolute field norm of a leading frame minor"
status: draft
depends_on: [grh_frame_products]
uses_definitions: [grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.minorNorm"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "361-362"
  statement_hash: "62b13351b8f8"
  proof_hash: "f5f87ece8bb4"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, meaning a chosen complex embedding inducing each infinite place of $`E`$. Let $`\mathfrak s`$ be a shape with hyperbolic rank $`\rho`$, finite middle index set $`\kappa`$, and distinguished index $`k_0\in\kappa`$. Fix a filling datum $`S`$ for $`(E,\mathfrak s)`$, write $`N`$ for its distinguished prime, and write $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places of $`E`$.

For $`j\in\{0,\ldots,\rho+1\}`$ and $`\gamma\in G_S(E)`$, define the real number, denoted $`m_j(\gamma)`$,

```math
m_j(\gamma)=\frac{\left|\mathrm N_{E/\mathbb Q}\bigl(D_j(\gamma)\bigr)\right|}{N^{2\max(j-\rho,0)f}}.
```

Here $`G_S(E)`$ is the unitary group of the Hermitian form with Gram matrix $`J`$ consisting of $`\rho`$ hyperbolic pairs and a diagonal middle block with entries $`1`$ on $`\kappa`$ and $`-N`$ on the additional coordinate $`z`$. Thus its elements are invertible matrices over $`E`$ satisfying $`\gamma^*J\gamma=J`$. The [frame product matrix](grh_frame_products.md) $`Z(\gamma)`$ is obtained by restricting $`J\gamma`$ to the ordered frame $`(e_0,\ldots,e_{\rho-1},z)`$ on both axes, with the first block empty when $`\rho=0`$. The element $`D_j(\gamma)\in E`$ is the leading principal minor of order $`j`$, the determinant of the upper-left $`j\times j`$ submatrix of $`Z(\gamma)`$, with $`D_0(\gamma)=1`$ by the empty determinant convention. The rational field norm is viewed as a real number before taking its absolute value, and $`N`$ is viewed as a real number in the denominator. The subtraction in the exponent is truncated natural-number subtraction, so the denominator is $`1`$ for $`0\le j\le\rho`$ and $`N^{2f}`$ for $`j=\rho+1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L361-L362)

```lean
/-- For j ≤ ϱ+1 and γ, the absolute norm to ℚ of the leading minor D_j of Z(γ), divided by
N^{2f} when j = ϱ+1. -/
def minorNorm := |(Algebra.norm ℚ (leadingMinor (S.frameProducts γ₁) j) : ℝ)| / S.N ^
  (2 * (j - 𝔰.ϱ) * numInfPlaces E)
```
