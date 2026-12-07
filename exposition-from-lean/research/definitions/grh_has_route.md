---
type: definition
title: "A route between grid stages with a square-cost bound"
status: draft
depends_on: [grh_costs_squares, grh_is_tidy, grh_data_path, grh_grid_period, grh_data_2, grh_m_fold_twist, grh_grid_form, grh_grid_space, grh_grid_kernel, grh_edge_tuple, grh_grid_modulus, grh_grid_signs, grh_diagonal_period_form, grh_grid_path_map, grh_level_index, grh_is_admissible_family, grh_tuple_action, grh_edge_char_prod, grh_tuple_bound, grh_is_fit_family, grh_prime_padic_iso, grh_height_le]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.HasRoute"
  module: "New.Exchange.CrudeRows"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeRows.lean"
  lines: "44-47"
  statement_hash: "921cac09dd39"
  proof_hash: "f89de1672a0b"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, [admissible data](grh_data_2.md) $`D`$ for $`P`$, and natural numbers $`i,j,k`$ with $`i\le m`$ and $`j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. We define below when there is a route of cost $`k`$ from stage $`i`$ to stage $`j`$.

Write $`\mathcal T=\mathrm{Twist}^{(m)}`$ for the set of $`m`$-fold [twists](grh_m_fold_twist.md) of $`D`$ and $`\mathcal F_z(a,b)`$ for the [space of forms at the grid node](grh_grid_form.md) $`(z,a,b)`$, for $`z\in\{\mathrm{false},\mathrm{true}\}`$. Here $`\mathcal F_z(a,b)`$ is the complex space of forms on the offset-zero [grid space](grh_grid_space.md) $`V_z(a,b)`$ of type given by the [archimedean kernel](grh_grid_kernel.md) $`e^-_z(a,b)`$ at that node. The common domain of the periods and the comparison function is

```math
\mathcal Y=\mathcal T\times\bigl(\mathcal F_{\mathrm{false}}(0,m)\times \mathcal F_{\mathrm{true}}(0,m)\bigr).
```

For $`\vartheta\in\mathcal T`$, let $`\mathcal S_\vartheta`$ be the space of [edge tuples](grh_edge_tuple.md). Such a tuple assigns to every ordered pair of nodes a matrix over the residue ring of the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_\vartheta`$, with rows indexed by the target node and columns by the source node. Nodes are triples in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. A grid datum at $`\vartheta`$ is a complex-linear functional on the space of all functions $`\mathcal S_\vartheta\to\mathbb C`$. For a stage $`a\le m`$, write $`\mathsf E_a`$ for the set of stage-$`a`$ [path edges](grh_data_path.md). It is the union, over both grids, of the edges $`(q,a)\to(q+1,a)`$ for $`0\le q< a`$ and $`(0,q)\to(0,q+1)`$ for $`a\le q< m`$. Write

```math
G_a=G_\infty\bigl(E,\epsilon^{0}_{\mathrm{true},a,a}\bigr)
```

for the product, over the infinite places of the CM field $`E`$ of $`D`$, of the complex unitary groups of the diagonal matrix of the [signs](grh_grid_signs.md) $`\epsilon^{0}_{\mathrm{true},a,a}`$ at the node $`(\mathrm{true},a,a)`$.

For a family $`A=(A_\vartheta)_{\vartheta\in\mathcal T}`$ of grid data, a stage $`a\le m`$, $`y=(\vartheta,(\Xi,\varphi))\in\mathcal Y`$, and $`g\in G_a`$, write $`\mathscr P_a(A;y,g)`$ for the stage-$`a`$ [grid period](grh_grid_period.md). It is $`A_\vartheta`$ applied to the function sending $`S\in\mathcal S_\vartheta`$ to the [diagonal period pairing](grh_diagonal_period_form.md) $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{a,g}`$ for $`\vartheta`$, evaluated on

```math
\left(
\Theta^{S}_{\mathrm{false},a,a}\bigl([\mathrm{GL}_{I_p}(R_\vartheta):\bar K_{\vartheta,p}]\,\Xi\bigr),\quad
\Theta^{S}_{\mathrm{true},a,a}(\varphi)
\right),\qquad p=(\mathrm{false},0,m).
```

Each [grid path map](grh_grid_path_map.md) $`\Theta^S_{z,a,a}`$ descends from $`(0,m)`$ to $`(0,a)`$ and then lifts to $`(a,a)`$ using the matrices in $`S`$. The [index of the node level](grh_level_index.md) at $`p`$, with $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$, is viewed as a complex scalar.

A grid datum $`A_\vartheta`$ is [tidy of order](grh_is_tidy.md) $`b\in\mathbb N`$ on an edge set $`W`$ if it satisfies both of the following conditions. First, for every [admissible](grh_is_admissible_family.md) family $`u`$ of invertible node matrices and every function $`f:\mathcal S_\vartheta\to\mathbb C`$,

```math
A_\vartheta\bigl(S\mapsto f(u\cdot S)\bigr)
=\chi_W(u)\,A_\vartheta(f).
```

Admissibility imposes membership in the node level at $`(0,m)`$ in both grids and requires the true-grid matrix at each $`(a,a)`$ to be the prescribed extension by an identity block of the false-grid matrix. On an edge $`e`$, the [action on edge tuples](grh_tuple_action.md) sends $`S_e`$ to $`u_{\mathrm{target}(e)}^{-1}S_eu_{\mathrm{source}(e)}`$. The multiplier $`\chi_W(u)`$ is the [product of edge characters](grh_edge_char_prod.md) over $`e\in W`$ evaluated at $`\det(u_{\mathrm{target}(e)})/\det(u_{\mathrm{source}(e)})`$. Second, there exist an index set $`X`$, a finite subset $`J\subseteq X`$, and functions $`c:X\to\mathbb C`$ and $`s:X\to\mathcal S_\vartheta`$ such that $`|J|\le N_\vartheta^{\,b}`$, where $`N_\vartheta`$ is the [cardinality bound for matrices on a grid edge](grh_tuple_bound.md). For every $`v\in X`$ with $`c(v)\ne0`$, the coefficient $`c(v)`$ is a root of unity and $`s(v)`$ has left-invertible matrices on the $`\mu`$-edges in $`W`$. For every $`f`$,

```math
A_\vartheta(f)=\sum_{v\in J}c(v)f(s(v)).
```

There is a route of cost $`k`$ from stage $`i`$ to stage $`j`$ exactly when there exists a function $`d:\mathcal T\to\mathbb C^\times`$ that [costs](grh_costs_squares.md) $`k`$ squares and satisfies the following transfer condition. The square-cost condition means that for every family $`\theta:\mathcal I\to\mathcal T`$ that is a [fit family](grh_is_fit_family.md), where $`\mathcal I`$ is the set of [prime-indexed isomorphisms](grh_prime_padic_iso.md) of $`\mathbb C`$ with the algebraic closures of the $`p`$-adic fields, the real-valued family indexed by $`\iota\in\mathcal I`$ given by

```math
\left(\left\|\frac{d(\theta(\iota))}{d(1)}\right\|^2\right)^{-1}
```

is viewed in $`\mathbb C`$ and satisfies the [height bound](grh_height_le.md) with bound $`k(2t\,x^{999})`$, where $`1`$ is the distinguished twist, $`t=5r`$ with $`r`$ the row rank of $`D`$, and $`x`$ is the real scale of $`D`$, the exponential of its stored logarithm $`\log x`$. An index $`\iota`$ is a pair $`(\ell,\iota_\ell)`$ consisting of a prime $`\ell`$ and a field isomorphism $`\iota_\ell:\mathbb C\simeq\overline{\mathbb Q}_\ell`$. For a family $`v`$, the height bound with bound $`B`$ means there exist $`H\in\mathbb C^\times`$, $`\alpha\in\mathbb R`$, and $`e:\mathbb N\to\mathbb R`$ such that $`|\sigma(H)|\le\exp(\alpha)`$ for every field automorphism $`\sigma`$ of $`\mathbb C`$, $`|\iota_\ell(Hv(\iota))|\le\exp(e(\ell))`$ for every index $`\iota`$, and $`\alpha+\sum_{\ell< M,\ \ell\ \mathrm{prime}}e(\ell)\le B`$ for all sufficiently large natural numbers $`M`$.

The transfer condition is that for every $`n\in\mathbb N`$ and every family $`\Lambda`$ of grid data tidy of order $`n`$ on $`\mathsf E_i`$ at every twist, there exists a family $`\Phi`$ of grid data tidy of order $`n+k`$ on $`\mathsf E_j`$ at every twist, such that for every function $`T:\mathcal Y\to\mathbb C`$ the following implication holds. If

```math
\forall g\in G_j\ \exists\beta\in\mathbb C\ \forall y\in\mathcal Y,\qquad
\mathscr P_j(\Phi;y,g)=\beta\,T(y),
```

then

```math
\forall g\in G_i\ \exists\beta\in\mathbb C\ \forall y=(\vartheta,(\Xi,\varphi))\in\mathcal Y,\qquad
\mathscr P_i(\Lambda;y,g)=\beta\,\frac{T(y)}{d(\vartheta)}.
```

The scalar in each assertion may depend on its archimedean point and may be zero. The denominator is the nonzero complex number underlying the unit $`d(\vartheta)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeRows.lean#L44-L47)

```lean
/-- For some d(ϑ) costing k squares, tidy data of order n on path i yield tidy data of order n +
k on path j; if the new periods are constant multiples of T, the old are of T/d. -/
def Data.HasRoute {i j} (h : i ≤ D.m) (h' : j ≤ D.m) k := ∃ d : _ → ℂˣ, D.CostsSquares k (d ·) ∧ ∀ n
  Λ, (∀ ϑ, IsTidy n (D.path i) (Λ ϑ)) → ∃ Φ, (∀ ϑ, IsTidy (n + k) (D.path j) (Φ ϑ)) ∧ ∀ T : _ → ℂ,
  (∀ g, ∃ β, ∀ x, gridPeriod Φ x h' g = β * T x) → ∀ g, ∃ β, ∀ x, gridPeriod Λ x h g =
  β * (T x / d x.1)
```
