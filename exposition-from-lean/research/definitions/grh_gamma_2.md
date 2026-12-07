---
type: definition
title: "Adelic conjugation of a diagonally embedded inverse"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "γ"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "75-75"
  statement_hash: "5413012a6515"
  proof_hash: "effd08844c36"
---

## Statement

Let $`E`$ be a number field and $`n`$ a finite index set. Write $`\mathbb A_{E,f}`$ for the ring of finite adeles of $`E`$, and let $`\iota_f\colon \mathrm{GL}_n(E)\to\mathrm{GL}_n(\mathbb A_{E,f})`$ be the diagonal embedding induced by the canonical ring map $`E\to\mathbb A_{E,f}`$ applied entrywise. For each $`y\in\mathrm{GL}_n(E)`$, we write $`\gamma_y\colon\mathrm{GL}_n(\mathbb A_{E,f})\to\mathrm{GL}_n(\mathbb A_{E,f})`$ for the function

```math
\gamma_y(x)=x^{-1}\,\iota_f(y^{-1})\,x.
```

Here $`y^{-1}`$ is taken in $`\mathrm{GL}_n(E)`$, and $`x^{-1}`$ and the products on the right are taken in $`\mathrm{GL}_n(\mathbb A_{E,f})`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/IntegralModel/NeatLevel.lean#L75-L75)

```lean
/-- For y in GL_n(E) and x in GL_n of the finite adeles of E, the element x⁻¹y⁻¹x of that adelic
group, with y embedded diagonally. -/
abbrev γ x := x⁻¹ * toFinGL y⁻¹ * x
```
