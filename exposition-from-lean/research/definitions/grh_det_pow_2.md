---
type: definition
title: "Product of powers of block determinants"
status: draft
depends_on: [grh_minor_2, grh_row_pos]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "detPow"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "115-115"
  statement_hash: "981ede73ab15"
  proof_hash: "0d6f8afb5b12"
---

## Statement

Let $`R`$ be a commutative ring, let $`\Phi`$ be a finite set, let $`n(\tau)`$ be a finite set for each $`\tau\in\Phi`$, and let $`e\colon\Phi\to\mathbb N`$. Set $`M=\coprod_{\tau\in\Phi}n(\tau)`$, whose elements are pairs $`(\tau,a)`$ with $`a\in n(\tau)`$. We write $`\Delta_n^{e}`$ for the element of the polynomial ring over $`R`$ in the indeterminates $`y_{a,j}`$ indexed by $`(a,j)\in M\times\mathbb N`$ defined below.

For each $`\tau\in\Phi`$, put $`h_\tau=|n(\tau)|`$ and let $`b_\tau(i)=\mathrm{num}_\tau^{-1}(i)`$ for $`0\le i< h_\tau`$, where $`\mathrm{num}_\tau`$ is the [fixed numbering of rows](grh_row_pos.md) at $`\tau`$, with the index set empty when $`h_\tau=0`$. Then

```math
\Delta_n^{e}
=\prod_{\tau\in\Phi}
\left(\det\left[ y_{(\tau,b_\tau(i)),\,j} \right]_{0\le i,j< h_\tau}\right)^{e(\tau)}.
```

The column index $`j`$ is viewed as a natural number, so the matrix uses the first $`h_\tau`$ columns starting at column $`0`$. An empty determinant, a zeroth power, and an empty product each have value $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L115-L115)

```lean
/-- The product over places τ of the determinant of the variables in all rows of block τ (fixed
enumeration) and first |n_τ| columns, raised to e_τ. -/
def detPow := ∏ τ, minor (m := Σ τ, n τ) R (⟨τ, (equivFin (n τ)).symm ·⟩) ^ e τ
```
