---
type: definition
title: "Reindexed block diagonal matrix with a scalar block"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.blockScalar"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "67-67"
  statement_hash: "2d7caa3d0d72"
  proof_hash: "2dce77a7584c"
---

## Statement

Let $`\Phi`$ be a set, let $`R`$ be a commutative ring, and let $`n,n'`$ be families of sets indexed by $`\Phi`$. For each $`\tau\in\Phi`$, let $`\iota_\tau:n(\tau)\sqcup\{\ast\}\to n'(\tau)`$ be a bijection and let $`g_\tau`$ be an $`R`$-valued matrix with rows and columns indexed by $`n(\tau)`$. Let $`s:\Phi\to R`$, write $`s_\tau=s(\tau)`$, and let $`\{\ast\}`$ denote a one-point set.

For each $`\tau\in\Phi`$, we write $`B_\tau=\mathrm{diag}(g_\tau,s_\tau)`$ for the $`R`$-valued matrix with rows and columns indexed by $`n'(\tau)`$ obtained by reindexing both axes of the block diagonal matrix with blocks $`g_\tau`$ and $`[s_\tau]`$ along $`\iota_\tau`$. Explicitly, writing $`\mathrm{inl}`$ and $`\mathrm{inr}`$ for the inclusions of the two summands of the disjoint union, for $`a,b\in n'(\tau)`$ set

```math
B_\tau(a,b)=\begin{cases}
g_\tau(i,j) & \text{if }(\iota_\tau^{-1}(a),\iota_\tau^{-1}(b))=(\mathrm{inl}(i),\mathrm{inl}(j)),\\
s_\tau & \text{if }(\iota_\tau^{-1}(a),\iota_\tau^{-1}(b))=(\mathrm{inr}(\ast),\mathrm{inr}(\ast)),\\
0 & \text{if the two inverse images lie in different summands.}
\end{cases}
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L67-L67)

```lean
/-- For square matrices g_τ and scalars s_τ, the block diagonal matrix diag(g_τ,s_τ), reindexed
by n'_τ through the bijection n_τ ⊔ {point} ≅ n'_τ. -/
noncomputable def blockScalar τ := ((g τ).fromBlocks 0 0 (diagonal fun _ ↦ s τ)).reindex (ι τ) (ι τ)
```
