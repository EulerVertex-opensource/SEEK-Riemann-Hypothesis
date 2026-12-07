---
type: definition
title: "Diagonal matrix with a prescribed last entry"
status: draft
depends_on: [grh_shape_frame_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "diagLast"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "33-33"
  statement_hash: "702bf9fa5598"
  proof_hash: "624739132bd9"
---

## Statement

Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. For each $`x\in\mathbb{C}`$, we write $`\mathrm{diag}(1,\ldots,1,x)`$ for the complex matrix whose rows and columns are indexed by $`\{0,\ldots,\varrho\}`$ and whose entries are

```math
\bigl(\mathrm{diag}(1,\ldots,1,x)\bigr)_{ij}=
\begin{cases}
0 & \text{if } i\ne j,\\
1 & \text{if } i=j<\varrho,\\
x & \text{if } i=j=\varrho.
\end{cases}
```

It lies in the space $`M_{\varrho+1}(\mathbb C)`$ of [frame matrices](grh_shape_frame_mat.md) of $`\mathfrak s`$. The matrix depends on the shape through $`\varrho`$ alone. When $`\varrho=0`$, it is the $`1\times1`$ matrix with sole entry $`x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L33-L33)

```lean
/-- For a complex number x, the (ϱ+1)×(ϱ+1) diagonal matrix diag(1, …, 1, x). -/
def diagLast : 𝔰.FrameMat := diagonal (snoc 1 x)
```
