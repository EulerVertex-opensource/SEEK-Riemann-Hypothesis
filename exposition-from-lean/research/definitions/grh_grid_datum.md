---
type: definition
title: "Complex linear functionals on functions of grid matrix tuples"
status: draft
depends_on: [grh_edge_tuple, grh_m_fold_twist, grh_grid_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.GridDatum"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "26-26"
  statement_hash: "17893280132f"
  proof_hash: "a951e6e9be32"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D'\in\mathrm{Data}(P)`$ be admissible data, and let $`\vartheta\in\mathrm{Twist}^{(m)}(D')`$ be an $`m`$-fold [twist](grh_m_fold_twist.md) of $`D'`$. Let $`E`$ be the CM field of $`D'`$, let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, and set $`R=\mathcal O_E/\mathfrak m_\vartheta`$. The node set is $`N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. For a node $`p=(z,i,j)`$, write $`I_p=I_z(i,j)`$ for its basis [index set](grh_grid_index.md). An edge tuple assigns to each ordered pair $`(p,q)\in N\times N`$ a matrix over $`R`$ with rows indexed by $`I_q`$ and columns indexed by $`I_p`$. Thus the [space of edge tuples](grh_edge_tuple.md) is

```math
\mathcal S_\vartheta=\prod_{(p,q)\in N\times N}\mathrm{Mat}_{I_q\times I_p}(R).
```

A grid datum is a complex-linear functional on the vector space of all complex-valued functions on this edge-tuple space, with pointwise addition and scalar multiplication. We write $`(\mathbb C^{\mathcal S_\vartheta})^{*}`$ for the space of grid data. In full,

```math
(\mathbb C^{\mathcal S_\vartheta})^{*}=\mathrm{Hom}_{\mathbb C}\!\bigl(\{f\colon\mathcal S_\vartheta\to\mathbb C\},\mathbb C\bigr).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L26-L26)

```lean
/-- Data: complex linear functionals on the space of complex functions of tuples of matrices
(`Data.EdgeTuple`). -/
abbrev GridDatum := (EdgeTuple ϑ → ℂ) →ₗ[ℂ] ℂ
```
