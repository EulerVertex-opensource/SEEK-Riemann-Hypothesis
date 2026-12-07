---
type: definition
title: "Weighted degree of a monomial"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "CMLattice.monomialDeg"
  module: "Lib.CM.Sigma.PadicSeriesDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/CM/Sigma/PadicSeriesDefs.lean"
  lines: "18-18"
  statement_hash: "4e003c424606"
  proof_hash: "9dcb2e24b34f"
---

## Statement

We write $`\deg\colon\mathbb N\times(\mathbb N\times\mathbb N)\to\mathbb N`$ for the weighted degree of a monomial. For a triple $`x=(a,(b,c))`$, with $`a`$ the first coordinate and $`b,c`$ the two coordinates of the second component, it is defined by

```math
\deg(x)=a+2b+3c.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/CM/Sigma/PadicSeriesDefs.lean#L18-L18)

```lean
/-- The degree a + 2b + 3c of a triple (a, b, c): the degree of the monomial θ^a·σ^{2b}·G^c
(`CMLattice.monomialSection`) as a section. -/
@[simp] abbrev CMLattice.monomialDeg := x.1 + x.2.1 * 2 + x.2.2 * 3
```
