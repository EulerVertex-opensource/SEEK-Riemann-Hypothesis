---
type: definition
title: "Left inverses on the μ-edges of a finite set of node pairs"
status: draft
depends_on: [grh_edge_tuple, grh_data_node, grh_is_mu_edge, grh_grid_modulus, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.LeftInvOnMuEdges"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "57-58"
  statement_hash: "3cc10c503207"
  proof_hash: "86f7b004c1da"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D'`$ for $`P`$, and an $`m`$-fold twist $`\vartheta'`$ of $`D'`$. Let $`E`$ be the CM field of $`D'`$ and let $`R=\mathcal O_E/\mathfrak m_{\vartheta'}`$ be the residue ring of the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_{\vartheta'}`$, taking the quotient by its underlying ideal. The node set is $`\mathcal N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. For a node $`p=(z,a,b)`$, write $`I_p=I_z(a,b)`$ for its finite basis [index set](grh_grid_index.md). An [edge tuple](grh_edge_tuple.md) $`S\in\mathcal S_{\vartheta'}`$ assigns to each ordered pair $`(p,q)\in\mathcal N\times\mathcal N`$ a matrix $`S(p,q)`$ over $`R`$ with rows indexed by $`I_q`$ and columns indexed by $`I_p`$.

Let $`w`$ be a finite subset of $`\mathcal N\times\mathcal N`$. For $`p=(z,a,b)`$ and $`q=(z',a',b')`$, the pair $`(p,q)`$ is a $`\mu`$-edge [↗](grh_is_mu_edge.md) exactly when $`z=\mathrm{true}`$ if and only if $`a\ne a'`$. We say that $`S`$ is left invertible on the $`\mu`$-edges of $`w`$ if, for every $`(p,q)\in w`$ that is a $`\mu`$-edge, the matrix $`S(p,q)`$ has a left inverse over $`R`$: there exists a matrix $`L`$ over $`R`$ with rows indexed by $`I_p`$ and columns indexed by $`I_q`$ such that

```math
L\,S(p,q)=\mathrm{Id}_{I_p}.
```

The left inverse may depend on the ordered pair. If $`w`$ contains no $`\mu`$-edges, the condition holds vacuously.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L57-L58)

```lean
/-- For every pair of nodes in w that is a μ-edge (`Data.IsMuEdge`), the matrix of the tuple S at
that pair has a left inverse over O_E/𝔪. -/
abbrev LeftInvOnMuEdges (S : EdgeTuple ϑ') (w : Finset (Node × Node)) := ∀ e ∈ w, IsMuEdge e.1 e.2 →
  HasLeftInv (S e)
```
