---
type: definition
title: "Bessel size on the complex unitary group"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "besselSize"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "29-29"
  statement_hash: "024b62e57a02"
  proof_hash: "82c509585e5c"
---

## Statement

A shape $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ consists of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. The full matrix index set is the disjoint union of two copies of $`\{0,\ldots,\varrho-1\}`$ with the middle index set $`\kappa\sqcup\{z\}`$ between them. The outer copies index the vectors $`e_j`$ and $`e_j^*`$, respectively.

Let $`T=\mathrm{diag}(I_\kappa,-1)`$ be the middle Gram matrix. Let $`J`$ be the full Gram matrix with middle block $`T`$ and $`\varrho`$ hyperbolic planes pairing each $`e_j`$ with $`e_j^*`$. Write $`G_1`$ for the group of invertible complex matrices $`g`$ on the full index set satisfying $`g^*Jg=J`$, where $`g^*`$ denotes conjugate transpose. Let $`\mathsf S=Q_{\varrho+1}\le G_1`$ be the Bessel subgroup of elements that preserve the span of the ordered frame $`(e_0,\ldots,e_{\varrho-1},z)`$ and act on that span by upper unitriangular matrices in this basis. When $`\varrho=0`$, the frame consists only of $`z`$.

For each $`y\in G_1`$, the Bessel size of $`y`$, denoted $`\lVert y\rVert_{\mathsf S}`$, is

```math
\lVert y\rVert_{\mathsf S}=\inf_{s\in \mathsf S}\bigl(\|sy\|_{2\to2}+1\bigr).
```

Here $`sy`$ is the underlying complex matrix of the product in $`G_1`$, and $`\|\cdot\|_{2\to2}`$ is its operator norm for the standard Euclidean norm on the full complex coordinate space. The infimum is real because $`\mathsf S`$ contains the identity and the displayed quantities are bounded below by $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L29-L29)

```lean
/-- For y in G₁, the infimum of ‖sy‖ + 1 (operator norm) over s in the Bessel subgroup S. -/
def besselSize := ⨅ s : besselS, ‖(s.1 * y).1.1‖ + 1
```
