---
type: definition
title: "Row-coloured Borel multiplication"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "borelMul"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "24-24"
  statement_hash: "0074e680e448"
  proof_hash: "f391d6b06219"
---

## Statement

Let $`m`$ be a set of row indices, $`\Phi`$ a set of colours, and $`R`$ a commutative ring. Given a row colouring $`c\colon m\to\Phi`$ and arrays $`b\colon\Phi\times(\mathbb N\times\mathbb N)\to R`$ and $`y\colon m\times\mathbb N\to R`$, we write $`y\cdot_c b\colon m\times\mathbb N\to R`$ for the array defined by

```math
(y\cdot_c b)(a,j)=\sum_{i=0}^{j} y(a,i)\,b\bigl(c(a),(i,j)\bigr)
```

for every $`a\in m`$ and $`j\in\mathbb N`$. The sum includes both endpoints and uses the upper-triangular entries of $`b`$ for the colour $`c(a)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L24-L24)

```lean
/-- For row colouring c, arrays b and y, the array yb with (a,j) entry Σ_{i≤j} y(a,i)
b(c(a),i,j), using the upper triangular part of b for a's colour. -/
def borelMul (b y : _ → R) (x : m × ℕ) := ∑ i ∈ range (x.2 + 1), y (x.1, i) * b (c x.1, i, x.2)
```
