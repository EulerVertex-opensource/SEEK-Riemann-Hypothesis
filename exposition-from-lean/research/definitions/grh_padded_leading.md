---
type: definition
title: "Square matrix with leading rows retained and remaining rows set to identity"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.paddedLeading"
  module: "New.Filling.BoxPartition"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BoxPartition.lean"
  lines: "318-318"
  statement_hash: "cf870b5a3803"
  proof_hash: "d60e21792ad7"
---

## Statement

Let $`\mathfrak{s}`$ be a shape, consisting of a natural number $`\rho`$, a finite index set $`\kappa`$, and a distinguished index $`k_0\in\kappa`$. Let $`R`$ be a commutative ring, take $`j\in\{0,\ldots,\rho+1\}`$, and let $`Z`$ be an $`R`$-valued matrix with rows and columns indexed by $`\{0,\ldots,\rho\}`$. We write $`\mathrm{pad}_j(Z)`$ for the $`R`$-valued matrix with the same row and column indices whose leading rows are those of $`Z`$ and whose remaining rows are identity rows: for every $`a,b\in\{0,\ldots,\rho\}`$, its entries are

```math
\mathrm{pad}_j(Z)_{ab}=\begin{cases}
Z_{ab} & \text{if } a< j,\\
1_R & \text{if } a\ge j \text{ and } a=b,\\
0_R & \text{if } a\ge j \text{ and } a\ne b.
\end{cases}
```

The row cutoff compares $`a`$ and $`j`$ as natural numbers. Thus $`j=0`$ gives the identity matrix and $`j=\rho+1`$ gives $`Z`$. Only the number $`\rho`$ of the shape enters the formula.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BoxPartition.lean#L318-L318)

```lean
/-- The square matrix whose rows a < j are those of Z and whose other rows are those of the
identity matrix. -/
def paddedLeading := of fun a b ↦ ite (a.1 < ↑j) (Z a b) (ite (a = b) 1 0)
```
