---
type: lemma
title: "Agreement on leg edges gives equal descent maps"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_leg_edges, grh_leg_descents, grh_grid_modulus, grh_node_index, grh_grid_form, grh_grid_space, grh_grid_kernel, grh_descent_move]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.legDescents_congr"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "134-135"
  statement_hash: "85265b33045d"
  proof_hash: "445959937602"
---

## Statement

Fix parameters $`P`$, admissible data $`D`$ for $`P`$, and an $`m`$-fold twist $`\vartheta`$ of $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Write $`R=\mathcal O_E/\mathfrak m_\vartheta`$, where $`E`$ is the CM field of $`D`$ and $`\mathfrak m_\vartheta`$ is the ideal of the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta`$. Let $`S`$ and $`S'`$ be edge tuples for $`\vartheta`$. Thus each assigns to every ordered pair $`(p,q)`$ of nodes in $`\{\mathrm{false},\mathrm{true}\}\times\mathbb N\times\mathbb N`$ an $`R`$-valued matrix with rows indexed by the [basis index set](../definitions/grh_node_index.md) $`I_q`$ and columns indexed by $`I_p`$.

For any $`z\in\{\mathrm{false},\mathrm{true}\}`$ and $`b\in\mathbb N`$, suppose that $`S(e)=S'(e)`$ for every edge $`e=((z,0,i),(z,0,i+1))`$ with $`b\le i< m`$. Then the [composites of leg descents](../definitions/grh_leg_descents.md) agree, $`\Theta^{S}_{z,0,b}=\Theta^{S'}_{z,0,b}`$, as complex-linear maps from $`\mathcal F_z(0,m)`$ to $`\mathcal F_z(0,b)`$, where $`\mathcal F_z(0,j)`$ is the [space of forms](../definitions/grh_grid_form.md) on the [Hermitian space at the grid node](../definitions/grh_grid_space.md) $`V^{(0)}_z(0,j)`$ of type $`e^-_z(0,j)`$, a member of the [pair of archimedean kernels](../definitions/grh_grid_kernel.md) at that node. The map is the identity at $`b=m`$ and the zero map at $`b>m`$. In both cases there are no edges in the hypothesis.

## Proof

Fix $`P,D,\vartheta,S,S'`$ and $`z`$. Write $`e_i=((z,0,i),(z,0,i+1))`$ and $`L_T(j)=\Theta^{T}_{z,0,j}`$ for $`T=S,S'`$. Prove the implication for all $`b`$ by strong induction on $`\max(m-b,0)`$.

If $`b\ge m`$, the nonrecursive case of the definition of $`\Theta^{T}_{z,0,b}`$ evaluates at $`b`$ the family of linear maps with fixed source $`\mathcal F_z(0,m)`$ and target $`\mathcal F_z(0,j)`$ at coordinate $`j`$ that is the identity at coordinate $`m`$ and the zero map at every other coordinate. This case is independent of $`T`$, so $`L_S(b)=L_{S'}(b)`$.

Now suppose $`b< m`$ and assume the stated edge agreement. Since $`b\le b< m`$, the edge $`e_b`$ belongs to the set $`\mathsf E_{z,0,b}`$ of [leg edges](../definitions/grh_leg_edges.md), so $`S(e_b)=S'(e_b)`$. For every $`i`$ with $`b+1\le i< m`$, we also have $`b\le i< m`$. Hence the agreement hypothesis holds at $`b+1`$. Since $`\max(m-(b+1),0)=m-b-1< m-b`$, the induction hypothesis gives $`L_S(b+1)=L_{S'}(b+1)`$. By the recursive case of the definition, for each $`T`$ we have
```math
L_T(b)=\theta^*_{z,0,b}\bigl(T(e_b)\bigr)\circ L_T(b+1).
```
Here the [theta descent along the grid edge](../definitions/grh_descent_move.md) $`\theta^*_{z,0,b}`$ sends the form space at $`(z,0,b+1)`$ to the form space at $`(z,0,b)`$ with the matrix at $`e_b`$ as its input. The equality of those input matrices gives equality of the two descent maps. Composing with the equal maps at $`b+1`$ gives $`L_S(b)=L_{S'}(b)`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L134-L135)

```lean
lemma legDescents_congr (h : ∀ e ∈ D.legEdges z b, S e = S' e) : legDescents S z b =
  legDescents S' z b := by fun_induction legDescents S z b <;> grind [legEdges, legDescents]
```
