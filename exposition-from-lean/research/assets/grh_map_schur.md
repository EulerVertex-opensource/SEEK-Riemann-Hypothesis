---
type: lemma
title: "Entrywise compatibility of Schur matrices with ring homomorphisms"
status: draft
source:
  kind: note
depends_on: [grh_schur_map]
uses_definitions: [grh_schur_2, grh_weyl_index_fam]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "map_schur"
  module: "Lib.GLn.SchurModule.SchurMatrix"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/SchurMatrix.lean"
  lines: "158-159"
  statement_hash: "4763a1902e68"
  proof_hash: "c138fe316f90"
---

## Statement

Let $`R`$ and $`S`$ be commutative rings, let $`\Phi`$ be a finite set, and for each $`\tau\in\Phi`$ let $`n_\tau`$ and $`n'_\tau`$ be finite row index sets. Let $`\kappa_\tau\colon\mathbb N\to\mathbb N`$ be a multiplicity function for each $`\tau`$. Assume that for every $`\tau`$ one has $`|n_\tau|\le |n'_\tau|`$ and that $`\kappa_\tau(d)=0`$ for every natural number $`d`$ with $`|n_\tau|< d<|n'_\tau|`$.

For every family $`z=(z_\tau)_{\tau\in\Phi}`$ with $`z_\tau\in R^{n'_\tau\times n_\tau}`$, every ring homomorphism $`\varphi\colon R\to S`$, and every $`i\in I_{n',\kappa}`$ and $`j\in I_{n,\kappa}`$ in the [index sets of families of chosen standard tableaux](../definitions/grh_weyl_index_fam.md), the [Schur matrices](../definitions/grh_schur_2.md) satisfy

```math
\varphi\bigl(S_\kappa(z)_{ij}\bigr)
=S_\kappa(z^\varphi)_{ij},
\qquad z^\varphi_\tau(b,a)=\varphi\bigl(z_\tau(b,a)\bigr).
```

The row index $`i`$ chooses at each $`\tau`$ a filling in the fixed standard set for rows $`n'_\tau`$, heights below $`|n'_\tau|`$, and multiplicities $`\kappa_\tau`$. The column index $`j`$ makes the corresponding choices for $`n_\tau`$.

## Proof

This is the $`(i,j)`$ entry of the matrix identity $`S_\kappa(z^\varphi)=\varphi\bigl(S_\kappa(z)\bigr)`$ expressing that [Schur matrices commute with extension of coefficients](./grh_schur_map.md), which applies because the hypotheses say that $`n'`$ fits $`n`$ for $`\kappa`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/SchurMatrix.lean#L158-L159)

```lean
lemma map_schur i j : φ (schur κ z i j) = schur κ (fun τ ↦ of (φ <| z τ · ·)) i j :=
  schur_map h z φ ▸ rfl
```
