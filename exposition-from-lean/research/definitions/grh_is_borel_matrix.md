---
type: definition
title: "Borel matrix for an integer labeling"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsBorelMatrix"
  module: "Lib.DiscreteSeries.FlenstedJensen.RepresentationDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean"
  lines: "148-148"
---

## Statement

Let $`n`$ be a finite index type, $`o : n \to \mathbb{Z}`$ an integer labeling of $`n`$, and $`b \in M_n(\mathbb{C})`$. The matrix $`b`$ is a *Borel matrix* for $`o`$ if $`b`$ is block upper triangular with respect to $`o`$ (meaning $`b_{ij} = 0`$ whenever $`o(j) < o(i)`$) and $`\det(b) \neq 0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/FlenstedJensen/RepresentationDefs.lean#L148-L148)

```lean
def IsBorelMatrix (o : n → ℤ) (b : Matrix n n ℂ) := b.BlockTriangular o ∧ b.det ≠ 0
```
