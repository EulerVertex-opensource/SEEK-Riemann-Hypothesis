---
type: lemma
title: "Continuity of the real Gram discriminant"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_gram_disc_real, grh_frame_disc, grh_shape_top, grh_leading_minor]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "continuous_gramDiscReal"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "63-64"
  statement_hash: "bb23a72d3219"
  proof_hash: "a665f5b3f931"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Put $`n=\varrho+1`$. For a complex $`n\times n`$ matrix $`Z`$, let $`D_\varrho(Z)=\Delta_{<\varrho}(Z)`$ be the leading principal minor, the determinant of its upper-left $`\varrho\times\varrho`$ block, with $`D_0(Z)=1`$. The [real Gram discriminant](../definitions/grh_gram_disc_real.md)

```math
\mathfrak d_1\colon Z\longmapsto |\det Z|^2-|D_\varrho(Z)|^2
```

is continuous on the full space $`\mathbb C^{n\times n}`$ with its product topology.

## Proof

The minor $`D_\varrho(Z)`$ is taken at the [top index](../definitions/grh_shape_top.md) $`\varrho`$ of the shape, so it selects rows and columns numbered $`0`$ through $`\varrho-1`$ and takes the determinant of that block. When $`\varrho=0`$, the block is empty and its determinant is $`1`$ by the empty-product convention. Unfolding the definitions of $`\mathfrak d_1`$ and of the [frame discriminant](../definitions/grh_frame_disc.md) $`\mathfrak d_N`$, with the parameter $`N=1`$, gives

```math
\mathrm{Re}\!\left(\det Z\,\overline{\det Z}-D_\varrho(Z)\,\overline{D_\varrho(Z)}\right)
=|\det Z|^2-|D_\varrho(Z)|^2.
```

Each matrix entry is a continuous coordinate projection in the product topology. For $`m\in\{\varrho,n\}`$, the determinant of the upper-left $`m\times m`$ block is a finite sum over permutations of $`\{0,\ldots,m-1\}`$. Each summand is the sign of the permutation times a finite product of coordinate projections. Finite sums and products of continuous complex-valued functions are continuous, so both determinant maps are continuous, including the constant map for $`m=0`$. For each determinant map $`d`$, continuity of complex conjugation and multiplication gives continuity of $`Z\mapsto d(Z)\overline{d(Z)}`$. Subtraction and the continuous real-part map then give continuity of the stated real-valued function.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L63-L64)

```lean
@[fun_prop] lemma continuous_gramDiscReal :
  Continuous (@gramDiscReal 𝔰) := by fun_prop [gramDiscReal, frameDisc, leadingMinor]
```
