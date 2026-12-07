---
type: definition
title: "Number of vectors in the frame of a shape"
status: draft
depends_on: [grh_shape_2, grh_bessel_frame]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.n"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "54-54"
  statement_hash: "97c34ce14e70"
  proof_hash: "e40b7883bfd3"
uses_definitions: []
---

## Statement

A [shape](grh_shape_2.md) $`\mathfrak{s}`$ consists of a natural number $`\varrho`$ counting the hyperbolic planes, a finite index set $`\kappa`$ for the summand $`X_0`$, and a distinguished index $`k_0\in\kappa`$. The [Bessel frame](grh_bessel_frame.md) of $`\mathfrak{s}`$ is a map on $`\{0,\dots,\varrho\}`$ whose first $`\varrho`$ positions select the indices of the first block and whose last position $`\varrho`$ selects the extra middle index $`z`$; the frame vectors, in order, are the coordinate basis vectors at the images of $`0,\dots,\varrho`$ under this map. Counting these $`\varrho+1`$ positions, we write $`n\in\mathbb N`$ for the number of vectors in the frame of $`\mathfrak s`$:

```math
n=\varrho+1.
```

When $`\varrho=0`$, the first block is empty and the frame consists of the coordinate basis vector at $`z`$ alone.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L54-L54)

```lean
/-- The number n = ϱ + 1 of vectors in the frame (e_1, …, e_ϱ, z). -/
abbrev Shape.n := 𝔰.ϱ + 1
```
