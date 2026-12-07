---
type: lemma
title: "Signs at the zero-offset grid node $`Z_{0,0}`$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_grid_signs, grh_signs_y, grh_data_y, grh_block_index, grh_row_index, grh_equiv_sum, grh_grid_block_equiv, grh_grid_number, grh_entry_sign, grh_basis_number]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.gridSigns_zero"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "86-87"
  statement_hash: "aeff9b497352"
  proof_hash: "7f86861a7d1f"
---

## Statement

For every parameter record $`P`$ and every admissible data record $`D`$ over $`P`$, the zero-offset [sign function](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{\mathrm{true},0,0}`$ on the basis index set of the [grid node](../definitions/grh_data_node.md) $`Z_{0,0}`$ agrees with the [sign function](../definitions/grh_signs_y.md) $`\epsilon_{Y_0}`$ on the $`Y_0`$ summand and takes the value $`+1`$ on the extra singleton summand. This is an equality of functions from the disjoint union $`Y_0\sqcup\{*\}`$, where $`Y_0`$ is the [index set](../definitions/grh_data_y.md) of $`Y_0`$, to the unit group $`\mathbb Z^\times`$, using the identifications given by the zero-block cases of the [iterated disjoint union](../definitions/grh_block_index.md) $`S\sqcup T^{\sqcup j}`$.

## Proof

Write $`R=I_Y`$ for the [row index set](../definitions/grh_row_index.md), $`r`$ for the row rank of $`D`$, $`m`$ for its number of theta lifts, and $`k=\max(r+1-m,0)`$. Both added-block counts are zero, so $`Y_0=R`$ and the index set of $`Z_{0,0}`$ is $`R\sqcup\{*\}`$. In the two zero-block instances of the [chosen bijection for iterated disjoint unions](../definitions/grh_equiv_sum.md) in the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{\mathrm{true},0,0}`$, each index goes into the base summand with the number assigned by the [grid numbering](../definitions/grh_grid_number.md) $`\beta_{\mathrm{true}}`$. The defining equation $`\mathrm{sgn}_{0,0}(a)=(-1)^a`$ of the [entry sign](../definitions/grh_entry_sign.md) therefore gives the sign $`(-1)^{\max(n+1-k,0)}`$ at a base index numbered $`n`$, with the power taken in $`\mathbb Z^\times`$.

For an index $`x\in R`$, the numbering in the false grid is the [chosen numbering](../definitions/grh_basis_number.md) $`\beta(x)`$. In the true grid, the standard bijection $`\mathrm{Fin}(r)\sqcup\mathrm{Fin}(1)\to\mathrm{Fin}(r+1)`$ preserves that number on the left summand, since it lists the first $`r`$ indices before the singleton. Thus the sign on the left summand is the same in both grids. By the definition of $`\epsilon_{Y_0}`$, the sign in the false grid at these coordinates is exactly $`\epsilon_{Y_0}(x)`$.

The singleton is numbered $`r+0=r`$ by the same bijection, which sends the element $`0`$ of the right summand to $`r+0`$. Its exponent is $`\max(r+1-k,0)`$. If $`m\le r+1`$, then $`k=r+1-m`$, so the exponent is $`m`$. This is even because the data condition gives $`m=2^{e+1}=2\cdot 2^e`$ for some $`e\in\mathbb N`$. If $`m>r+1`$, then $`k=0`$, so the exponent is $`r+1`$. This is even because the data condition gives $`r=3^{e'+1}`$ for some $`e'\in\mathbb N`$, and every power of $`3`$ is odd. In either case $`(-1)`$ raised to an even power gives sign $`+1`$. The two summands exhaust the domain, so the functions are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L86-L87)

```lean
/-- For offset 0, the signs of Z_{0,0} are those of Y₀ followed by +1 on the extra index. -/
lemma gridSigns_zero : D.gridSigns true 0 0 0 = Sum.elim (D.signsY 0) 1 :=
  funext <| Sum.rec (by tauto) fun _ ↦ Even.neg_one_pow (by erw [Fin.val_natAdd]; grind)
```
