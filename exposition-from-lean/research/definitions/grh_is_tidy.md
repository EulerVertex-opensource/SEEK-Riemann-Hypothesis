---
type: definition
title: "Tidy grid data of order n"
status: draft
depends_on: [grh_data_2, grh_m_fold_twist, grh_data_node, grh_grid_datum, grh_is_admissible_family, grh_tuple_action, grh_edge_char_prod, grh_is_short_sum, grh_node_index, grh_grid_modulus, grh_edge_tuple, grh_edge_char, grh_node_level, grh_grid_diag_equiv, grh_tuple_bound, grh_data_n, grh_is_mu_edge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsTidy"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "73-76"
  statement_hash: "e7db116a557b"
  proof_hash: "f35feadcd207"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ an admissible data record for $`P`$, and $`\vartheta`$ an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Put $`N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, and write $`I_p`$ for the [basis index set](grh_node_index.md) of node $`p\in N`$. Let $`E`$ be the CM field of $`D`$ and $`R=\mathcal O_E/\mathfrak m_\vartheta`$, where $`\mathfrak m_\vartheta`$ is the ideal of the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$. An edge tuple $`S`$ assigns to every ordered pair $`(p,q)\in N\times N`$ a matrix $`S_{p,q}`$ over $`R`$ with rows indexed by $`I_q`$ and columns indexed by $`I_p`$. Write $`\mathcal S_\vartheta`$ for the set of all such [edge tuples](grh_edge_tuple.md).

For $`n\in\mathbb N`$, a finite subset $`w\subseteq N\times N`$, and a complex-linear functional $`\Lambda\in(\mathbb C^{\mathcal S_\vartheta})^{*}`$ on the space of all functions $`\mathcal S_\vartheta\to\mathbb C`$ (a [grid datum](grh_grid_datum.md)), we say that $`\Lambda`$ is tidy of order $`n`$ on $`w`$ if the following two conditions hold.

1. Equivariance. For every family $`g=(g_p)_{p\in N}`$ with $`g_p\in\mathrm{GL}_{I_p}(R)`$, if $`g`$ is [admissible](grh_is_admissible_family.md), then for every $`f\colon\mathcal S_\vartheta\to\mathbb C`$,

   $`\displaystyle \Lambda(f\circ T_g)=\left(\prod_{e=(p,q)\in w}\chi_e\!\left(\det(g_q)\det(g_p)^{-1}\right)\right)\Lambda(f), \qquad (T_g(S))_{p,q}=g_q^{-1}S_{p,q}g_p.`$

   Here $`T_g(S)=g\cdot S`$ is the [change of basis](grh_tuple_action.md) on tuples, the product is the [product of edge characters](grh_edge_char_prod.md) $`\chi_w(g)`$, and $`\chi_e`$ is the [edge character](grh_edge_char.md) of $`e`$ for $`\vartheta`$, restricted to $`R^\times`$. Admissibility requires $`g_{(z,0,m)}`$ to belong to the [node level](grh_node_level.md) $`\bar K_{\vartheta,(z,0,m)}`$ for each Boolean $`z`$. This level is the trivial subgroup for $`z=\mathrm{false}`$ and the kernel of reduction modulo the grid ideal factor $`\mathfrak b`$ for $`z=\mathrm{true}`$. It also requires, for every $`a\in\mathbb N`$, that $`g_{(\mathrm{true},a,a)}`$ be the block diagonal extension of $`g_{(\mathrm{false},a,a)}`$ by a one-dimensional identity, with indices transported by the [diagonal bijection](grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_a`$.

2. Short sum: $`\Lambda`$ is a [short sum](grh_is_short_sum.md) of order $`n`$ on $`w`$. There exist an index type $`X`$, a finite subset $`W\subseteq X`$, a coefficient map $`c\colon X\to\mathbb C`$, and a tuple map $`s\colon X\to\mathcal S_\vartheta`$, with $`|W|\le B^n`$, where $`B=N_\vartheta=|R|^{(2n_m)^2}`$ is the [cardinality bound](grh_tuple_bound.md), with $`n_m`$ the [rank](grh_data_n.md) of $`D`$ at stage $`m`$. For every $`x\in X`$ with $`c(x)\ne0`$, the coefficient $`c(x)`$ is a root of unity and, for every $`(p,q)\in w`$ that is a $`\mu`$-edge [↗](grh_is_mu_edge.md), the matrix $`s(x)_{p,q}`$ has a left inverse over $`R`$. For every $`f\colon\mathcal S_\vartheta\to\mathbb C`$,

   $`\displaystyle \Lambda(f)=\sum_{x\in W}c(x)f(s(x)).`$

The empty product is $`1`$ and the empty sum is $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L73-L76)

```lean
/-- Tidy data of order n for the edges w: admissible families g (`Data.IsAdmissibleFamily`) multiply
Λ by `Data.edgeCharProd` g w, and Λ is a short sum (`Data.IsShortSum`). -/
structure IsTidy {D : Data P} {ϑ : D.MFoldTwist} (n : ℕ) (w : Finset (Node × Node)) (Λ :
  GridDatum ϑ) where
  equivariant g : IsAdmissibleFamily g → ∀ f, Λ (f <| tupleAction g ·) = edgeCharProd g w * Λ f
  isShortSum : IsShortSum n w Λ
```
