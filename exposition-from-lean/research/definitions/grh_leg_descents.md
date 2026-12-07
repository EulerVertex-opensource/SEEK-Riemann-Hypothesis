---
type: definition
title: "Composite of vertical descents along a grid leg"
status: draft
depends_on: [grh_grid_form, grh_descent_move, grh_vertical_edge, grh_grid_modulus, grh_grid_kernel, grh_grid_char, grh_grid_harmonic]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.legDescents"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "104-106"
  statement_hash: "9c6a3bc69ba5"
  proof_hash: "913e1cc2ddf2"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record, $`D`$ admissible data for $`P`$, and $`\vartheta`$ an $`m`$-fold twist of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Let $`S`$ be an edge tuple for $`\vartheta`$, let $`z\in\{\mathrm{false},\mathrm{true}\}`$, and let $`b\in\mathbb N`$. Let $`E`$ be the CM field of $`D`$, let $`\mathfrak m_\vartheta`$ be the [grid modulus](grh_grid_modulus.md) of $`\vartheta`$, and set $`R=\mathcal O_E/\mathfrak m_\vartheta`$. For every ordered pair of nodes $`(p,q)`$ in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$, the tuple $`S`$ supplies a matrix over $`R`$ with rows indexed by the basis of $`q`$ and columns indexed by the basis of $`p`$.

For $`j\in\mathbb N`$, write $`F_j=\mathcal F_z(0,j)`$ for the complex vector space of [forms](grh_grid_form.md) on the unitary group at node $`(0,j)`$ of grid $`z`$, of the type given by the [kernel](grh_grid_kernel.md) $`e^-_z(0,j)`$. This is the kernel for the negative of the doubled grid parameter at offset zero. Set $`A_j=S((z,0,j),(z,0,j+1))`$, and let $`\delta_j=\theta^*_{z,0,j}(A_j):F_{j+1}\to F_j`$ be the [theta descent along the grid edge](grh_descent_move.md) with residue matrix $`A_j`$. This is the theta descent with finite datum equal to $`1`$ at $`A_j`$ and $`0`$ at every other residue matrix, using the [grid character](grh_grid_char.md) family $`\mu^{\neg z}_{\vartheta,j,n}`$ (over index sets $`n`$) and the [grid harmonic polynomial](grh_grid_harmonic.md) $`P^{\mathrm{grid}}_{0,\mathrm{false},\neg z,j}\bigl((z,0,j),(z,0,j+1)\bigr)`$.

We write $`\Theta^{S}_{z,0,b}`$ for the composite of vertical descents along the leg, the complex-linear map $`L_b=\Theta^{S}_{z,0,b}:F_m\to F_b`$ defined by

```math
L_b=\begin{cases}
\delta_b\circ L_{b+1}, & b< m,\\
\mathrm{id}_{F_m}, & b=m,\\
0_{F_m\to F_b}, & b>m.
\end{cases}
```

For $`b< m`$, the recursion applies the descents in the order $`\delta_{m-1},\delta_{m-2},\ldots,\delta_b`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L104-L106)

```lean
/-- The composite of the descents `Data.descentMove` from node (0, m) to node (0, b) of grid z, each
with the matrix that S puts on its edge; zero for b > m. -/
def legDescents b : D.GridForm z 0 D.m →ₗ[ℂ] D.GridForm z 0 b := if b < D.m then descentMove (S
  (verticalEdge ..)) ∘ₗ legDescents _ else
  Pi.single (M := (D.GridForm .. →ₗ[ℂ] D.GridForm z 0 ·)) _ .id b
```
