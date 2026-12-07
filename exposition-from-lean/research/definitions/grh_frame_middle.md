---
type: definition
title: "Middle coordinates of the Bessel frame image"
status: draft
depends_on: [grh_frame_image]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.frameMiddle"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "327-327"
  statement_hash: "73c9a1b8cb8f"
  proof_hash: "c0b4f5786ef2"
---

## Statement

Let $`\mathfrak{s}`$ be a shape with a natural number $`\varrho`$, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Set $`M=\kappa\sqcup\{*\}`$, where $`*`$ indexes $`z`$, and set $`B=\{0,\ldots,\varrho-1\}\sqcup(M\sqcup\{0,\ldots,\varrho-1\})`$. Let $`R`$ be any set and let $`\gamma`$ be a $`B\times B`$ matrix with entries in $`R`$. Let $`\iota_M\colon M\to B`$ be the inclusion of $`M`$ as the middle block. The frame map $`b\colon\{0,\ldots,\varrho\}\to B`$ sends $`j<\varrho`$ to the index $`j`$ of the first block and sends $`\varrho`$ to the index $`\iota_M(*)`$ of $`z`$. We write $`(\gamma f)_{\mathrm{mid}}`$ for the middle rows of the [frame image](grh_frame_image.md) of $`\gamma`$: the matrix with rows indexed by $`M`$ and columns indexed by $`\{0,\ldots,\varrho\}`$, with entries

```math
\bigl((\gamma f)_{\mathrm{mid}}\bigr)_{m,j}=\gamma_{\iota_M(m),\,b(j)}.
```

When $`\varrho=0`$, the sole column is the column at $`z`$, restricted to the middle rows.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L327-L327)

```lean
/-- For a matrix γ on V, the submatrix of rows in the X₀⊕Ez block and columns at the frame
indices: the middle coordinates of γf. -/
abbrev frameMiddle γ := (@frameImage R 𝔰 γ).toRows₂.toRows₁
```
