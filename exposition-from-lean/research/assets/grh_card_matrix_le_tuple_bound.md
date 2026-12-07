---
type: lemma
title: "Cardinality bound for matrices between grid nodes"
status: draft
source:
  kind: note
depends_on: [grh_card_grid_index_le]
uses_definitions: [grh_node_index, grh_grid_modulus, grh_tuple_bound, grh_m_fold_twist, grh_grid_index, grh_data_n]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_matrix_le_tupleBound"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "149-152"
  statement_hash: "a8fb38cc6e86"
  proof_hash: "3ab26c50c57c"
---

## Statement

Let $`P`$ be a parameter datum, let $`D`$ be admissible data for $`P`$, and let $`\vartheta`$ be an $`m`$-fold [twist](../definitions/grh_m_fold_twist.md) of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Take nodes $`p=(z,i,j)`$ and $`q=(z',i',j')`$ in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. Suppose $`i,j\le m`$ and $`i',j'\le m`$. Write $`I_p=I_z(i,j)`$ and $`I_q=I_{z'}(i',j')`$ for their finite [basis index sets](../definitions/grh_grid_index.md). Let $`R=\mathcal O_E/\mathfrak m_\vartheta`$, where $`E`$ is the CM field of $`D`$ and $`\mathfrak m_\vartheta`$ is the ideal of the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta`$, and let $`n_m`$ be the [rank at stage](../definitions/grh_data_n.md) $`m`$. The set $`\mathrm{Mat}_{I_p,I_q}(R)`$ of all matrices over $`R`$ with rows indexed by $`I_p`$ and columns indexed by $`I_q`$ satisfies
```math
\bigl|\mathrm{Mat}_{I_p,I_q}(R)\bigr|\le |R|^{(2n_m)^2}.
```

## Proof

The grid modulus has a nonzero ideal, so its residue ring $`R`$ is finite. Since $`R`$ contains its zero element, $`|R|\ge 1`$, including when $`R`$ has one element. Each matrix amounts to a choice of a function $`I_q\to R`$ for every row in $`I_p`$. Counting functions first on the rows and then on the entries in each row gives
```math
\bigl|\mathrm{Mat}_{I_p,I_q}(R)\bigr|=(|R|^{|I_q|})^{|I_p|}=|R|^{|I_q||I_p|}.
```
The two coordinate bounds for $`p`$ give $`|I_p|\le 2n_m`$ by the [size bound for grid index sets](grh_card_grid_index_le.md). The two bounds for $`q`$ give $`|I_q|\le 2n_m`$ by the same lemma. Multiplication is monotone in both factors on $`\mathbb N`$, so $`|I_q||I_p|\le (2n_m)^2`$. A natural-number power with base at least one is nondecreasing in its exponent, since increasing the exponent multiplies the value by a power of the base, which is at least one. The resulting upper bound is $`|R|^{(2n_m)^2}`$, the defining value of the [edge-matrix count](../definitions/grh_tuple_bound.md) $`N_\vartheta`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L149-L152)

```lean
lemma card_matrix_le_tupleBound {p q} (h : p.2 ≤ (D.m, D.m)) (h' : q.2 ≤ (D.m, D.m)) :
    card (Matrix (D.NodeIndex p) (D.NodeIndex q) (gridModulus ϑ).ResRing) ≤ tupleBound ϑ := by
  erw [card_fun, card_fun, ← pow_mul, tupleBound, sq]
  gcongr <;> apply_rules [Fintype.card_pos, card_gridIndex_le]
```
