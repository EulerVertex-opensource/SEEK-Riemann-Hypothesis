---
type: definition
title: "Complex bilinear branching pairing at the grid endpoints"
status: draft
depends_on: [grh_end_branching, grh_grid_index, grh_end_weight_data, grh_std_tableau]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.endPairing"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "209-209"
  statement_hash: "5d1f72020c2e"
  proof_hash: "851089512866"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter datum and $`D`$ an admissible datum over $`P`$. Write $`m`$ for the number of theta lifts of $`D`$ and let $`\Phi`$ be the set of infinite places of the CM field $`E`$ of $`D`$. For $`z\in\{\mathrm{false},\mathrm{true}\}`$, let $`I_z=I_z(m,m)`$ be the [index set](grh_grid_index.md) of the grid node $`(z,m,m)`$ and let $`\kappa_z=\kappa^{\mathrm{end}}_z`$ be the first component of the [end weight data](grh_end_weight_data.md) of grid $`z`$. Define the coordinate index set $`A_z`$ to consist of families that choose, at each $`\tau\in\Phi`$, a tableau from the [specified standard set](grh_std_tableau.md) $`\mathcal T^{\mathrm{std}}(I_z,|I_z|,\kappa_z(\tau,\cdot))`$ with row set $`I_z`$, heights $`0\le h<|I_z|`$, and column multiplicities $`\kappa_z(\tau,h)`$.

Let $`B=B^{\mathrm{end}}\in\mathbb Z^{A_{\mathrm{false}}\times A_{\mathrm{true}}}`$ be the [branching matrix at the terminal grid nodes](grh_end_branching.md), the witness chosen from [the existence of a branching pairing](../assets/grh_exists_branching_pairing.md). Write $`B_{\mathbb C}`$ for $`B`$ with each entry viewed in $`\mathbb C`$. We write $`\langle\cdot,\cdot\rangle_{\mathrm{end}}`$ for the endpoint pairing, the complex bilinear map on $`\mathbb C^{A_{\mathrm{false}}}\times\mathbb C^{A_{\mathrm{true}}}`$ given, in that order, by
```math
\langle v',v\rangle_{\mathrm{end}}
=(v')^{\mathsf T}B_{\mathbb C}v
=\sum_{a\in A_{\mathrm{false}}}\sum_{b\in A_{\mathrm{true}}}
 v'(a)(B_{\mathbb C})_{ab}v(b).
```
The transpose is ordinary, with no complex conjugation. In curried form, the pairing sends $`v'`$ to the complex-linear functional obtained by applying $`B_{\mathbb C}`$ to $`v`$ and taking the ordinary dot product with $`v'`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L209-L209)

```lean
/-- The complex bilinear form (v′, v) ↦ v′ᵀBv of the branching matrix B = `Data.endBranching`. -/
abbrev endPairing := (dotProductBilin ℂ ℂ).compl₂ (D.endBranching.1.map (↑)).mulVecLin
```
