---
type: lemma
title: "Entrywise characterization of the range parabolic subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_inv_transpose_gl]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "mem_rangeParabolic_iff"
  module: "Lib.General.LinearAlgebra.BlockMatrices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/BlockMatrices.lean"
  lines: "59-60"
---

## Statement

Let $`R`$ be a commutative ring, $`n`$ a finite index type, $`u : r \hookrightarrow n`$ an injection, and $`x \in \mathrm{GL}_n(R)`$. Define $`\mathrm{rangeParabolic}(u)`$ as the image under the [inverse-transpose automorphism](../definitions/grh_inv_transpose_gl.md) of the subgroup of $`\mathrm{GL}_n(R)`$ whose entries vanish whenever the row index lies outside $`\mathrm{range}(u)`$ and the column index lies in $`\mathrm{range}(u)`$. Then $`x`$ lies in $`\mathrm{rangeParabolic}(u)`$ if and only if every entry of $`x`$ in a row indexed by $`\mathrm{range}(u)`$ and a column outside $`\mathrm{range}(u)`$ vanishes:
```math
x \in \mathrm{rangeParabolic}(u) \iff \forall i \in r,\; \forall j \notin \mathrm{range}(u),\; x_{u(i), j} = 0.
```

## Proof

By definition, the range parabolic subgroup is the image under the [inverse-transpose automorphism](../definitions/grh_inv_transpose_gl.md) $`g \mapsto (g^T)^{-1}`$ of the parabolic subgroup preserving the coordinate submodule spanned by the standard basis vectors indexed by $`\mathrm{range}(u)`$. Thus $`x \in \mathrm{rangeParabolic}(u)`$ if and only if $`x^{-1} \in \mathrm{rangeParabolic}(u)`$, i.e., $`x^T`$ lies in that parabolic subgroup, which means $`(x^T)_{j, u(i)} = x_{u(i), j} = 0`$ whenever $`j \notin \mathrm{range}(u)`$ and $`i \in r`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/BlockMatrices.lean#L59-L60)

```lean
lemma mem_rangeParabolic_iff : x ∈ rangeParabolic u ↔ ∀ i, ∀ j ∉ range u, x (u i) j = 0 := by
  erw [← inv_mem_iff, mem_image_equiv]; aesop
```
