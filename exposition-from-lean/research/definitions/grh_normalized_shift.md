---
type: definition
title: "Normalized twisted translation"
status: draft
depends_on: [grh_canonical_multiplier, grh_theta_shift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normalizedShift"
  module: "Lib.Shimura.ComplexTheta.CanonicalMultiplier"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/ComplexTheta/CanonicalMultiplier.lean"
  lines: "22-22"
  statement_hash: "f86e198ec3f7"
  proof_hash: "a65ed73f2a59"
---

## Statement

Let $`V`$ be a finite-dimensional complex normed vector space. Let $`B\colon V\to\mathcal L_{\mathbb C}(V,\mathbb C)`$ be a continuous real-linear map, where $`\mathcal L_{\mathbb C}`$ denotes the space of continuous complex-linear maps with its operator norm. Write $`B(u,v)=B(u)(v)`$. Let $`b\colon V\to V`$ be a continuous complex-linear endomorphism. Let $`E_B`$ be the real bilinear form and $`m_{B,b}`$ the [canonical multiplier](grh_canonical_multiplier.md):

```math
E_B(u,v)=\frac{\mathrm{Im}(B(u,v)-B(v,u))}{2\pi},\qquad
m_{B,b}(x)=\exp\!\bigl(\pi i E_B(b(x),x)\bigr).
```

For each $`x\in V`$, we write $`\widetilde{\mathrm{sh}}^{B,b}_x=m_{B,b}(x)^{-1}\mathrm{sh}^B_x`$ for the normalized shift, where $`\mathrm{sh}^B_x`$ is the [twisted translation](grh_theta_shift.md) by $`x`$. It is the complex-linear endomorphism of the vector space of all functions $`V\to\mathbb C`$, with pointwise operations, given for every $`f\colon V\to\mathbb C`$ and $`z\in V`$ by

```math
\bigl(\widetilde{\mathrm{sh}}^{B,b}_x f\bigr)(z)
=m_{B,b}(x)^{-1}\exp\!\left(-\left(B(x,z)+\frac{B(x,x)}{2}\right)\right)f(z+x).
```

The inverse is the ordinary complex reciprocal because the complex exponential never vanishes.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/ComplexTheta/CanonicalMultiplier.lean#L22-L22)

```lean
/-- Normalised translation: the twisted translation by x, divided by the canonical multiplier
exp(πi E(bx, x)). -/
def normalizedShift x := (canonicalMultiplier B b x)⁻¹ • B.thetaShift x
```
