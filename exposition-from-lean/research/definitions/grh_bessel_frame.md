---
type: definition
title: "Bessel frame: the first ϱ+1 indices of the Bessel index type"
status: draft
depends_on: [grh_bessel_index, grh_shape_z, grh_shape_2, grh_split_index, grh_middle_index]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Shape.besselFrame"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "88-88"
  statement_hash: "de40c3fb20db"
  proof_hash: "64d9fd7c085b"
uses_definitions: []
---

## Statement

The Bessel frame is the map that sends each of the first $`\varrho`$ indices to the corresponding index of the first block and sends the last index to the distinguished point $`z`$.

**Scope and conventions.** Let $`\mathfrak{s}`$ be a [shape](grh_shape_2.md) with natural number $`\varrho`$, and write $`\mathrm{Fin}\varrho=\{0,\dots,\varrho-1\}`$. Let $`I_{\mathrm{Bessel}}`$ be the [Bessel index set](grh_bessel_index.md) of $`\mathfrak s`$. By definition $`I_{\mathrm{Bessel}}=\mathrm{Fin}\varrho\sqcup I_{\mathrm{mid}}\sqcup\mathrm{Fin}\varrho`$ is the [split index set](grh_split_index.md) built from $`\varrho`$ and the [middle index set](grh_middle_index.md) $`I_{\mathrm{mid}}=\kappa\sqcup\{z\}`$; for $`i\in\mathrm{Fin}\varrho`$ write $`e_i\in I_{\mathrm{Bessel}}`$ for the element $`i`$ of the first block. Let $`z\in I_{\mathrm{Bessel}}`$ be the distinguished element, the extra point of the middle block $`I_{\mathrm{mid}}`$.

**Definition.** We write $`f_{\mathfrak s}`$ for the map

```math
f_{\mathfrak s} : \{0,\dots,\varrho\} \to I_{\mathrm{Bessel}}
```

```math
f_{\mathfrak s}(i) =
\begin{cases}
e_i & \text{if } i < \varrho,\\
z & \text{if } i = \varrho .
\end{cases}
```

That is, $`f_{\mathfrak s}`$ extends the inclusion $`i\mapsto e_i`$ of $`\mathrm{Fin}\varrho`$ into the first block by the value $`z`$ at the last index $`\varrho`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L88-L88)

```lean
def Shape.besselFrame : Fin (𝔰.ϱ + 1) → 𝔰.BesselIndex := snoc .inl 𝔰.z
```
