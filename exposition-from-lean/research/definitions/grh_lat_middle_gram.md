---
type: definition
title: "Middle Gram matrix with a distinguished isotropic coordinate"
status: draft
depends_on: [grh_shape_2, grh_shape_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "latMiddleGram"
  module: "New.Filling.EichlerFlag"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/EichlerFlag.lean"
  lines: "17-19"
  statement_hash: "a1df02a4bc00"
  proof_hash: "fc2825402950"
---

## Statement

Let $`R`$ be a commutative ring and let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a [shape](grh_shape_2.md), where $`\varrho\in\mathbb N`$ is the number of hyperbolic planes, $`\kappa`$ is the finite index set for the summand $`X_0`$, and $`k_0\in\kappa`$ is a distinguished index. For any $`N\in R`$, we write $`T^{\mathrm{lat}}_{\mathfrak s}(N)`$ for the [square matrix](grh_shape_form.md) over $`R`$ with rows and columns indexed by $`\kappa\sqcup\{z\}`$, where $`z`$ labels the extra coordinate, given in block form by

```math
T^{\mathrm{lat}}_{\mathfrak s}(N)=\begin{pmatrix}D&c\\ c^{\mathsf T}&-N\end{pmatrix},
```

where $`D=\mathrm{diag}_{k_0}(0)`$ is the diagonal matrix on $`\kappa`$ with diagonal entry $`0`$ at $`k_0`$ and $`1`$ at every other index. The column $`c`$ has entry $`-1`$ at $`k_0`$ and $`0`$ at every other index. The lower-left block is its ordinary transpose, and the $`z,z`$ entry is $`-N`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/EichlerFlag.lean#L17-L19)

```lean
/-- The Gram matrix of X₀ ⊕ Ez in the basis x_i (i ≠ k₀), v, z, where v = x_{k₀}/π̄ + z/N is
isotropic (N = ππ̄), h(v, z) = −1 and h(z, z) = −N. -/
def latMiddleGram {R} [CommRing R] (𝔰 : Shape) (N : R)
    : 𝔰.Form R := let c := of fun i _ ↦ ite (i = 𝔰.k₀) (-1) 0
  (scaleAt 0 𝔰.k₀).fromBlocks c cᵀ (of fun _ _ ↦ -N)
```
