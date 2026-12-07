---
type: definition
title: "Integral form of a matrix representation"
status: draft
source:
  kind: note
  location: "Appendix A, item A.83 of the paper"
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, paper-appendix-backfill]
formal:
  system: lean4
  decl: "IsLatticeIn"
  module: "Lib.General.NumberTheory.StableLattice"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/NumberTheory/StableLattice.lean"
  lines: "80-80"
---

## Statement

Let $`\ell`$ be a prime natural number and let $`F=\overline{\mathbb{Q}_\ell}`$ be the algebraic closure of the $`\ell`$-adic field. Let $`O`$ be a coefficient ring, meaning $`O=\{x\in K: |x|_\ell\le 1\}`$ for some finite Galois intermediate field $`\mathbb{Q}_\ell\subseteq K\subseteq F`$, with the absolute value inherited from $`F`$. Write $`\iota:O\hookrightarrow F`$ for the inclusion and $`\iota_*`$ for its entrywise application to matrices.

Let $`n`$ be a finite index set, let $`G`$ be a group, and let $`r:G\to\mathrm{GL}_n(F)`$ and $`u:G\to\mathrm{Mat}_{n\times n}(O)`$ be monoid homomorphisms, where the matrix monoid uses matrix multiplication and the identity matrix. $`r`$ admits $`u`$ as an integral form exactly when

```math
\exists P\in\mathrm{GL}_n(F)\quad \forall g\in G,\qquad P^{-1}r(g)P=\iota_*(u(g))
```

as an equality in $`\mathrm{Mat}_{n\times n}(F)`$. The left side denotes the underlying matrix of the product in $`\mathrm{GL}_n(F)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/NumberTheory/StableLattice.lean#L80-L80)

```lean
def IsLatticeIn (u : G →* Matrix n n O) := ∃ P, ∀ g, ↑(P⁻¹ * r g * P) = (u g).map O.1.val
```
