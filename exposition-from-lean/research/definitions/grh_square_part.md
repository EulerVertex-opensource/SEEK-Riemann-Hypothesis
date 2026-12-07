---
type: definition
title: "Square part of an array at a given index"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "PolyRep.squarePart"
  module: "Lib.GLn.SchurModule.Gram"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/Gram.lean"
  lines: "23-23"
  statement_hash: "475c2709a1cc"
  proof_hash: "8ddcece44b16"
---

## Statement

Let $`\Phi`$ be an index set, let $`R`$ be any set, and let $`n_\sigma`$ be a finite set for each $`\sigma\in\Phi`$. Write $`r_\sigma=|n_\sigma|`$ and let $`e_\sigma\colon n_\sigma\xrightarrow{\sim}\{0,\ldots,r_\sigma-1\}`$ be a family of bijections onto the zero-based indices (empty when $`r_\sigma=0`$). Given an array $`y\colon (\bigsqcup_{\sigma\in\Phi}n_\sigma)\times\mathbb N\to R`$, we write $`y^{\square}_\tau`$, for each $`\tau\in\Phi`$, for the square part of $`y`$ at $`\tau`$: the $`R`$-valued matrix whose rows and columns are both indexed by $`n_\tau`$, with entry in row $`a`$ and column $`b`$

```math
\bigl(y^{\square}_\tau\bigr)_{a,b}=y\bigl((\tau,a),e_\tau(b)\bigr),\qquad a,b\in n_\tau,
```

where $`e_\tau(b)`$ is viewed as a natural number. Thus column $`b`$ uses column number $`e_\tau(b)`$ of the $`\tau`$-block of $`y`$. If $`n_\tau`$ is empty, the matrix has no entries. The square part depends on the chosen bijections $`e`$, which are fixed.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/Gram.lean#L23-L23)

```lean
/-- For an array y and enumerations e_τ of the rows, the square matrices with (a,b) entry
y((τ,a), e_τ(b)): the first |n_τ| columns of block τ. -/
def squarePart τ := of (y ⟨⟨τ, ·⟩, e τ ·⟩)
```
