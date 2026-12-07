---
type: definition
title: "Change of basis on a tuple of grid matrices"
status: draft
depends_on: [grh_edge_tuple, grh_data_node, grh_grid_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.tupleAction"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "44-44"
  statement_hash: "2ef3c8530e8a"
  proof_hash: "303630fc757e"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D'`$ for $`P`$, and an $`m`$-fold twist $`\vartheta'`$ of $`D'`$. Let $`E`$ be the CM field of $`D'`$, let $`\mathfrak m=\mathfrak m_{\vartheta'}`$ be the ideal of the [grid modulus](grh_grid_modulus.md) of $`\vartheta'`$, the modulus of $`D'`$ attached to $`\vartheta'`$ with the exponent $`b_1`$ of $`D'`$ and with the tame places of $`\vartheta'`$ included, and put $`R=\mathcal O_E/\mathfrak m`$.

A node is any triple $`p=(z,i,j)\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. Its finite basis index set is $`I_p=I_z(i,j)`$, the [index set](grh_grid_index.md) of the grid node. Given a family $`g=(g_p)_p`$ with $`g_p\in\mathrm{GL}_{I_p}(R)`$ for every node $`p`$, and an [edge tuple](grh_edge_tuple.md) $`S=(S_e)_e\in\mathcal S_{\vartheta'}`$ with $`S_e\in\mathrm{Mat}_{I_q\times I_p}(R)`$ for every ordered pair $`e=(p,q)`$ of nodes, we write $`g\cdot S`$ for the change of basis of $`S`$ by $`g`$, the tuple whose matrix at $`e`$ is

```math
(g\cdot S)_{(p,q)}=g_q^{-1}S_{(p,q)}g_p\in\mathrm{Mat}_{I_q\times I_p}(R).
```

The rows are indexed by the target node $`q`$ and the columns by the source node $`p`$. Both multiplications use the underlying matrices of the indicated general linear group elements. The formula applies to every ordered pair, including $`p=q`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L44-L44)

```lean
/-- The tuple S moved by g: on an edge from P to P′ the matrix x becomes g_{P′}⁻¹ x g_P. -/
def tupleAction (S : EdgeTuple ϑ') (e : Node × Node) := (g e.2)⁻¹.1 * S e * (g e.1).1
```
