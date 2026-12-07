---
type: definition
title: "Subalgebra of block-diagonal matrices for a sign assignment"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_sign_matrix]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "blockDiagAlg"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "163-163"
---

## Statement

Let $`n`$ be a finite index type and $`\varepsilon : n \to \mathbb{Z}^\times`$ a sign assignment. The *block-diagonal subalgebra* $`\mathrm{blockDiagAlg}(\varepsilon)`$ is the centralizer $`\mathbb{C}`$-subalgebra of $`\{\mathrm{signMatrix}(\varepsilon)\}`$ in $`M_n(\mathbb{C})`$, where $`\mathrm{signMatrix}(\varepsilon)`$ is the [diagonal matrix of signs](../definitions/grh_sign_matrix.md) $`\mathrm{diag}(\varepsilon)`$. Equivalently, it consists of the matrices in $`M_n(\mathbb{C})`$ commuting with $`\mathrm{diag}(\varepsilon)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L163-L163)

```lean
def blockDiagAlg (ε : n → ℤˣ) := Subalgebra.centralizer ℂ {signMatrix ε}
```
