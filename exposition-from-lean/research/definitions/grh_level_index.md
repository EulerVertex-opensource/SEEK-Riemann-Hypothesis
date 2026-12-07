---
type: definition
title: "Index of the node level in the general linear group, as a complex number"
status: draft
depends_on: [grh_node_level, grh_grid_modulus, grh_grid_index, grh_reduce_to_triangle, grh_triangle_modulus]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.levelIndex"
  module: "New.Seesaw.PairTensorData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/PairTensorData.lean"
  lines: "108-108"
  statement_hash: "5b09b7facfd1"
  proof_hash: "5fd600f1fcb5"
uses_definitions: []
---

## Statement

Fix admissible data $`D`$ over parameters $`P`$ and an $`m`$-fold twist $`\vartheta`$. Let $`E`$ be the CM field of $`D`$, let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md), and put $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$. For a node $`p=(z,a,b)\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, let $`I_p=I_z(a,b)`$ be the [index set of the grid node](grh_grid_index.md) and $`G_p=\mathrm{GL}_{I_p}(R_\vartheta)`$. The [level subgroup](grh_node_level.md) $`\bar K_{\vartheta,p}\le G_p`$ is trivial if $`z=\mathrm{false}`$ and $`a=0`$. Otherwise it is the kernel of the map $`\mathrm{GL}_{I_p}(R_\vartheta)\to\mathrm{GL}_{I_p}(\mathcal O_E/\mathfrak m^{\triangle}_{\mathrm{true},\vartheta})`$ induced entrywise by the [reduction](grh_reduce_to_triangle.md) $`x\mapsto x\bmod\mathfrak m^{\triangle}_{\mathrm{true},\vartheta}`$ to the residue ring of the [triangle modulus](grh_triangle_modulus.md). We write $`[\mathrm{GL}_{I_p}(R_\vartheta):\bar K_{\vartheta,p}]`$ for the index of this subgroup, a natural number, viewed in $`\mathbb C`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/PairTensorData.lean#L108-L108)

```lean
/-- The index of the level `Data.nodeLevel` at node (a, b) of grid z in the general linear group,
as a complex number. -/
abbrev levelIndex z a b := ((nodeLevel ϑ (z, a, b)).index : ℂ)
```
