---
type: lemma
title: "All grid signs at offset zero are +1 when the column index is at least m"
status: draft
source:
  kind: note
depends_on: [grh_entry_sign_eq]
uses_definitions: [grh_grid_signs, grh_grid_block_equiv, grh_parameters_2, grh_data_2, grh_grid_index, grh_entry_sign]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSigns_eq_one"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "116-117"
  statement_hash: "5e6671623918"
  proof_hash: "b477606593a4"
---

## Statement

For every $`j\in\mathbb N`$, every [parameter record](../definitions/grh_parameters_2.md) $`P`$, every [admissible datum](../definitions/grh_data_2.md) $`D`$ for $`P`$, every Boolean $`z`$, and every $`i\in\mathbb N`$, if $`m\le j`$, where $`m`$ is the number of theta lifts of $`D`$, then the zero-offset [sign function](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,i,j}`$ is the constant function with value $`1\in\mathbb Z^\times`$ on the [index set](../definitions/grh_grid_index.md) $`I_z(i,j)`$. This index set is identified by the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,i,j}`$ with

```math
\bigl(\mathrm{Fin}(r+\delta)\sqcup(\mathrm{Fin}(i)\times\mathrm{Fin}(t+\delta))\bigr)
\sqcup(\mathrm{Fin}(j)\times\mathrm{Fin}(\max(t-\delta,0))),
```

where $`r`$ is the natural number $`r`$ of $`D`$, $`t=5r`$, $`\delta`$ is $`0`$ for false and $`1`$ for true, and $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$.

## Proof

It suffices to check the sign at each index. Use $`\beta_{z,i,j}`$ to write an index in one of the three summands in the statement. On each of the two block summands, the definition of $`\epsilon^{0}_{z,i,j}`$ gives the value $`1`$.

On the base summand, let $`u\in\mathrm{Fin}(r+\delta)`$ be the index, viewed as a natural number. Write $`k=\max(r+1-m,0)`$. The sign at $`u`$ is the [entry sign](../definitions/grh_entry_sign.md) $`\mathrm{sgn}_{0,j}(a)`$ for $`a=\max(u+1-k,0)`$. Since $`u< r+\delta`$ and $`\delta\le 1`$, we have $`u+1\le r+1`$. Also, $`k+m=\max(r+1,m)`$, so $`u+1\le k+m`$. Thus $`u+1-k\le m`$ and, since $`m\ge 0`$, truncating at zero gives $`a\le m\le j`$.

In the [parity formula for the entry sign](grh_entry_sign_eq.md), the parity test for $`\mathrm{sgn}_{0,j}(a)`$ is whether $`0+a+\min(a,j)`$ has remainder $`1`$ modulo $`2`$. Because $`a\le j`$, this sum equals $`2a`$ and has remainder $`0`$. The formula therefore gives $`1`$ on the base summand as well.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L116-L117)

```lean
lemma gridSigns_eq_one (h : D.m ≤ j) : D.gridSigns z 0 i j = 1 :=
  funext (by simp [reindex_equiv D.gridBlockEquiv.symm, typevec]; grind)
```
