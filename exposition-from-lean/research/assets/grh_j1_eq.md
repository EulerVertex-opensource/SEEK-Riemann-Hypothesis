---
type: lemma
title: "Column decomposition of the split Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_j1, grh_isotropic_cols, grh_dual_cols, grh_definite_cols, grh_z_col]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "J₁_eq"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "168-169"
  statement_hash: "864ef6212475"
  proof_hash: "cd0bbe379119"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. The complex coordinate space has basis index set $`R\sqcup(\kappa\sqcup\{\bullet\})\sqcup R`$, with $`R=\{a\in\mathbb N:a<\rho\}`$. Write $`e_a`$ and $`e_a^*`$ for the standard coordinate vectors in the first and last summands, $`x_k`$ for those indexed by $`k\in\kappa`$, and $`z`$ for the vector indexed by $`\bullet`$. Let $`E=[e_1,\ldots,e_\rho]`$ and $`F=[e_1^*,\ldots,e_\rho^*]`$ have columns $`e_a`$ and $`e_a^*`$, respectively, indexed by $`R`$. Let $`D=[x_k]_{k\in\kappa}`$ have columns $`x_k`$ indexed by $`\kappa`$, and let $`Z=[z]`$ have the single column $`z`$. Let $`J_{T_1}`$ be the [split Gram matrix](../definitions/grh_shape_j1.md) with identity blocks pairing the first and last summands in both directions, middle block $`\mathrm{diag}(I_\kappa,-1)`$, and all other blocks zero. Then, with $`H`$ denoting conjugate transpose,
```math
J_{T_1}=EF^H+FE^H+DD^H-ZZ^H.
```

## Proof

Each product is a sum of matrix units: $`EF^H=\sum_ae_a(e_a^*)^H`$ is the identity block in the rows of the first summand and the columns of the last, $`FE^H`$ is the reverse block, and $`DD^H`$ and $`ZZ^H`$ are the identity on the $`x_k`$ and on $`z`$. Their signed sum is the block description of $`J_{T_1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L168-L169)

```lean
lemma J₁_eq : 𝔰.J₁ = 𝔰.isotropicCols * 𝔰.dualColsᴴ + 𝔰.dualCols * 𝔰.isotropicColsᴴ +
  𝔰.definiteCols * 𝔰.definiteColsᴴ - 𝔰.zCol * 𝔰.zColᴴ := by aesop
```
