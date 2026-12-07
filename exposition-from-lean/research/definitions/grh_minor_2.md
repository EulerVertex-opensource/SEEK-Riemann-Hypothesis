---
type: definition
title: "Polynomial h×h minor of the generic matrix on a chosen row tuple and the first h columns"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "minor"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "53-53"
  statement_hash: "5c33d1b0cc78"
  proof_hash: "1e76a58f43b2"
---

## Statement

Let $`R`$ be a commutative ring, $`m`$ a set indexing rows, and $`h`$ a natural number. Let $`R[x_{i,k} : i\in m,\ k\in\mathbb N]`$ be the polynomial ring in row- and column-indexed variables, with one variable per row $`i\in m`$ and column $`k\in\mathbb N`$. For a tuple $`I\colon\{0,\ldots,h-1\}\to m`$ of rows (repetitions allowed), we write $`\Delta_{I,< h}`$ for the element of $`R[x_{i,k} : i\in m,\ k\in\mathbb N]`$ given by the determinant of the $`h\times h`$ matrix $`M`$ over this ring whose rows and columns are indexed by $`\{0,\ldots,h-1\}`$ and whose $`(p,q)`$ entry is the variable $`x_{I(p),q}`$, with the column index $`q`$ read as a natural number. In symbols, $`\Delta_{I,< h} = \det\bigl((x_{I(p),q})_{0\le p,q< h}\bigr) = \sum_{\sigma\in S_h} \mathrm{sgn}(\sigma) \prod_{p} x_{I(p),\sigma(p)}`$. If $`I`$ has a repeated row, two rows of $`M`$ are equal and the minor is $`0`$. No hypotheses are needed beyond $`R`$ being a commutative ring.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L53-L53)

```lean
/-- For an h-tuple I of rows, the polynomial determinant of the h×h matrix of variables in rows
I and the first h columns. -/
def minor (I : Fin h → m) : MatrixPoly m R := det (of (X ⟨I ·, ·⟩))
```
