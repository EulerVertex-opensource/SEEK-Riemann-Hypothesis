---
type: definition
title: "The open-cell constant of a Hermitian shape"
status: draft
depends_on: [lib_unitary_group_volume, grh_shape_k, grh_shape_r, grh_sphere_density]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.openCellConst"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "18-18"
  statement_hash: "2167e4f14533"
  proof_hash: "0ab13ad565c6"
---

## Statement

A shape $`\mathfrak{s}`$ consists of a natural number $`\varrho`$ counting the hyperbolic planes, a finite index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Put $`k=|\kappa|`$, the [number of indices](grh_shape_k.md), and let $`r=2\varrho+k+1`$ be the [rank](grh_shape_r.md). The full basis has $`\varrho`$ indices in each of the two outer blocks, $`k`$ indices for $`X_0`$, and one index for $`z`$.

For $`m\in\mathbb N`$ and $`t\in\mathbb R`$, put $`d_m=\max(m-1,0)`$ and let $`\mathsf s_m(t)`$ be the [sphere density](grh_sphere_density.md)

```math
\mathsf s_m(t)=\frac{2\pi^m}{d_m!}\,t^{d_m}.
```

For $`j\in\mathbb N`$, the [unitary volume factor](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) is

```math
\mathrm{vol}U(j)=\prod_{i=0}^{j-1}\mathsf s_{i+1}(1)=\prod_{i=0}^{j-1}\frac{2\pi^{i+1}}{i!},
```

with the empty product equal to $`1`$. The open-cell constant of $`\mathfrak s`$ is the real number, denoted $`c_{G,\mathfrak s}`$,

```math
c_{G,\mathfrak s}
=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\,\mathsf s_k(1)
=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(2\varrho+k+1)}\,\frac{2\pi^k}{(k-1)!}.
```

The distinguished index ensures $`k\ge 1`$, so the last formula uses ordinary subtraction. Every factor in $`\mathrm{vol}U(r)`$ is positive.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L18-L18)

```lean
/-- The constant c_G = vol U(k)·(2π^k/(k−1)!)/vol U(k + 2ϱ + 1); for k ≥ 1 the middle factor is
vol U(k)/vol U(k−1). -/
def Shape.openCellConst := volU 𝔰.k / volU 𝔰.r * sphereDensity 𝔰.k 1
```
