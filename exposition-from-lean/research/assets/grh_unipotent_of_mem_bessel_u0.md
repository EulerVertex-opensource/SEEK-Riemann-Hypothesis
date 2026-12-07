---
type: lemma
title: "The parameterized unipotent isometry belongs to the Bessel frame stabilizer"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_unipotent_of, grh_skew_of_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "unipotentOf_mem_besselU0"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "204-204"
  statement_hash: "d45c97cf0135"
  proof_hash: "dcdd436ac643"
---

## Statement

Let $`\mathfrak s=(\rho,\kappa,k_0)`$ be a shape, where $`\rho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`I_\rho=\{0,\ldots,\rho-1\}`$, with $`I_0=\varnothing`$. Use the complex basis consisting of the first isotropic block $`(e_i)_{i\in I_\rho}`$, the middle block $`((x_k)_{k\in\kappa},z)`$, and the dual block $`(e_i^*)_{i\in I_\rho}`$. The Hermitian form pairs $`e_i`$ with $`e_j^*`$ by $`\delta_{ij}`$, has middle Gram matrix $`\mathrm{diag}(I_\kappa,-1)`$, and has all other Gram blocks zero. Let $`G_1`$ be its unitary group. Assign levels $`i`$, $`\rho`$, and $`2\rho-i`$ to $`e_i`$, each middle basis vector, and $`e_i^*`$, respectively. Let $`\mathsf U^0`$ be the subgroup of $`G_1`$ consisting of matrices that agree with the identity whenever the row level is at least the column level and that fix each $`e_i`$ and $`z`$.

For every pair $`q=(a,b)`$ with $`a\in\mathbb C^{I_\rho\times\kappa}`$ and $`b\in\mathbb R^{I_\rho\times I_\rho}`$, the [unipotent isometry](../definitions/grh_unipotent_of.md) $`u(q)\in G_1`$ belongs to $`\mathsf U^0`$. Its underlying matrix is

```math
I+XaW^*-Wa^*D^*+X\bigl(\mathrm{sk}(b)-\tfrac12aa^*\bigr)D^*,
```

where $`X,W,D`$ are the inclusion matrices for the $`e_i,x_k,e_i^*`$ coordinates, respectively, and $`*`$ denotes conjugate transpose. The diagonal entries of the [skew-Hermitian matrix](../definitions/grh_skew_of_real.md) $`\mathrm{sk}(b)`$ are $`\mathrm i b_{ii}`$, and its off-diagonal entry at $`(i,j)`$ is $`((1+\mathrm i)b_{ij}-(1-\mathrm i)b_{ji})/\sqrt 2`$.

## Proof

Membership of $`u(q)`$ in $`G_1`$ is part of its definition. The three correction terms are supported on positions $`(e_i,x_k)`$, $`(x_k,e_j^*)`$ and $`(e_i,e_j^*)`$, where the column level exceeds the row level because $`i<\rho<2\rho-j`$, so the identity conditions hold. The columns of the $`e_i`$ and of $`z`$ receive no correction, since $`W^*`$ and $`D^*`$ vanish on them.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L204-L204)

```lean
lemma unipotentOf_mem_besselU0 : unipotentOf q ∈ besselU0 := by simp; lia
```
