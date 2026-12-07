---
type: definition
title: "The wave function $c\\mapsto \\exp(c-\\bar c)$ on complex numbers"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "wave"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "39-39"
  statement_hash: "d6ecf35c7696"
  proof_hash: "892cd6af4bd3"
---

## Statement

We write $`\mathrm{wave}`$ for the function that sends a complex number $`c`$ to the exponential of $`i`$ times twice its imaginary part, that is, $`\exp(c-\bar c)=e^{2i\,\mathrm{Im}\,c}`$.

Definition. For $`c\in\mathbb{C}`$, define

```math
\mathrm{wave}:\mathbb{C}\to\mathbb{C},\qquad \mathrm{wave}(c)=\exp\bigl(c-\overline{c}\bigr),
```

where $`\overline{c}`$ is the complex conjugate of $`c`$ and $`\exp`$ is the complex exponential. Since $`c-\bar c=2i\,\mathrm{Im}\,c`$, we have $`\mathrm{wave}(c)=e^{2i\,\mathrm{Im}\,c}`$, which lies on the unit circle.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L39-L39)

```lean
def wave c := (c - starRingEnd ℂ c).exp
```
