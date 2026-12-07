---
type: definition
title: "Gram matrix of the difference of two copies of the middle form"
status: draft
depends_on: [grh_rat_middle]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.linkForm"
  module: "New.Filling.CrudeBoundDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/CrudeBoundDefs.lean"
  lines: "72-72"
  statement_hash: "9066990e117d"
  proof_hash: "329d292b2799"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, let $`\mathfrak{s}`$ be a shape with finite index set $`\kappa`$, and let $`S`$ be filling data for $`E`$ and $`\mathfrak{s}`$. Write $`N\in\mathbb N`$ for the prime of $`S`$, viewed in $`E`$ via the natural-number cast. Let $`I=\kappa\sqcup\{z\}`$, where $`z`$ labels the extra basis vector. The middle Gram matrix is the [standard Gram matrix of the middle summand](grh_rat_middle.md) $`T=T_{S,E}=\mathrm{diag}(\mathbf{1}_{\kappa},-N)`$ over $`E`$, with $`\mathbf{1}_{\kappa}`$ the identity matrix. We write $`T\oplus(-T)`$ for the link form, the matrix over $`E`$ with rows and columns indexed by $`I\sqcup I`$ given by

```math
T\oplus(-T)=\begin{pmatrix}T&0\\0&-T\end{pmatrix}.
```

Both off-diagonal blocks are zero. The lower diagonal block has entries $`-1`$ on the diagonal indexed by $`\kappa`$ and $`+N`$ at $`z`$. If $`h`$ is the middle Hermitian form with Gram matrix $`T`$, this is the Gram matrix of $`h\oplus(-h)`$ on two copies of $`X_0\oplus Ez`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/CrudeBoundDefs.lean#L72-L72)

```lean
/-- The block diagonal matrix diag(T, −T) over E, Gram matrix of the form h⊕−h on two copies of
X₀⊕Ez. -/
abbrev Filling.linkForm := (S.ratMiddle E).fromBlocks 0 0 (-S.ratMiddle E)
```
