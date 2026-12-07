---
type: definition
title: "The grid path map on forms"
status: draft
depends_on: [grh_grid_form, grh_leg_descents, grh_lift_move, grh_row_edge, grh_m_fold_twist, grh_node_index, grh_grid_modulus, grh_grid_kernel, grh_grid_param, grh_descent_move]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPathMap"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "113-114"
  statement_hash: "fd13bd45a84c"
  proof_hash: "477ce1c03568"
uses_definitions: []
---

## Statement

Fix parameters $`P`$, admissible data $`D\in\mathrm{Data}(P)`$, and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}(D)`$, where $`m`$ is the number of theta lifts of $`D`$. Write $`I(p)=I_p`$ for the [basis index set](grh_node_index.md) of a node $`p\in\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$. Let $`R_\vartheta=\mathcal O_E/\mathfrak m_\vartheta`$ be the residue ring of the [grid modulus](grh_grid_modulus.md) $`\mathfrak m_\vartheta`$, where $`E`$ is the CM field of $`D`$. Take an edge tuple $`S`$ that assigns to each ordered pair of nodes $`(p,q)`$ a matrix $`S(p,q)`$ over $`R_\vartheta`$ with rows indexed by $`I(q)`$ and columns indexed by $`I(p)`$.

For a Boolean $`z`$, write $`F_{i,j}=\mathcal F_z(i,j)`$ for the complex vector space of [forms](grh_grid_form.md) on the unitary group of the node $`(z,i,j)`$ at offset zero. Its type is given by $`e^-_z(i,j)`$, the member of the [pair of archimedean kernels](grh_grid_kernel.md) for the negative of the [doubled parameter](grh_grid_param.md) $`l^{0}_{z,i,j}`$ with the node's signs.

For $`j,i,b\in\mathbb N`$, use the following edge maps, the [theta descent](grh_descent_move.md) $`\theta^*_{z,0,j}`$ and the [theta lift](grh_lift_move.md) $`\theta_{z,i,b}`$ along a grid edge, each with finite datum equal to the indicator of its displayed residue matrix.

```math
\begin{aligned}
B_j&=\theta^*_{z,0,j}\bigl(S((z,0,j),(z,0,j+1))\bigr)\colon F_{0,j+1}\to F_{0,j},\\
L_{i,b}&=\theta_{z,i,b}\bigl(S((z,i,b),(z,i+1,b))\bigr)\colon F_{i,b}\to F_{i+1,b}.
\end{aligned}
```

The descent uses the matrix on the ordered edge from $`(z,0,j)`$ to $`(z,0,j+1)`$ and carries forms from $`(z,0,j+1)`$ to $`(z,0,j)`$. Define the descent composite $`C_b\colon F_{0,m}\to F_{0,b}`$ by

```math
C_b=\begin{cases}
B_b\circ C_{b+1},&b< m,\\
\mathrm{id}_{F_{0,m}},&b=m,\\
0,&b>m.
\end{cases}
```

For every $`a,b\in\mathbb N`$, we write $`\Theta^{S}_{z,a,b}\colon F_{0,m}\to F_{a,b}`$ for the grid path map, abbreviated $`T_{a,b}=\Theta^{S}_{z,a,b}`$, the complex-linear map defined by

```math
T_{0,b}=C_b,\qquad T_{i+1,b}=L_{i,b}\circ T_{i,b}\quad(i\in\mathbb N).
```

Thus the map descends to $`(z,0,b)`$ before applying the $`a`$ lifts in increasing first coordinate. At $`b=m`$ the descent is the identity, and at $`b>m`$ the entire path map is the zero map for every $`a`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L113-L114)

```lean
/-- The map on forms from node (0, m) to node (a, b) of grid z: descend to (0, b), then lift a
times, using the matrices S puts on the edges. -/
def gridPathMap : ∀ a b, D.GridForm z 0 D.m →ₗ[ℂ] D.GridForm z a b
  | 0, _ => legDescents S .. | _ + 1, _ => liftMove (S (rowEdge ..)) ∘ₗ gridPathMap ..
```
