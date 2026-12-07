---
type: lemma
title: "Primitivity of the first block of columns of an invertible matrix over a subring"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_int_gl_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isPrimitiveMatrix_firstCols"
  module: "Lib.General.LinearAlgebra.PartnerAlgebra"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/PartnerAlgebra.lean"
  lines: "56-57"
---

## Statement

Let $`R`$ be a commutative ring, let $`O \subseteq R`$ be a subring, let $`a, b, n`$ be index types with $`n`$ finite, and let $`e : b \oplus a \simeq n`$ be an equivalence. If $`k \in \mathrm{intGL}_n(O)`$ lies in the [integral general linear group](../definitions/grh_int_gl_2.md) over $`O`$, then the $`n \times b`$ matrix $`\mathrm{firstCols}_e(k)`$ consisting of the columns of $`k`$ indexed by $`e \circ \mathrm{inl}`$ is a primitive matrix over $`O`$ (that is, it has entries in $`O`$ and admits a left inverse with entries in $`O`$).

## Proof

Since $`k \in \mathrm{intGL}_n(O)`$, both $`k`$ and $`k^{-1}`$ have entries in $`O`$. Hence $`\mathrm{firstCols}_e(k)`$ and the $`b \times n`$ matrix $`\mathrm{invFirstRows}_e(k)`$ consisting of the rows of $`k^{-1}`$ indexed by $`e \circ \mathrm{inl}`$ both have entries in $`O`$, and $`\mathrm{invFirstRows}_e(k) \cdot \mathrm{firstCols}_e(k) = I_b`$ because $`k^{-1} k = I_n`$. Thus $`\mathrm{firstCols}_e(k)`$ is primitive over $`O`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/PartnerAlgebra.lean#L56-L57)

```lean
omit [Fintype b] in
lemma isPrimitiveMatrix_firstCols {k} (hk : k ∈ intGL n O) :
  IsPrimitiveMatrix O (firstCols e k) := by use ?_, invFirstRows e k <;> aesop_cat
```
