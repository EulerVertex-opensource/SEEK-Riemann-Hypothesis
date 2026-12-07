---
type: definition
title: "Admissible Families of Matrices on the Two Grids"
status: draft
depends_on: [grh_data_2, grh_m_fold_twist, grh_node_index, grh_grid_modulus, grh_node_level, grh_grid_diag_equiv, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsAdmissibleFamily"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "39-41"
  statement_hash: "2beafacaf6cc"
  proof_hash: "4a895615c3b0"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`E`$ be the CM field of $`D`$ and put $`R=\mathcal O_E/(\mathfrak bQ)`$, the residue ring of the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_\vartheta=\mathfrak bQ`$ of $`\vartheta`$. Here $`\mathfrak b`$ is the product of the chosen prime ideals raised to the power $`b_1`$, the thick-place base weight of $`D`$, and $`Q`$ is the product of the prime ideals in the twist. For $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`i,j\in\mathbb N`$, write $`I_{z,i,j}=I_z(i,j)`$ for the [index set](grh_grid_index.md) of the grid node $`(z,i,j)`$. These are the basis index sets of $`V_{i,j}`$ for $`z=\mathrm{false}`$ and $`Z_{j,i}`$ for $`z=\mathrm{true}`$.

A family of invertible matrices $`g_{z,i,j}\in\mathrm{GL}_{I_{z,i,j}}(R)`$, indexed by all such triples $`(z,i,j)`$, is said to be admissible if both of the following conditions hold.

1. For every $`z\in\{\mathrm{false},\mathrm{true}\}`$, the matrix $`g_{z,0,m}`$ lies in the [node level](grh_node_level.md) $`\bar K_{\vartheta,(z,0,m)}`$. At the false node this means $`g_{\mathrm{false},0,m}=1`$. At the true node this means that $`g_{\mathrm{true},0,m}`$ reduces to the identity under the entrywise map induced by $`R\to\mathcal O_E/\mathfrak b`$.
2. For every $`a\in\mathbb N`$, the matrix $`g_{\mathrm{true},a,a}`$ is obtained from $`g_{\mathrm{false},a,a}`$ by adjoining a one-dimensional identity block and relabelling both rows and columns along the fixed [bijection](grh_grid_diag_equiv.md) $`e_a=\sigma^{\mathrm{diag}}_a\colon I_{\mathrm{false},a,a}\sqcup\{*\}\to I_{\mathrm{true},a,a}`$. In symbols,

```math
g_{\mathrm{true},a,a}=\mathrm{reindex}_{e_a}\!\left(\mathrm{diag}(g_{\mathrm{false},a,a},1)\right).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L39-L41)

```lean
/-- The family g lies in the level `Data.nodeLevel` at the node (0, m) of both grids, and at (a, a)
its value in Z is its value in V extended by 1. -/
def IsAdmissibleFamily {D : Data P} {ϑ : D.MFoldTwist} (g :
  ∀ p, GL (D.NodeIndex p) (gridModulus ϑ).ResRing) := (∀ z, g (z, 0, D.m) ∈ nodeLevel ..) ∧
  ∀ a, g (_, a, a) = blockInlGL (D.gridDiagEquiv a) (g (_, a, a))
```
