---
type: definition
title: "Level tidiness of a grid datum"
status: draft
depends_on: [grh_data_node, grh_grid_datum, grh_is_short_sum, grh_node_level, grh_tuple_action, grh_edge_char_prod, grh_grid_index, grh_edge_tuple, grh_data_n, grh_is_mu_edge, grh_edge_char, grh_char_of_tame_part, grh_grid_tame_part]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsLevelTidy"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "80-81"
  statement_hash: "98f9e39e8fa3"
  proof_hash: "dbb9ee575fc4"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D'\!:\!\mathrm{Data}(P)`$, and an $`m`$-fold twist $`\vartheta'`$ of $`D'`$, where $`m`$ is the number of theta lifts of $`D'`$. Let $`n\in\mathbb N`$ and let $`w`$ be a finite set of ordered pairs of nodes. A node is a triple $`p=(z,i,j)`$ with $`z`$ Boolean and $`i,j\in\mathbb N`$. Write $`I_p=I_z(i,j)`$ for its basis [index set](grh_grid_index.md). Let $`E`$ be the CM field of $`D'`$, let $`M`$ be the product of the chosen prime ideals above the primes $`g_0,g_1`$ specified by $`D'`$, let $`\mathfrak b=M^{b_1}`$ with $`b_1`$ the thick-place base weight of $`D'`$, and let $`Q`$ be the product of the prime ideals in the tame part of $`\vartheta'`$. The grid residue ring is $`R=\mathcal O_E/(\mathfrak b Q)`$.

An edge tuple $`S`$ assigns to each ordered pair $`e=(p,q)`$ a matrix $`S_e\in\mathrm{Mat}_{I_q\times I_p}(R)`$, with rows indexed by the target $`q`$ and columns by the source $`p`$. Write $`\mathcal S_{\vartheta'}`$ for the set of all such [edge tuples](grh_edge_tuple.md). A [grid datum](grh_grid_datum.md) $`\Lambda\in(\mathbb C^{\mathcal S_{\vartheta'}})^{*}`$ is a complex-linear functional on the space of all functions $`f\colon\mathcal S_{\vartheta'}\to\mathbb C`$.

We say that $`\Lambda`$ is level-tidy of order $`n`$ on $`w`$ if both of the following conditions hold.

1. There exist a type $`X`$, a finite subset $`W\subseteq X`$, and functions $`c\colon X\to\mathbb C`$ and $`S\colon X\to\mathcal S_{\vartheta'}`$ such that $`|W|\le B^n`$, where $`B=|R|^{(2n_m)^2}`$ and $`n_m`$ is the [rank](grh_data_n.md) of $`D'`$ at stage $`m`$. For every $`x\in X`$ with $`c(x)\ne0`$, the coefficient $`c(x)`$ is a root of unity and, for every $`e=(p,q)\in w`$ that is a $`\mu`$-edge [↗](grh_is_mu_edge.md), the matrix $`S(x)_e`$ has a left inverse over $`R`$. For every $`f\colon\mathcal S_{\vartheta'}\to\mathbb C`$,

   $`\displaystyle \Lambda(f)=\sum_{x\in W}c(x)f(S(x)).`$

2. For every family $`g=(g_p)_p`$ with $`g_p\in\mathrm{GL}_{I_p}(R)`$, assume that $`g_{(z,0,i)}`$ belongs to the [level subgroup](grh_node_level.md) $`\bar K_{\vartheta',(z,0,i)}`$ for every Boolean $`z`$ and every $`i\in\mathbb N`$ with $`i\le m`$. These subgroups are trivial for $`z=\mathrm{false}`$ and are the kernels of entrywise reduction to $`\mathrm{GL}_{I_{(z,0,i)}}(\mathcal O_E/\mathfrak b)`$ for $`z=\mathrm{true}`$. Under this assumption, for every $`f\colon\mathcal S_{\vartheta'}\to\mathbb C`$,

   $`\displaystyle \Lambda(f\circ T_g)= \left(\prod_{e=(p,q)\in w}\chi_e^\times\!\left(\frac{\det g_q}{\det g_p}\right)\right)\Lambda(f), \qquad (T_gS)_{(p,q)}=g_q^{-1}S_{(p,q)}g_p.`$

   Here $`T_gS=g\cdot S`$ is the [change of basis](grh_tuple_action.md) on tuples, the product is the [product of edge characters](grh_edge_char_prod.md) $`\chi_w(g)`$, $`\chi_e^\times`$ is the unit-group homomorphism associated to the [edge character](grh_edge_char.md) $`\chi_e`$, and the determinant quotient is taken in $`R^\times`$. For $`p=(z,i,j)`$ and $`q=(z',i',j')`$, the character $`\chi_e`$ is obtained by applying the grid modulus's [character attached to the tame part](grh_char_of_tame_part.md) to the [tame residue-field characters](grh_grid_tame_part.md) $`\psi^{c}_{\vartheta',k}`$, where $`c`$ is true exactly when $`(p,q)`$ is a $`\mu`$-edge, and $`k=j`$ if $`i=i'`$ and $`k=i`$ otherwise.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L80-L81)

```lean
/-- Λ is a short sum (`Data.IsShortSum`), and each family g lying in the levels at the nodes (0,
i), i ≤ m, of both grids multiplies Λ by `Data.edgeCharProd` g w. -/
def IsLevelTidy (w : Finset (Node × Node)) (Λ : GridDatum ϑ') := IsShortSum n w Λ ∧ ∀ g, (∀ z, ∀ i ≤
  D'.m, g (z, 0, i) ∈ nodeLevel ..) → ∀ f, Λ (f <| tupleAction g ·) = edgeCharProd g w * Λ f
```
