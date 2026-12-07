---
type: definition
title: "Head weight from inverse moduli of partial products"
status: draft
depends_on: [grh_damped_power]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "headWeight"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "72-72"
  statement_hash: "07e32c462c1d"
  proof_hash: "65a01672248c"
---

## Statement

For $`K,i\in\mathbb N`$ and a sequence $`p\colon\mathbb N\to\mathbb C^\times`$ of nonzero complex numbers, we write $`\Lambda^{\infty}_K(i,p)`$ for the real-valued head weight, the product of [damped powers](grh_damped_power.md)

```math
\Lambda^{\infty}_K(i,p)=\prod_{l=0}^{i-1} r_l^K\min\{1,r_l\}^{6},
\qquad r_l=\frac{1}{\left|\prod_{a=0}^{l}p(a)\right|}.
```

The inner product uses the underlying complex values of the units and includes both endpoints $`0`$ and $`l`$. Each partial product is nonzero, so its modulus is positive and the reciprocal is defined. When $`i=0`$, the outer product is empty and has value $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L72-L72)

```lean
/-- The product over l of `dampedPower` K at |p₀p₁⋯p_l|⁻¹, the inverse absolute values of the
partial products of the coordinates of p. -/
def headWeight K i (p : ℕ → ℂˣ) := ∏ l ∈ range i, dampedPower K ‖∏ a ∈ range (l + 1), (p a).1‖⁻¹
```
