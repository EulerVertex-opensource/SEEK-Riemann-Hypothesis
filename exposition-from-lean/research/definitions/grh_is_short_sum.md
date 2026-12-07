---
type: definition
title: "Short sums of point evaluations on grid matrix tuples"
status: draft
depends_on: [grh_data_node, grh_grid_datum, grh_tuple_bound, grh_left_inv_on_mu_edges, grh_m_fold_twist, grh_grid_modulus, grh_grid_index, grh_data_n, grh_is_mu_edge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.IsShortSum"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "62-64"
  statement_hash: "259c9e6f4a7b"
  proof_hash: "ddbe84a0e8c8"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D'\in\mathrm{Data}(P)`$ an admissible-data record, and $`\vartheta'\in\mathrm{Twist}^{(m)}(D')`$ an $`m`$-fold [twist](grh_m_fold_twist.md). Let $`E`$ be the CM field of $`D'`$ and put $`R=\mathcal O_E/\mathfrak m_{\vartheta'}`$, where $`\mathfrak m_{\vartheta'}`$ is the ideal of the [grid modulus](grh_grid_modulus.md) of $`\vartheta'`$. The node set is $`\mathcal N=\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. For $`p=(z,i,j)`$, write $`I_p=I_z(i,j)`$ for its basis [index set](grh_grid_index.md). An edge tuple $`S\in\mathcal S_{\vartheta'}`$ assigns to every ordered pair $`(p,q)\in\mathcal N\times\mathcal N`$ a matrix $`S(p,q)`$ over $`R`$ with rows indexed by $`I_q`$ and columns indexed by $`I_p`$.

For $`n\in\mathbb N`$, a finite subset $`w\subseteq\mathcal N\times\mathcal N`$, and a complex-linear functional $`\Lambda\in(\mathbb C^{\mathcal S_{\vartheta'}})^{*}`$ on the functions $`\mathcal S_{\vartheta'}\to\mathbb C`$ (a [grid datum](grh_grid_datum.md)), we say that $`\Lambda`$ is a short sum of order $`n`$ on $`w`$ if there exist an index type $`X`$, a finite subset $`W\subseteq X`$, a coefficient map $`c:X\to\mathbb C`$, and a tuple map $`S:X\to\mathcal S_{\vartheta'}`$ satisfying all of the following:

- $`|W|\le (|R|^{(2n_m)^2})^n`$, where $`m`$ is the number of lifts of $`D'`$ and $`n_m`$ is the [rank](grh_data_n.md) at that index; thus $`|R|^{(2n_m)^2}`$ is the [cardinality bound](grh_tuple_bound.md) $`N_{\vartheta'}`$.
- For every $`x\in X`$ with $`c(x)\ne 0`$, the coefficient $`c(x)`$ has finite multiplicative order, meaning $`c(x)^k=1`$ for some positive integer $`k`$. Also, for every $`(p,q)\in w`$ that is a $`\mu`$-edge [↗](grh_is_mu_edge.md), the matrix $`S(x)(p,q)`$ has a left inverse over $`R`$. For $`p=(z,i,j)`$ and $`q=(z',i',j')`$, the $`\mu`$-edge condition is $`(z=\mathrm{true})\iff(i\ne i')`$. Having a left inverse means there is a matrix $`L`$ over $`R`$ with rows indexed by $`I_p`$ and columns indexed by $`I_q`$ such that $`L S(x)(p,q)=\mathrm{Id}_{I_p}`$. This condition on the coefficient and tuple applies to every $`x\in X`$ with nonzero coefficient, including indices outside $`W`$.
- For every function $`f:\mathcal S_{\vartheta'}\to\mathbb C`$,

  $`\displaystyle \Lambda(f)=\sum_{x\in W}c(x)f(S(x)).`$


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L62-L64)

```lean
/-- Λ is a combination of at most `Data.tupleBound`^n point evaluations, each non-zero coefficient a
root of unity at a tuple with left invertible matrices on the μ-edges in w. -/
def IsShortSum (w : Finset (Node × Node)) (Λ : GridDatum ϑ') := ∃ X : Type, ∃ W,
  ∃ (c : X → ℂ) (s : X → _), #W ≤ tupleBound ϑ' ^ n ∧
  (∀ x, c x ≠ 0 → IsOfFinOrder (c x) ∧ LeftInvOnMuEdges (s x) w) ∧ ∀ f, Λ f = ∑ x ∈ W, c x * f (s x)
```
