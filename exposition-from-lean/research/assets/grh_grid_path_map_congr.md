---
type: lemma
title: "Agreement on the edges of a grid path gives equal path maps"
status: draft
source:
  kind: note
depends_on: [grh_leg_descents_congr]
uses_definitions: [grh_grid_path, grh_grid_path_map, grh_grid_modulus, grh_grid_form, grh_node_index, grh_leg_edges, grh_leg_descents, grh_lift_move]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridPathMap_congr"
  module: "New.Exchange.GridMove"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridMove.lean"
  lines: "137-138"
  statement_hash: "b17ede481ca9"
  proof_hash: "836b31112d38"
---

## Statement

Let $`P`$ be a parameter record, let $`D`$ be admissible data for $`P`$, and let $`\vartheta`$ be an $`m`$-fold twist for $`D`$, where $`m`$ is the number of theta lifts of $`D`$. Write $`R=\mathcal O_E/\mathfrak m_\vartheta`$, where $`E`$ is the CM field of $`D`$ and $`\mathfrak m_\vartheta`$ is the ideal of the [grid modulus](../definitions/grh_grid_modulus.md) of $`\vartheta`$, and write $`\mathcal F_z(i,j)`$ for the complex vector space of [forms at the grid node](../definitions/grh_grid_form.md) $`(z,i,j)`$. Let $`S`$ and $`S'`$ be edge tuples for $`\vartheta`$. Each assigns to every ordered pair of nodes $`(p,q)`$ a matrix over $`R`$ with rows indexed by the [basis index set](../definitions/grh_node_index.md) $`I_q`$ and columns indexed by $`I_p`$.

For any Boolean $`z`$ and any $`a,b'\in\mathbb N`$, the [edge set of the grid path](../definitions/grh_grid_path.md) is

```math
\mathsf E_{z,a,b'}=\{((z,0,j),(z,0,j+1)): b'\le j< m\}\;\cup\;\{((z,i,b'),(z,i+1,b')):0\le i< a\}.
```

If $`S(e)=S'(e)`$ for every $`e\in\mathsf E_{z,a,b'}`$, then the [grid path maps](../definitions/grh_grid_path_map.md) agree:

```math
\Theta^{S}_{z,a,b'}=\Theta^{S'}_{z,a,b'}
\qquad\text{as complex-linear maps }\mathcal F_z(0,m)\longrightarrow \mathcal F_z(a,b').
```

The descent portion of each path map is the identity when $`b'=m`$ and the zero map when $`b'>m`$.

## Proof

Fix $`S,S',z,b'`$ and induct on $`a`$, with the agreement hypothesis in the induction statement. For $`a=0`$, the set of row edges is empty, so $`\mathsf E_{z,0,b'}`$ is exactly the set of [leg edges](../definitions/grh_leg_edges.md) from $`b'`$ to $`m`$. By the initial case of the definition of the grid path map, the two maps are the [composites of leg descents](../definitions/grh_leg_descents.md) $`\Theta^{S}_{z,0,b'}`$ and $`\Theta^{S'}_{z,0,b'}`$. The hypothesis gives agreement on every leg edge, so [agreement on leg edges gives equal descent maps](grh_leg_descents_congr.md), and these two descent maps are equal.

Suppose the result holds at $`a`$ and that the tuples agree on $`\mathsf E_{z,a+1,b'}`$. By the definition of the grid path, the leg edge set is unchanged and the row edges are indexed by $`0\le i< a+1`$. Thus $`\mathsf E_{z,a,b'}\subseteq\mathsf E_{z,a+1,b'}`$, and the row edge $`e_a=((z,a,b'),(z,a+1,b'))`$ belongs to $`\mathsf E_{z,a+1,b'}`$. Restricting the hypothesis to the smaller set gives equality of the path maps at $`a`$ by induction. Applying the hypothesis at $`e_a`$ also gives $`S(e_a)=S'(e_a)`$, so the two matrices give the same linear map under the [theta lift along the grid step](../definitions/grh_lift_move.md) $`\theta_{z,a,b'}`$ with the fixed grid indices and twist. The successor case of the definition of the grid path map gives

```math
\begin{aligned}
\Theta^{S}_{z,a+1,b'}
&=\theta_{z,a,b'}(S(e_a))\circ\Theta^{S}_{z,a,b'}\\
&=\theta_{z,a,b'}(S'(e_a))\circ\Theta^{S'}_{z,a,b'}\\
&=\Theta^{S'}_{z,a+1,b'}.
\end{aligned}
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridMove.lean#L137-L138)

```lean
lemma gridPathMap_congr (h : ∀ e ∈ D.gridPath z a b', S e = S' e) : gridPathMap S z a b' =
  gridPathMap S' z a b' := by induction a <;> grind [gridPath, gridPathMap, legDescents_congr]
```
