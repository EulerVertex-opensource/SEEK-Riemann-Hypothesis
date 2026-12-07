---
type: definition
title: "Torsion class in an adelic frame"
status: draft
depends_on: [grh_frame_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "frameTorsionClass"
  module: "Lib.Shimura.Uniformisation.ModuliPoint"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/ModuliPoint.lean"
  lines: "74-75"
  statement_hash: "3214294f0534"
  proof_hash: "17dd300f5171"
uses_definitions: []
---

## Statement

Let $`E`$ be a number field with ring of integers $`\mathcal O_E`$, let $`n`$ be a finite index set, and let $`g\in\mathrm{GL}_n(\mathbb A_{E,f})`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. Write $`\widehat{\mathcal O}_E`$ for the subring of finite adeles integral at every finite place and $`\iota:E\to\mathbb A_{E,f}`$ for the canonical algebra map. The adelic torsion module is the $`\mathcal O_E`$-module quotient $`(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^n=(\mathbb A_{E,f})^n/(\widehat{\mathcal O}_E)^n`$, with scalar action induced by $`\iota|_{\mathcal O_E}`$. We write $`y\mapsto[g^{-1}y]`$ for the $`\mathcal O_E`$-linear map $`E^n\to(\mathbb A_{E,f}/\widehat{\mathcal O}_E)^n`$ defined for every $`y=(y_j)_{j\in n}\in E^n`$ by

```math
[g^{-1}y]=\left[\left(\sum_{j\in n}(g^{-1})_{ij}\,\iota(y_j)\right)_{i\in n}\right].
```

Here brackets denote the coset modulo $`(\widehat{\mathcal O}_E)^n`$. The map first embeds the coordinates of $`y`$ diagonally into the finite adeles and multiplies the resulting column by $`g^{-1}`$. This [coordinate map](grh_frame_coords.md) $`y\mapsto g^{-1}y`$ is $`E`$-linear. Its restriction of scalars along $`\mathcal O_E\hookrightarrow E`$ is composed with the canonical $`\mathcal O_E`$-linear quotient map $`x\mapsto[x]`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/ModuliPoint.lean#L74-L75)

```lean
/-- The O_E-linear map sending y in Eⁿ to the class of the adelic vector g⁻¹y in the torsion
module (𝔸_f/Ô)ⁿ. -/
@[simps! -isSimp apply] noncomputable def frameTorsionClass :=
  torsionClass ∘ₗ (frameCoords g).restrictScalars _
```
