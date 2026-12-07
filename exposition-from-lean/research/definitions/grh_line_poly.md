---
type: definition
title: "The line polynomial as a product of coordinate minors"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_lift_index, grh_big_index, grh_pos_rank, grh_untwisted_aux_pair, grh_reduced_half_gap, grh_data_basis_vec, grh_letter_minor, grh_data_phi, grh_space_w, grh_pad_index]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.linePoly"
  module: "New.Rows.LineCoordinates"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/LineCoordinates.lean"
  lines: "104-106"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) with $`m`$ theta lifts and let $`j`$ be a [lift index](../definitions/grh_lift_index.md) with $`1\le j\le m`$. Write $`E`$ for the [CM field](../definitions/grh_data_e.md) attached to $`D`$ and $`\Phi`$ for its [set of infinite places](../definitions/grh_data_phi.md). For each $`\tau\in\Phi`$ and each $`0\le h<\mathrm{posRank}_D(j)`$, let $`k^+_j(\tau,h)`$ be the positive-sign column count $`\mathrm{colsPlus}(\tau,h)`$ of the [untwisted auxiliary pair](../definitions/grh_untwisted_aux_pair.md) at $`j`$. Here $`\mathrm{posRank}_D(j)`$ is the [positive rank](../definitions/grh_pos_rank.md). The determinant index set has cardinality
```math
|\mathrm{DetIndex}(j,\tau)| =
\mathrm{reducedHalfGap}(D) +
\sum_{0\le h<\mathrm{posRank}_D(j)} k^+_j(\tau,h),
```
where $`\mathrm{reducedHalfGap}(D)`$ is the [reduced half-gap](../definitions/grh_reduced_half_gap.md).

The row maps take values in the row index set of the [signed diagonal space](../definitions/grh_space_w.md) $`W_j`$ with its [negative and positive padding blocks](../definitions/grh_pad_index.md). Write $`\mathrm{basisVec}_D`$ for the [basis index map](../definitions/grh_data_basis_vec.md).

- For $`0\le i< m`$, the negative row map $`\nu^-_j`$ sends $`i`$ to row $`i`$ of the negative padding block if $`i< j`$ and to $`\mathrm{basisVec}_D(\mathrm{posRank}_D(i))`$ otherwise.
- For $`h\in\mathbb N`$ and $`0\le i<2m`$, the positive row map $`\nu^+_{j,h}`$ sends $`i`$ to $`\mathrm{basisVec}_D(h+i)`$ if $`h+i<\mathrm{posRank}_D(j)`$ and to row $`i`$ of the positive padding block otherwise.

Each base in the product is a [letter minor](../definitions/grh_letter_minor.md), the determinant of a square matrix of indeterminates over $`\mathbb C`$ at $`\tau`$. The $`m\times m`$ matrix $`y_\tau^-`$ uses rows indexed by $`\nu^-_j`$ and columns from the right summand of $`\mathrm{Fin}(2m)\sqcup\mathrm{Fin}(m)`$. The $`2m\times 2m`$ matrix $`y_{\tau,h}`$ uses rows indexed by $`\nu^+_{j,h}`$ and columns from the left summand.

The line polynomial $`\Lambda_j`$ of $`D`$ at $`j`$ is
```math
\prod_{\tau\in\Phi}\left(
\det(y_\tau^-)^{|\mathrm{DetIndex}(j,\tau)| + |\mathrm{BigIndex}(j)| + m}
\prod_{0\le h<\mathrm{posRank}_D(j)} \det(y_{\tau,h})^{k^+_j(\tau,h)}
\right),
```
where $`\mathrm{BigIndex}(j)`$ is the [enlarged index set](../definitions/grh_big_index.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L104-L106)

```lean
def linePoly := ∏ τ, letterMinor τ (negIndex j) inr ^
  (Fintype.card (DetIndex j τ) + Fintype.card (BigIndex j) + D.m) * ∏ h :
  Fin (D.posRank j), letterMinor τ (posRowIndex j h) inl ^ (untwistedAuxPair j).colsPlus τ h
```
