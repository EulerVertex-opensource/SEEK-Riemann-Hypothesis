---
type: definition
title: "Bessel size cutoff predicate"
status: draft
depends_on: [grh_bessel_size, grh_shape_n, grh_middle_gram]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "InCut"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "33-33"
  statement_hash: "54827861bb42"
  proof_hash: "3e73c9368d04"
uses_definitions: []
---

## Statement

Let $`\mathfrak{s}`$ be a shape with $`\varrho\in\mathbb N`$ hyperbolic planes, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Put $`n=\varrho+1`$, the [number of frame vectors](grh_shape_n.md). Let $`T_1`$ be the [middle Gram matrix](grh_middle_gram.md) over $`\mathbb C`$, so $`T_1=\mathrm{diag}(I_\kappa,-1)`$ is the identity on $`X_0`$ and has entry $`-1`$ on the $`z`$ coordinate. Let $`G_1`$ be the unitary group of the full Hermitian space and $`\mathsf S=Q_n`$ its Bessel subgroup, consisting of elements that act unitriangularly on the ordered frame $`(e_1,\ldots,e_\varrho,z)`$. For $`y\in G_1`$ and any $`b\in\mathbb R`$, we say that $`y`$ lies in the cut for $`b`$ if its [Bessel size](grh_bessel_size.md) is at most $`b^{6n+2}`$:

```math
y\ \text{lies in the cut for}\ b\;\Longleftrightarrow\;\lVert y\rVert_{\mathsf S}=\inf_{s\in \mathsf S}\bigl(\|sy\|_{\mathrm{op}}+1\bigr)\le b^{6n+2}=b^{6\varrho+8}.
```

Here $`\|sy\|_{\mathrm{op}}`$ is the operator norm of the matrix of $`sy`$ acting on the complex Euclidean coordinate space indexed by $`\{0,\ldots,\varrho-1\}\sqcup\kappa\sqcup\{z\}\sqcup\{0,\ldots,\varrho-1\}`$. The exponent is a natural number, and the inequality includes equality at the cutoff.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L33-L33)

```lean
/-- The size `besselSize` of y is at most b^(6ϱ+8); the cut Bessel function vanishes where this
fails. -/
abbrev InCut := besselSize y ≤ b ^ (6 * 𝔰.n + 2)
```
