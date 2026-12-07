---
type: definition
title: "Numbering the Grid Indices"
status: draft
depends_on: [grh_block_index, grh_row_index, grh_basis_number]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridNumber"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "23-24"
  statement_hash: "0e6da83d4f65"
  proof_hash: "345ea1bc8d72"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`z`$ be a Boolean. Write $`I_Y`$ for the [row index set](grh_row_index.md), the basis index set of $`Y_0`$, $`r\in\mathbb N`$ for the row rank of $`D`$, and $`\beta\colon I_Y\to\mathrm{Fin}(r)`$ for the [chosen numbering](grh_basis_number.md), a bijection. Here $`\mathrm{Fin}(n)=\{k\in\mathbb N\mid k< n\}`$. Write $`z_{\mathbb N}=0`$ when $`z`$ is false and $`z_{\mathbb N}=1`$ when $`z`$ is true, and write $`\{*\}`$ for a one-point set.

We write $`\beta_z`$ for the grid numbering, the bijection from $`I_Y\sqcup\{*\}^{\sqcup z_{\mathbb N}}`$ (the set $`I_Y`$ with $`z_{\mathbb N}`$ [copies of the point adjoined](grh_block_index.md)) to $`\mathrm{Fin}(r+z_{\mathbb N})`$ defined as follows. When $`z`$ is false, the domain is $`I_Y`$ and the bijection is $`\beta`$. When $`z`$ is true, the domain is the disjoint union $`I_Y\sqcup\{*\}`$ and the bijection is given by

```math
\beta_{\mathrm{true}}(\mathrm{inl}(x))=\beta(x),\qquad
\beta_{\mathrm{true}}(\mathrm{inr}(*))=r.
```

In the first formula, $`\beta(x)`$ is viewed as the same natural number in $`\mathrm{Fin}(r+1)`$. In the true case the inverse sends $`k< r`$ to $`\mathrm{inl}(\beta^{-1}(k))`$ and sends $`r`$ to $`\mathrm{inr}(*)`$. In the false case the inverse is $`\beta^{-1}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L23-L24)

```lean
/-- The numbering of the base index set by natural numbers: the given numbering on R, and r for
the extra point. -/
def gridNumber : BlockIndex D.RowIndex Unit z.toNat ≃ Fin (D.r + z.toNat) :=
  z.rec D.basisNumber ((D.basisNumber.sumCongr finOneEquiv.symm).trans finSumFinEquiv)
```
