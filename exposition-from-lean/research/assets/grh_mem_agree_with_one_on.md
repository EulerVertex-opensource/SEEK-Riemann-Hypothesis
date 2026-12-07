---
type: lemma
title: "Membership in the subgroup of matrices agreeing with the identity on a relation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_agree_with_one_on]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "mem_agreeWithOneOn"
  module: "Lib.General.LinearAlgebra.ExtendColumns"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/ExtendColumns.lean"
  lines: "124-125"
  statement_hash: "2053e9f08bd8"
  proof_hash: "40efca774274"
---

## Statement

Let $`R`$ be a commutative ring, let $`n`$ be a finite index type, and let $`r`$ be a binary relation on $`n`$. Suppose that for all $`i,k,j\in n`$, if $`r(i,j)`$ holds, then $`r(i,k)`$ or $`r(k,j)`$ holds, and let $`\mathrm{GL}_n(R)_r`$ be the [subgroup of invertible matrices agreeing with the identity](../definitions/grh_agree_with_one_on.md) on $`r`$. For every $`x\in\mathrm{GL}_n(R)`$, where $`x_{ab}`$ denotes the $`(a,b)`$ entry of its underlying matrix and $`I`$ is the identity matrix over $`R`$ indexed by $`n`$, one has

```math
x\in\mathrm{GL}_n(R)_r
\quad\Longleftrightarrow\quad
\forall a,b\in n,\; r(a,b)\implies x_{ab}=I_{ab}.
```

## Proof

This is the defining condition of $`\mathrm{GL}_n(R)_r`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/ExtendColumns.lean#L124-L125)

```lean
lemma mem_agreeWithOneOn {h x} : x ∈ agreeWithOneOn r R h ↔ ∀ a b : n, r a b → x a b =
  (1 : Matrix ..) a b := .rfl
```
