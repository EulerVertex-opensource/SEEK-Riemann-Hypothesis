---
type: definition
title: "Volume of the Bessel frame"
status: draft
depends_on: [grh_shape_j1, grh_frame_cols, grh_bessel_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameVolume"
  module: "New.RealPlace.VolumeKernel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/VolumeKernel.lean"
  lines: "131-131"
  statement_hash: "5d3759410450"
  proof_hash: "887115d4625f"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$ is a distinguished index. The ambient complex coordinate space has standard basis indexed by the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}=\{0,\ldots,\varrho-1\}\sqcup(\kappa\sqcup\{z\})\sqcup\{0,\ldots,\varrho-1\}`$. Write $`e_1,\ldots,e_\varrho`$ and $`e_1^*,\ldots,e_\varrho^*`$ for the basis vectors in the two outer blocks. The middle block consists of $`X_0`$, with basis indexed by $`\kappa`$, and the coordinate line spanned by $`z`$.

Let $`J_{T_1}`$ be the [complex Gram matrix of the full split space](grh_shape_j1.md): it is Hermitian, pairs $`e_j`$ with $`e_j^*`$ by identity blocks, is the identity on $`X_0`$, and acts by $`-1`$ on $`z`$. Let $`G_1=\{\gamma\in\mathrm{GL}(\mathbb C^{I_{\mathrm{Bessel}}}):\gamma^\dagger J_{T_1}\gamma=J_{T_1}\}`$ be the complex unitary group, where $`\dagger`$ denotes conjugate transpose. Let $`F=[e_1,\ldots,e_\varrho,z]`$ be the [matrix of the Bessel frame](grh_frame_cols.md), with ordered columns $`(e_1,\ldots,e_\varrho,z)`$. For each $`\gamma\in G_1`$, we write $`\Delta_{\mathrm{fr}}(\gamma)`$ for the real number

```math
\Delta_{\mathrm{fr}}(\gamma)=\left|\det\!\left(((I-J_{T_1})F)^\dagger\,\gamma^{-1}F\right)\right|.
```

Here $`I`$ is the ambient identity matrix, $`\gamma^{-1}`$ is the ordinary inverse of the underlying complex matrix, and the outer absolute value is the complex modulus. The determinant is taken on the $`\varrho+1`$ frame indices. If $`f_a`$ is the $`a`$-th column of $`F`$ and $`v_a=(I-J_{T_1})f_a`$, the entry in row $`a`$ and column $`b`$ is $`v_a^\dagger\gamma^{-1}f_b`$, the standard Hermitian inner product with conjugation in the first argument. The ordered columns $`v_a`$ are $`(e_1-e_1^*,\ldots,e_\varrho-e_\varrho^*,2z)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/VolumeKernel.lean#L131-L131)

```lean
/-- The volume Δ(γ) = |det ⟨v_a, γ⁻¹f_b⟩|, Euclidean products, for the basis v = (e₁ − e*₁, …,
e_ϱ − e*_ϱ, 2z) of a maximal negative subspace. -/
def frameVolume := ‖(((1 - 𝔰.J₁) * 𝔰.frameCols)ᴴ * γ⁻¹.1.1 * 𝔰.frameCols).det‖
```
