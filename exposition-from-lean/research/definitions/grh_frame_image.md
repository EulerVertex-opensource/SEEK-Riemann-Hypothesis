---
type: definition
title: "Frame image of a matrix indexed by the Bessel index set"
status: draft
depends_on: [grh_bessel_frame, grh_bessel_index, grh_shape_2, grh_split_index, grh_middle_index, grh_shape_z]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "frameImage"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "148-148"
  statement_hash: "d3b8c8ed7e46"
  proof_hash: "411a9e20d391"
uses_definitions: []
---

## Statement

The frame image of a matrix $`\gamma`$ over $`R`$ with rows and columns indexed by the [Bessel index set](grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ of the shape $`\mathfrak s`$ is the submatrix of $`\gamma`$ obtained by keeping all rows and only the columns in the [Bessel frame](grh_bessel_frame.md).

**Scope and conventions.** $`R`$ is a commutative ring, and $`\mathfrak s`$ is a [shape](grh_shape_2.md) with $`\varrho`$ hyperbolic planes. The index set $`I_{\mathrm{Bessel}}`$ is the [split index set](grh_split_index.md) $`\mathrm{Fin}\,\varrho\sqcup I_{\mathrm{mid}}\sqcup\mathrm{Fin}\,\varrho`$ built on the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}`$, where $`\mathrm{Fin}\,\varrho=\{0,\dots,\varrho-1\}`$. The Bessel frame is the map $`f\colon\mathrm{Fin}(\varrho+1)\to I_{\mathrm{Bessel}}`$ that sends each $`i<\varrho`$ to the index $`i`$ of the first block $`\mathrm{Fin}\,\varrho`$ and sends $`\varrho`$ to the [index](grh_shape_z.md) $`z`$.

**Definition.** For $`\gamma\in R^{I_{\mathrm{Bessel}}\times I_{\mathrm{Bessel}}}`$, we write $`\gamma[\ast,f]`$ for the frame image, the matrix

```math
\gamma[\ast,f]\in R^{I_{\mathrm{Bessel}}\times\mathrm{Fin}(\varrho+1)}
```

such that, for every $`i\in I_{\mathrm{Bessel}}`$ and $`j\in \mathrm{Fin}(\varrho+1)`$,

```math
\gamma[\ast,f]_{i,j}=\gamma_{i,f(j)}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L148-L148)

```lean
abbrev frameImage (γ : Matrix 𝔰.BesselIndex _ R) := γ.submatrix id 𝔰.besselFrame
```
