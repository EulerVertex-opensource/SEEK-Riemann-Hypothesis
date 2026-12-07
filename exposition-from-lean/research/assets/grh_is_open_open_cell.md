---
type: lemma
title: "Openness of the open cell"
status: draft
source:
  kind: note
depends_on: [grh_mem_open_cell_iff, grh_continuous_gram_disc_real]
uses_definitions: [grh_shape_open_cell, grh_gram_disc_real]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isOpen_openCell"
  module: "New.RealPlace.GramSectionBounds"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/RealPlace/GramSectionBounds.lean"
  lines: "67-68"
  statement_hash: "2654760c25c5"
  proof_hash: "ad4e942e27be"
---

## Statement

Let $`\mathfrak{s}`$ be any shape, consisting of a natural number $`\varrho`$, a finite index set $`\kappa`$, and a distinguished element $`k_0\in\kappa`$. Put $`n=\varrho+1`$. In the space of complex $`n\times n`$ matrices with its usual topology, the [open cell](../definitions/grh_shape_open_cell.md)
```math
\mathbb D_{\mathfrak{s}}=\{Z : \det Z\ne 0\ \text{and}\ |(Z^{-1})_{n,n}|<1\}
```
is open, where the entry $`(n,n)`$ is the last diagonal entry in one-based indexing.

## Proof

Fix $`\mathfrak{s}`$ and let $`\mathfrak d_1`$ be the [real Gram discriminant](../definitions/grh_gram_disc_real.md) on its complex matrix space. By [the equivalence of open-cell membership with positivity of the real Gram discriminant](grh_mem_open_cell_iff.md), for every matrix $`Z`$ in this space, $`Z\in\mathbb D_{\mathfrak{s}}`$ if and only if $`0<\mathfrak d_1(Z)`$. The equivalence applies to singular matrices as well, since it assumes no condition on $`Z`$. Thus
```math
\mathbb D_{\mathfrak{s}}=\mathfrak d_1^{-1}((0,\infty)).
```
The function $`\mathfrak d_1`$ is continuous by the [continuity of the real Gram discriminant](grh_continuous_gram_disc_real.md). The ray $`(0,\infty)`$ is open in $`\mathbb{R}`$, so its preimage under $`\mathfrak d_1`$ is open by continuity. The set equality gives the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/RealPlace/GramSectionBounds.lean#L67-L68)

```lean
/-- The open cell, the domain of the double coset section, is an open set. -/
lemma isOpen_openCell : IsOpen 𝔰.openCell :=
  Set.ext (@mem_openCell_iff 𝔰) ▸ isOpen_Ioi.preimage continuous_gramDiscReal
```
