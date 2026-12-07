---
type: definition
title: "Complex coordinate matrix of the Bessel frame"
status: draft
depends_on: [grh_bessel_frame]
uses_definitions: [grh_incl_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Shape.frameCols"
  module: "Lib.DiscreteSeries.Bessel.UnipotentCoords"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/Bessel/UnipotentCoords.lean"
  lines: "32-32"
  statement_hash: "b4962e4715c6"
  proof_hash: "cde74aa81ced"
---

## Statement

Let $`\mathfrak s`$ be a shape with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Write $`F=\{0,\ldots,\varrho-1\}`$, with $`F=\varnothing`$ when $`\varrho=0`$. The row index set is the tagged disjoint union

```math
I_{\mathrm{Bessel}}=F\sqcup\bigl((\kappa\sqcup\{*\})\sqcup F\bigr),
```

and the column index set is $`\{0,\ldots,\varrho\}`$. Let $`f_{\mathfrak s}\colon\{0,\ldots,\varrho\}\to I_{\mathrm{Bessel}}`$ be the [Bessel frame](grh_bessel_frame.md): $`f_{\mathfrak s}(j)`$ for $`j<\varrho`$ is the index $`j`$ in the first summand, and $`f_{\mathfrak s}(\varrho)`$ is the singleton index $`*`$ in the middle summand, which labels $`z`$. We write $`[e_1,\ldots,e_\varrho,z]`$ for the complex matrix $`A`$ with entries

```math
A_{ij}=\begin{cases}
1 & \text{if }i=f_{\mathfrak s}(j),\\
0 & \text{otherwise}.
\end{cases}
```

Thus its columns are the standard coordinate vectors for $`e_1,\ldots,e_{\varrho},z`$, in that order. The entries are independent of $`k_0`$. When $`\varrho=0`$, the matrix consists of the single column for $`z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/Bessel/UnipotentCoords.lean#L32-L32)

```lean
/-- The complex matrix whose columns are the frame vectors e₁, …, e_ϱ, z in the standard basis. -/
abbrev Shape.frameCols := inclMatrix ℂ 𝔰.besselFrame
```
