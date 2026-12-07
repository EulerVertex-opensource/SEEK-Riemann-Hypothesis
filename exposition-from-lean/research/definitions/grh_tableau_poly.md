---
type: definition
title: "Tableau polynomial associated with a row map"
status: draft
depends_on: [grh_tableau, grh_minor_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "tableauPoly"
  module: "Lib.General.Algebra.ZerosCostDegree"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Algebra/ZerosCostDegree.lean"
  lines: "62-62"
  statement_hash: "8f8f8bfcc712"
  proof_hash: "87d8b14aff01"
---

## Statement

Let $`\sigma`$ and $`m`$ be sets, let $`R`$ be a commutative ring, let $`N\in\mathbb N`$, and let $`k\colon\mathbb N\to\mathbb N`$. Given a row map $`e\colon\sigma\to m`$ and a [tableau](grh_tableau.md) $`T\in\mathcal T(\sigma,N,k)`$, write $`T(h,j)`$ for the function $`\mathrm{Fin}(h)\to\sigma`$ giving the entries of column $`j`$ of height $`h`$, for each $`h\in\mathrm{Fin}(N)`$ and $`j\in\mathrm{Fin}(k(h))`$. Here $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$, and $`k(h)`$ uses the natural-number value of $`h`$. The entries may repeat and satisfy no ordering condition.

In the polynomial ring over $`R`$ in commuting variables $`X_{(u,b)}`$ indexed by $`(u,b)\in m\times\mathbb N`$, we write $`\Delta_T^{e}`$ ($`R`$ implicit) for the tableau polynomial

```math
\Delta_T^{e}
=\prod_{0\le h< N}\ \prod_{0\le j< k(h)}
\det\!\left(X_{(e(T(h,j)(a)),\,b)}\right)_{0\le a,b< h}.
```

Each determinant uses the row labels obtained by applying $`e`$ to the entries of $`T(h,j)`$ in their given order and the first $`h`$ column indices $`0,\ldots,h-1`$. Empty products and the determinant of the $`0\times0`$ matrix are $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Algebra/ZerosCostDegree.lean#L62-L62)

```lean
/-- For a filling T and a row map e, the product over columns of T of the minors `minor`
whose rows are the e-images of the column's entries. -/
def tableauPoly e (T : Tableau σ N k) := ∏ h, ∏ j, @minor m R _ _ (e ∘ T h j)
```
