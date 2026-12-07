---
type: definition
title: "Matrix tuples indexed by ordered pairs of grid nodes"
status: draft
depends_on: [grh_node_index, grh_grid_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.EdgeTuple"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "21-22"
  statement_hash: "489fc9f41b20"
  proof_hash: "f3f6c1403703"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D'`$ an admissible data record for $`P`$, and $`\vartheta`$ an $`m`$-fold twist of $`D'`$. Let $`E`$ be the CM field of $`D'`$, and let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, the modulus of $`D'`$ attached to $`\vartheta`$ with the exponent $`b_1`$ of $`D'`$ and with the tame places of $`\vartheta`$ included. The common coefficient ring is $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$.

The node set is $`\mathcal N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. For a node $`p=(z,i,j)`$, let $`I_p=I_z(i,j)`$ be its [basis index set](grh_grid_index.md). The node represents $`V_{i,j}`$ when $`z=\mathrm{false}`$ and $`Z_{j,i}`$ when $`z=\mathrm{true}`$. We write $`\mathcal S_\vartheta`$ for the space of edge tuples,

```math
\mathcal S_\vartheta
=\prod_{(p,q)\in\mathcal N\times\mathcal N}
\mathrm{Mat}_{I_q\times I_p}(R_\vartheta).
```

Thus an edge tuple assigns an arbitrary matrix to each ordered pair $`(p,q)`$, including $`p=q`$. Its rows are indexed by the basis of the second node $`q`$, and its columns by the basis of the first node $`p`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L21-L22)

```lean
/-- Tuples: for each ordered pair of nodes (P, P′), a matrix over the residue ring of
`Data.gridModulus`, columns indexed by the basis of P, rows by that of P′. -/
abbrev EdgeTuple := ∀ e : _ × _,
  Matrix (D'.NodeIndex e.2) (D'.NodeIndex e.1) (gridModulus ϑ).ResRing
```
