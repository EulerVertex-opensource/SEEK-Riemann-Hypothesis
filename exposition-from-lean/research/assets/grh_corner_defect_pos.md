---
type: lemma
title: "Positivity of the Corner Defect on the Open Cell"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_corner_defect, grh_shape_open_cell]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "cornerDefect_pos"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "81-81"
  statement_hash: "42bee2c24cda"
  proof_hash: "f9ffc05da83d"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`Z`$ be a complex matrix with rows and columns indexed by $`\{0,\ldots,\varrho\}`$. Assume $`Z`$ lies in the [open cell](../definitions/grh_shape_open_cell.md) $`\mathbb D_{\mathfrak s}`$, meaning that $`\det Z\ne 0`$ and the last diagonal entry $`\xi(Z)=(Z^{-1})_{\varrho,\varrho}`$ of its inverse satisfies $`|\xi(Z)|<1`$. Then the real [corner defect](../definitions/grh_corner_defect.md) $`1-|\xi(Z)|^2`$ is strictly positive.

## Proof

Set $`r=|\xi(Z)|`$. The complex modulus is nonnegative, so $`r\ge 0`$ and hence $`1+r>0`$. Open-cell membership gives $`r<1`$, so $`1-r>0`$. By the definition of the corner defect and the difference-of-squares identity,

```math
1-|\xi(Z)|^2=1-r^2=(1-r)(1+r)>0.
```

The strict inequality follows because both factors are positive.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L81-L81)

```lean
lemma cornerDefect_pos : 0 < cornerDefect Z := by aesop
```
