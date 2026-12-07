---
type: definition
title: "The band constant of a shape"
status: draft
depends_on: [lib_unitary_group_volume, grh_shape_k, grh_shape_r]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.bandConst"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "24-24"
  statement_hash: "4a3ef9bc5b07"
  proof_hash: "47867ad45d8b"
---

## Statement

A shape $`\mathfrak{s}`$ consists of a natural number $`\varrho`$ counting the hyperbolic planes, a finite index set $`\kappa`$ for the basis of $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Put $`k=|\kappa|`$, the [number of indices](grh_shape_k.md) of $`\mathfrak s`$. The basis index set of the whole space has two blocks of $`\varrho`$ indices and a middle block consisting of $`\kappa`$ together with one additional index for $`z`$. Its cardinality is the [rank](grh_shape_r.md) $`r=2\varrho+k+1`$.

For each $`j\in\mathbb{N}`$, the real number $`\mathrm{vol}U(j)`$ is the [volume](../library/macdonald_volume_compact/definitions/lib_unitary_group_volume.md) assigned to the compact unitary group $`U(j)`$ by the normalization

```math
\mathrm{vol}U(j)=\prod_{0\le i< j}\frac{2\pi^{i+1}}{i!},
```

where the empty product is $`1`$. Each factor is positive, so $`\mathrm{vol}U(r)>0`$. The band constant of $`\mathfrak{s}`$ is the real number, denoted $`\Theta_{\mathfrak s}`$,

```math
\Theta_{\mathfrak{s}}=\frac{\mathrm{vol}U(k)}{\mathrm{vol}U(r)}\,\pi^{(2\varrho+1)k}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L24-L24)

```lean
/-- The constant Θ = π^((2ϱ+1)k)·vol U(k)/vol U(r), with k the rank of X₀ and r the rank of the
whole space. -/
def Shape.bandConst := volU 𝔰.k / volU 𝔰.r * π ^ ((2 * 𝔰.ϱ + 1) * 𝔰.k)
```
