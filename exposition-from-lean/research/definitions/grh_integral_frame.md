---
type: definition
title: "Integral Frame with Three Column Blocks"
status: draft
depends_on: [grh_semilocal_field]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IntegralFrame"
  module: "Lib.Weil.GaussSum.ShearInvariance"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/GaussSum/ShearInvariance.lean"
  lines: "107-110"
  statement_hash: "de537f57eb86"
  proof_hash: "897bcb6ee597"
uses_definitions: []
---

## Statement

Let $`F`$ be a [semilocal field](grh_semilocal_field.md) with distinguished compact open subring $`O\subseteq F`$, and let $`m,n,p`$ be finite index sets. An integral frame consists of six matrices over $`F`$ subject to defining conditions; we write $`\mathrm{Fr}_O(m;n,p)`$ for the set of integral frames. The column blocks $`K,L`$ have row index $`m`$ and column index $`p`$, and $`I`$ has row index $`m`$ and column index $`n`$. The row blocks $`K',L'`$ have row index $`p`$ and column index $`m`$, and $`I'`$ has row index $`n`$ and column index $`m`$.

Write $`S=p\sqcup(n\sqcup p)`$ for the right-associated disjoint union, with separate copies of $`p`$. Form $`P`$ with row index $`m`$ and column index $`S`$ by concatenating the columns of $`K,I,L`$ in that order. Form $`Q`$ with row index $`S`$ and column index $`m`$ by stacking the rows of $`K',I',L'`$ in that order. It is required that $`P`$ and $`Q`$ have entries in $`O`$ and that

```math
PQ=\mathrm{Id}_{m},\qquad QP=\mathrm{Id}_{S}.
```

Here $`\mathrm{Id}_{T}`$ denotes the identity matrix indexed by $`T`$ on both axes. The definition allows empty index sets.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/GaussSum/ShearInvariance.lean#L107-L110)

```lean
/-- An integral invertible matrix over F cut into column blocks (K I L), with its integral
inverse cut into row blocks K′, I′, L′. -/
structure IntegralFrame where
  (K L : Matrix m p F) (I : Matrix m n F) (K' L' : Matrix p m F) (I' : Matrix n m F)
  spec : let P := fromCols K (fromCols I L); let Q := fromRows K' (fromRows I' L')
    IsIntMatrix O P ∧ IsIntMatrix O Q ∧ P * Q = 1 ∧ Q * P = 1
```
