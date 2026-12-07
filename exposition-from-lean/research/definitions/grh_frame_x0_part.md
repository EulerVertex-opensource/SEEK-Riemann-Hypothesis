---
type: definition
title: "The $X_0$ coordinates of the transformed frame"
status: draft
depends_on: [grh_frame_cols]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameX₀Part"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "135-135"
  statement_hash: "189cb47158a9"
  proof_hash: "f94e0621b13a"
uses_definitions: []
---

## Statement

Let $`\mathfrak s`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. The standard basis of the whole complex space is indexed by $`I=\{0,\ldots,\varrho-1\}\sqcup((\kappa\sqcup\{*\})\sqcup\{0,\ldots,\varrho-1\})`$. The three blocks index the vectors $`e_1,\ldots,e_\varrho`$, the basis of $`X_0`$ together with $`z`$ at the singleton index, and the vectors $`e_1^*,\ldots,e_\varrho^*`$, respectively. Let $`\gamma\in G_1`$, the complex unitary group of the Hermitian form with $`\varrho`$ hyperbolic planes and middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$ on $`X_0\oplus\mathbb C z`$.

Write $`A_\gamma`$ for the underlying $`I\times I`$ complex matrix of $`\gamma`$. Let $`D`$ be the $`I\times\kappa`$ matrix whose column at $`k`$ is the standard basis vector of $`X_0`$ indexed by $`k`$, included in the whole space. Let $`F=[e_1,\ldots,e_\varrho,z]`$ be the [matrix of the Bessel frame](grh_frame_cols.md), the $`I\times\{0,\ldots,\varrho\}`$ matrix with columns $`e_1,\ldots,e_\varrho,z`$ in that order. We write $`(\gamma F)_{X_0}`$ for the $`\kappa\times\{0,\ldots,\varrho\}`$ complex matrix

```math
(\gamma F)_{X_0}=D^{\mathrm H}A_\gamma F,
```

where $`D^{\mathrm H}`$ is the conjugate transpose of $`D`$. Thus the entry at row $`k`$ and column $`j`$ is the $`k`$th $`X_0`$ coordinate of $`\gamma e_{j+1}`$ for $`0\le j<\varrho`$, and of $`\gamma z`$ for $`j=\varrho`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L135-L135)

```lean
/-- For γ in G₁, the κ × (ϱ+1) complex matrix whose columns are the X₀-components of the images
γe₁, …, γe_ϱ, γz of the frame vectors. -/
def frameX₀Part := 𝔰.definiteColsᴴ * γ.1.1 * 𝔰.frameCols
```
