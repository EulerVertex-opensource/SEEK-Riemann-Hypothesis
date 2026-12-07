---
type: definition
title: "Signs at a grid node"
status: draft
depends_on: [grh_grid_index, grh_grid_block_equiv, grh_entry_sign, grh_data_k, grh_data_2, grh_row_index, grh_equiv_sum, grh_grid_number]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSigns"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "37-38"
  statement_hash: "376b7b973468"
  proof_hash: "9ecb3bbb052f"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and $`D`$ [admissible data](grh_data_2.md) for $`P`$. Fix a Boolean $`z`$ and natural numbers $`o,i,j`$, where $`o`$ is the offset and $`(i,j)`$ is the grid node. Put $`\delta=0`$ for $`z`$ false and $`\delta=1`$ for $`z`$ true, let $`r`$ be the row rank of $`D`$, $`t=5r`$, $`k=\max(r+1-m,0)`$ the [column rank](grh_data_k.md), where $`m`$ is the number of theta lifts, and $`q=\max(t-\delta,0)`$. Write $`\mathrm{Fin}(n)=\{0,\dots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$.

The domain, the [index set](grh_grid_index.md) $`I_z(i,j)`$, is formed from the [row index set](grh_row_index.md) $`I_Y`$ by adjoining $`\delta`$ singleton blocks, then $`i`$ copies of $`\mathrm{Fin}(t+\delta)`$, then $`j`$ copies of $`\mathrm{Fin}(q)`$, using disjoint union at each step. Let $`\beta_{z,i,j}`$ be the [block numbering](grh_grid_block_equiv.md) at this node, the chosen bijection to

```math
\bigl(\mathrm{Fin}(r+\delta)\sqcup(\mathrm{Fin}(i)\times\mathrm{Fin}(t+\delta))\bigr)\sqcup(\mathrm{Fin}(j)\times\mathrm{Fin}(q)).
```

This bijection is obtained by applying the [chosen bijection for iterated disjoint unions](grh_equiv_sum.md) first for the $`i`$ blocks and then for the $`j`$ blocks, starting from the [grid numbering](grh_grid_number.md) $`\beta_z`$. The starting bijection uses the basis numbering on $`I_Y`$ and gives the extra singleton index the number $`r`$ when $`z`$ is true.

We write $`\epsilon^{o}_{z,i,j}`$ for the function that assigns to each $`x\in I_z(i,j)`$ a unit of $`\mathbb Z`$, so its values are $`\pm1`$. With $`\mathrm{inl}`$ and $`\mathrm{inr}`$ denoting the left and right injections at the indicated level of the disjoint union, its defining formula is

```math
\epsilon^{o}_{z,i,j}(x)=
\begin{cases}
(-1)^{o+a+\min\{\max(a-o,0),j\}}, & \beta_{z,i,j}(x)=\mathrm{inl}(\mathrm{inl}(b)),\quad a=\max(b+1-k,0),\\
1, & \beta_{z,i,j}(x)=\mathrm{inl}(\mathrm{inr}(u)),\\
1, & \beta_{z,i,j}(x)=\mathrm{inr}(v).
\end{cases}
```

Here $`b`$ is used as its natural-number label in $`\mathrm{Fin}(r+\delta)`$. The first branch is the [entry sign](grh_entry_sign.md) $`\mathrm{sgn}_{o,j}(a)`$. At $`j=0`$, the entry sign is defined recursively by $`\mathrm{sgn}_{0,0}(a)=(-1)^a`$ and $`\mathrm{sgn}_{o+1,0}(a)=-\mathrm{sgn}_{o,0}(a)`$, which gives the displayed sign $`(-1)^{o+a}`$ in that case.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L37-L38)

```lean
/-- The signs at node (i, j) of grid z with offset o: `Data.entrySign` o j on the r (in Z, r+1)
base indices, and +1 on all added blocks. -/
def gridSigns j (x : D.GridIndex z i j) :=
  (D.gridBlockEquiv x).elim (Sum.elim (entrySign o j <| ·.1 + 1 - D.k) 1) 1
```
