---
type: lemma
title: "Harish–Chandra gap at a grid node"
status: draft
source:
  kind: note
depends_on: [grh_card_grid_index_mod_two, grh_w_add_gap_le, grh_entry_sign_eq]
uses_definitions: [grh_grid_param, grh_data_h, grh_grid_block_equiv, grh_parameters_2, grh_data_2, grh_grid_index, grh_grid_signs, grh_hc_param_has_gap, grh_data_w, grh_row_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.hasGap_gridParam"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "121-124"
  statement_hash: "367ed8284918"
  proof_hash: "9f41db5717ad"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$, and let $`\tau`$ be an infinite place of the CM field $`E`$ of $`D`$. For every Boolean $`z`$, every $`i,j\in\mathbb N`$, and every offset $`o\in\mathbb N`$ with default value $`0`$, assume $`o=0`$ or $`i=0`$. Write $`I=I_z(i,j)`$ for the [index set of the grid node](../definitions/grh_grid_index.md), $`N=|I|`$, $`\varepsilon=\epsilon^{o}_{z,i,j}`$ for the [signs at the grid node](../definitions/grh_grid_signs.md), $`L=l^{o}_{z,i,j}(\tau):I\to\mathbb Z`$ for the [doubled Harish–Chandra parameter at the grid node](../definitions/grh_grid_param.md), and $`h`$ for the [gap](../definitions/grh_data_h.md) of $`D`$. Then $`L`$ is injective, $`L(x)+N-1`$ is even for every $`x\in I`$, and for every $`x,y\in I`$ with $`\varepsilon(x)\ne\varepsilon(y)`$,

```math
2h\le |L(x)-L(y)|,
```

with both sides viewed as real numbers. These are the three conditions saying that the doubled parameter $`L`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`h`$.

## Proof

Let $`\delta\in\{0,1\}`$ be $`0`$ for $`z`$ false and $`1`$ for $`z`$ true, let $`r`$ be the natural number $`r`$ of $`D`$ and $`m`$ its number of theta lifts, and put $`t=5r`$ and $`k=\max(r+1-m,0)`$. The data conditions $`r=3^{e'+1}`$ and $`m=2^{e+1}`$ give that $`r`$ is odd and at least $`3`$ and that $`m`$ is even and at least $`2`$. Hence $`t`$ is odd, $`k`$ is even, and $`k\le r-1`$. Also $`h=2r^8>t+1+r`$. Write $`W_q=w_q(\tau)`$ for the [weight](../definitions/grh_data_w.md) at $`\tau`$. By the definition of the weight, the natural number $`B`$ obtained by choosing $`b_1`$ at a thick place and $`b_2`$ otherwise satisfies $`W_q=B+h/2+qh`$. In particular, $`2W_q\ge 3h`$ for $`q\ge1`$ and $`W_q-W_n=(q-n)h`$ in the integers.

Use the [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,i,j}`$ to identify $`I`$ with a disjoint union of base indices $`0\le p< r+\delta`$, positive-block indices $`(q,b)`$ with $`1\le q\le i`$ and $`0\le b< t+\delta`$, and negative-block indices $`(n,b)`$ with $`o+1\le n\le o+j`$ and $`0\le b< t-\delta`$. The block labels here include the shifts by $`1`$ and, for the negative blocks, by $`o`$ in the definition of $`l^{o}_{z,i,j}`$. The natural subtraction in $`t-\delta`$ agrees with ordinary subtraction since $`t\ge15`$.

Let $`Y`$ be the integer entry before the final common shift in the definition of $`l^{o}_{z,i,j}`$. On the base it is $`2l^{\mathrm{row}}_\tau(p)`$, twice the [row parameter](../definitions/grh_row_parameter.md). For $`p+1< k`$ this is $`k-2-2p`$, which has absolute value at most $`r`$. For $`p+1\ge k`$, put $`a=p+1-k`$. The weight index in the row parameter is then $`a+1`$, so the entry is $`h-2W_{a+1}=-2B-2(a+1)h`$. On the positive and negative blocks, respectively, the entries are

```math
2W_q+t-1-2b,\qquad -2W_n+t-1-2\delta-2b.
```

Thus a positive-block entry is within $`t+1`$ of $`2W_q`$, and a negative-block entry is within $`t-1`$ of $`-2W_n`$. All block signs are $`+1`$. By the [parity formula for the entry sign](grh_entry_sign_eq.md), the base sign is $`(-1)^{o+a+\min(\max(a-o,0),j)}`$, where on the entire base $`a=\max(p+1-k,0)`$. The common shift from $`Y`$ to $`L`$ preserves all pairwise differences.

Every $`Y`$ is even, since the base entries are doubles and $`t`$ is odd. By the [parity of the grid index cardinality](grh_card_grid_index_mod_two.md), if $`z`$ is true then $`N`$ is even and the common shift is $`+1`$. Hence $`L(x)+N-1=Y(x)+N`$ is even. If $`z`$ is false, then $`N\equiv i+j+1\pmod 2`$ and the common shift is $`-((i+j)\bmod 2)`$. Again $`L(x)+N-1`$ is even.

Within the base portion $`p+1< k`$, the entries decrease by $`2`$ as $`p`$ increases, and every sign is $`(-1)^o`$. Within the portion $`p+1\ge k`$, distinct indices have distinct $`a`$ and their entries differ by at least $`2h`$. Entries in the first portion lie in $`[-r,r]`$, whereas entries in the second are at most $`-2h`$, so the portions are disjoint. Between the two portions, the second entry has sign $`(-1)^o`$ when $`a=0`$. When $`a\ge1`$, it is at most $`-4h`$, giving separation at least $`4h-r>2h`$.

Within an added block, different values of $`b`$ give different entries. Within either family of added blocks, distinct block centers differ by at least $`2h>2(t+1)`$, so the blocks are disjoint. The positive and negative families lie on opposite sides of zero, and all their signs agree. Each added entry has absolute value at least $`3h-(t+1)`$, so its distance from any base entry with $`p+1< k`$ is at least $`3h-(t+1)-r>2h`$. A positive-block entry is positive and a base entry with $`p+1\ge k`$ is at most $`-2h`$, giving separation greater than $`2h`$ in that case as well.

Finally, consider a base entry with $`p+1\ge k`$ and a negative block of label $`n`$. The difference between the base entry and the center $`-2W_n`$ is $`(2(n-a)-1)h`$. Its absolute value is at least $`h>t-1`$, so the base entry differs from every entry of the block. If $`n`$ is neither $`a`$ nor $`a+1`$, the absolute value is at least $`3h`$, giving separation at least $`3h-(t-1)>2h`$ from each block entry. If $`n=a`$ or $`n=a+1`$, the bounds $`o+1\le n\le o+j`$ give $`o\le a\le o+j`$. Then $`\min(\max(a-o,0),j)=a-o`$, so the base sign is $`(-1)^{2a}=+1`$, equal to the block sign.

The pairwise comparisons give injectivity and the required separation for every pair of opposite signs. Together with the parity calculation, they establish that $`L`$ has gap $`h`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L121-L124)

```lean
/-- If o = 0 or i = 0, then at each infinite place τ the doubled parameter `Data.gridParam` at node
(i, j) of grid z, offset o, is a Harish-Chandra parameter with gap h (`HCParam.HasGap`). -/
lemma hasGap_gridParam z i j (o := 0) (H : o = 0 ∨ i = 0 := by simp) : (D.gridParam z o i j
  τ).HasGap D.h := by constructor <;> norm_cast <;> push_cast [typevec,
  le_abs, reindex_equiv D.gridBlockEquiv.symm, Sum.forall,
  Int.even_iff] <;> grind -ring (splits := 60) [D.card_gridIndex_mod_two z i j, D.w_add_gap_le τ 0]
```
