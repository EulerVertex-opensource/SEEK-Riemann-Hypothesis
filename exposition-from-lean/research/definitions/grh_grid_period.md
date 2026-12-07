---
type: definition
title: "Stage-$`j`$ Grid Period of a Twist and Two Automorphic Forms"
status: draft
depends_on: [grh_grid_datum, grh_diagonal_period_form, grh_grid_path_map, grh_level_index, grh_grid_form, grh_grid_space, grh_grid_kernel, grh_grid_param, grh_grid_modulus, grh_data_twist, grh_grid_signs, grh_node_level, grh_descent_move, grh_lift_move, grh_space_quot_measure, grh_flip_scalar, grh_grid_diag_equiv]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPeriod"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "125-127"
  statement_hash: "7d6a58601ab6"
  proof_hash: "07a5688bc1ad"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and a stage $`j\in\mathbb N`$. Write $`E`$ for the CM field of $`D`$ and $`m`$ for its number of theta lifts. For $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`a,b\in\mathbb N`$, let $`\mathcal F_z(a,b)`$ be the complex vector space of [forms at the grid node](grh_grid_form.md) $`(z,a,b)`$. Its elements are bounded automorphic forms on the offset-zero [space](grh_grid_space.md) $`V_z(a,b)`$ at that node, fixed by archimedean convolution with the [kernel](grh_grid_kernel.md) $`e^-_z(a,b)`$ whenever that kernel is integrable. This kernel uses the negative of the [doubled parameter](grh_grid_param.md) $`l^{0}_{z,a,b}`$.

For each $`m`$-fold twist $`\vartheta`$ of $`D`$, let $`\mathcal S_\vartheta`$ be the set of edge tuples. Such a tuple $`S`$ assigns to every ordered pair of nodes $`(p,p')`$ a matrix $`S(p,p')`$ over $`\mathcal O_E/\mathfrak m_\vartheta`$, where $`\mathfrak m_\vartheta`$ is the ideal of the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$. Its rows are indexed by the basis indices of $`p'`$ and its columns by those of $`p`$. The nodes are all triples in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. An $`m`$-fold twist is a [twist](grh_data_twist.md) $`\vartheta\in\mathrm{Twist}`$ whose tame characters $`\psi_w`$ satisfy $`\psi_w^n\ne 1`$ for every natural number $`1\le n\le m`$ and every $`w\in Q`$ of the twist.

Take a family $`\Lambda=(\Lambda_\vartheta)_\vartheta`$, with $`\Lambda_\vartheta\in(\mathbb C^{\mathcal S_\vartheta})^{*}`$ a [complex-linear functional](grh_grid_datum.md) on the functions $`\mathcal S_\vartheta\to\mathbb C`$ for every $`m`$-fold twist $`\vartheta`$. Take $`y=(\vartheta,(\Xi,\phi))`$, where $`\vartheta`$ is an $`m`$-fold twist, $`\Xi\in\mathcal F_{\mathrm{false}}(0,m)`$, and $`\phi\in\mathcal F_{\mathrm{true}}(0,m)`$. Assume $`j\le m`$, and let $`g\in G_\infty(E,\epsilon^{0}_{\mathrm{true},j,j})`$, where $`\epsilon^{0}_{\mathrm{true},j,j}`$ are the [signs](grh_grid_signs.md) at $`(\mathrm{true},j,j)`$. We write $`\mathscr P_j(\Lambda;y,g)`$ for the grid period, the complex number

```math
\mathscr P_j(\Lambda;y,g)=\Lambda_\vartheta\!\left(S\longmapsto \bigl\langle\Theta^{S}_{\mathrm{false},j,j}(N\Xi),\Theta^{S}_{\mathrm{true},j,j}(\phi)\bigr\rangle^{\mathrm{diag}}_{j,g}\right).
```

Here $`G_\infty(E,s)`$ is the product over the infinite places of $`E`$ of the complex unitary group for $`\mathrm{diag}(s)`$. The scalar $`N=[\mathrm{GL}_{I_p}(R_\vartheta):\bar K_{\vartheta,p}]`$ with $`p=(\mathrm{false},0,m)`$ and $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$ is the [index](grh_level_index.md) of the [node level](grh_node_level.md) $`\bar K_{\vartheta,p}`$ in the general linear group over $`\mathcal O_E/\mathfrak m_\vartheta`$, viewed in $`\mathbb C`$. The level subgroup at this node is trivial. The [grid path map](grh_grid_path_map.md) $`\Theta^{S}_{z,j,j}`$ first composes the [theta descents](grh_descent_move.md) $`\theta^*_{z,0,b}`$ along $`(z,0,m),\ldots,(z,0,j)`$, then the $`j`$ [theta lifts](grh_lift_move.md) $`\theta_{z,a,j}`$ along $`(z,0,j),\ldots,(z,j,j)`$, using the matrix assigned by $`S`$ to each ordered edge. At $`j=m`$ the descent is the identity. At $`j=0`$ the lift composition is empty.

The complex-bilinear [diagonal period pairing](grh_diagonal_period_form.md) $`\langle\cdot,\cdot\rangle^{\mathrm{diag}}_{j,g}`$ on $`\mathcal F_{\mathrm{false}}(j,j)\times\mathcal F_{\mathrm{true}}(j,j)`$ is

```math
\langle f,F\rangle^{\mathrm{diag}}_{j,g}=\int_{[U(V_{j,j})]} f(x)\,F\!\left(\iota_j(x)(g,1)\right)\,d\mu_{V_{j,j}}(x).
```

The measure $`\mu_{V_{j,j}}`$ is the [cutoff-weighted measure](grh_space_quot_measure.md) for the offset-zero false-grid space $`V_{j,j}=V_{\mathrm{false}}(j,j)`$. The map $`\iota_j`$ forms the block diagonal sum of $`x`$ with the rank-one adelic element having archimedean component $`1`$ and finite component $`\mathsf f_{\mathfrak m_\vartheta}^j`$, where $`\mathsf f_{\mathfrak m_\vartheta}`$ is the [flip scalar](grh_flip_scalar.md) of the grid modulus of $`\vartheta`$. It then relabels the indices by the [diagonal bijection](grh_grid_diag_equiv.md) $`\sigma^{\mathrm{diag}}_j`$ to land in the true-grid group. The pairing uses unit weight and right translation by the adelic element $`(g,1)`$ with finite component $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L125-L127)

```lean
/-- The stage j period of y = (ϑ, Ξ, φ): Λ(ϑ) of S ↦ `Data.diagonalPeriodForm` of NΞ and φ,
descended to (0, j), lifted to (j, j) with data S; N = `Data.levelIndex` at Y_m. -/
@[simp] def gridPeriod (Λ : ∀ ϑ, D.GridDatum ϑ) (y : _ × _ × _) h g := Λ y.1 fun S ↦
  diagonalPeriodForm y.1 h g
  (gridPathMap S _ j j (levelIndex y.1 false 0 D.m • y.2.1)) (gridPathMap S _ j j y.2.2)
```
