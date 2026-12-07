---
type: definition
title: "Marked triples for a finite adelic subgroup"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "MarkedTriple"
  module: "Lib.Shimura.IntegralModel.NeatLevel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/IntegralModel/NeatLevel.lean"
  lines: "68-68"
  statement_hash: "70ff52fc47ce"
  proof_hash: "44b1bf42a2e0"
---

## Statement

Let $`E`$ be a number field, let $`n`$ be a finite index set for the rows and columns of matrices, and let $`K`$ be a subgroup of $`\mathrm{GL}_n(\mathbb A_{E,f})`$, where $`\mathbb A_{E,f}`$ is the ring of finite adeles of $`E`$. For a set $`Z`$, by default $`Z=\mathbb C`$, the set of marked triples is the product

```math
\bigl(\mathrm{GL}_n(\mathbb A_{E,f})/K\bigr) \times \mathrm{GL}_n(E) \times Z
=\{(xK,y,z):x\in\mathrm{GL}_n(\mathbb A_{E,f}),\ y\in\mathrm{GL}_n(E),\ z\in Z\}.
```

An element is a triple $`(xK,y,z)`$ whose first entry is a left coset of $`K`$ represented by $`x\in\mathrm{GL}_n(\mathbb A_{E,f})`$, whose second entry is an invertible $`n`$-indexed matrix $`y`$ over $`E`$, and whose third entry is an element $`z\in Z`$. The three entries are independent.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/IntegralModel/NeatLevel.lean#L68-L68)

```lean
/-- Triples (xK, y, z) of a coset of K in GL_n of the finite adeles, an element y of GL_n(E) and
an element z of a type Z, by default ℂ. -/
def MarkedTriple (Z := ℂ) := (_ ⧸ K) × GL n E × Z
```
