---
type: lemma
title: "Interlacing of the doubled grid parameters at the diagonal node"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2, grh_data_phi, grh_grid_index, grh_grid_param, grh_data_k, grh_grid_block_equiv, grh_row_parameter]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Data.gridParam_interlace"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "128-140"
  statement_hash: "8e820d8d1ffd"
  proof_hash: "45eafe5ec75d"
---

## Statement

Let $`P`$ be [admissible parameters](../definitions/grh_parameters_2.md) and let $`D`$ be an [admissible datum](../definitions/grh_data_2.md) over $`P`$, with number of theta lifts $`m`$. For every infinite place $`\tau\in\Phi`$ of the field $`E`$ of $`D`$ ([the set of infinite places](../definitions/grh_data_phi.md)) and every integer $`x`$, the difference of cardinalities, taken in $`\mathbb Z`$,
```math
\#\bigl\{j\in I_{\mathrm{true}}(m,m):x<-l^{0}_{\mathrm{true},m,m}(\tau)(j)\bigr\}-\#\bigl\{i\in I_{\mathrm{false}}(m,m):x< l^{0}_{\mathrm{false},m,m}(\tau)(i)\bigr\}
```
lies in $`\{0,1\}`$. Here $`I_z(m,m)`$ is the [index set of the grid node](../definitions/grh_grid_index.md) $`(z,m,m)`$ and $`l^{0}_{z,m,m}(\tau)`$ is the [doubled Harish–Chandra parameter at the grid node](../definitions/grh_grid_param.md). Each cardinality counts indices, so repeated parameter values are counted with multiplicity.

## Proof

Fix $`\tau`$ and $`x`$. Write $`r`$ for the row rank, $`t=5r`$, $`H=h_2=r^8`$, and $`k=\max(r+1-m,0)`$ for the [column rank](../definitions/grh_data_k.md). By the [definition of admissible data](../definitions/grh_data_2.md), $`m=2^{e+1}`$ is even and $`r=3^{e'+1}`$ is odd with $`r\ge3`$; moreover, if $`u`$ denotes the square root of the scale of $`D`$, which is large by the scale inequalities, then $`m\le2u< u^{10}\le r`$. Hence $`k=r+1-m`$ is even and positive and $`r=(k-1)+m`$. Also $`t\le2H`$, since $`2r^7\ge5`$, and $`k-1< r<4H-1`$.

For a finite multiset $`A`$ of integers write $`N(A)`$ for the number of its elements (with multiplicity) that are strictly greater than $`x`$. Through the [block numbering](../definitions/grh_grid_block_equiv.md) of the [index sets](../definitions/grh_grid_index.md), the difference in the statement is $`\Delta=N(T)-N(F)`$, where $`F`$ is the multiset of values of $`l^0_{\mathrm{false},m,m}(\tau)`$ and $`T`$ the multiset of values of $`-l^0_{\mathrm{true},m,m}(\tau)`$. Write $`w_l=w_l(\tau)=b+(2l+1)H`$, where $`b\in\{b_1,b_2\}`$ is a natural number. Reading off the [grid parameter](../definitions/grh_grid_param.md) at the node $`(m,m)`$ with $`o=0`$ (for $`z=\mathrm{false}`$ no parity correction occurs, since $`2m`$ is even; for $`z=\mathrm{true}`$ the value is $`y+1`$, which we negate), we obtain the following decomposition, where all lists have step $`2`$ and $`1\le l\le m`$.

- Blocks centred at $`2w_l`$: $`A^+_l=\{2w_l-t+1,\dots,2w_l+t-1\}`$ ($`t`$ entries) in $`F`$, and $`B^+_l=\{2w_l-t+2,\dots,2w_l+t-2\}`$ ($`t-1`$ entries) in $`T`$.
- Blocks centred at $`-2w_l`$: $`A^-_l=\{-2w_l-t+1,\dots,-2w_l+t-1\}`$ ($`t`$ entries) in $`F`$, and $`B^-_l=\{-2w_l-t,\dots,-2w_l+t\}`$ ($`t+1`$ entries) in $`T`$.
- Base labels $`p\le k-2`$: since $`k`$ is even, the [row parameter](../definitions/grh_row_parameter.md) gives the value $`k-2-2p`$ in $`F`$. The multiset $`M_0=\{k-2,k-4,\dots,-(k-2)\}`$ of these values is symmetric, so the corresponding values in $`T`$ form $`M_0-1`$.
- Base labels $`p=k+l-2\ge k-1`$: in $`F`$ these are $`s_l=2(H-w_l)=-2b-4lH`$ for $`1\le l\le m`$ (the false base has $`r=k-1+m`$ labels), and in $`T`$ they are $`p_l=-1-s_l=2b+4lH-1`$ for $`1\le l\le m+1`$ (the true base has one label more).

*Interlacing of two blocks.* If two lists of integers with step $`2`$ merge into a run of consecutive integers that alternates between them and begins and ends with the longer list, then the elements greater than $`x`$ form a final segment of the run, so the longer list has $`0`$ or $`1`$ more such elements than the shorter. This applies to $`A^+_l`$ (longer) and $`B^+_l`$, and to $`B^-_l`$ (longer) and $`A^-_l`$. Hence $`d^+_l=N(A^+_l)-N(B^+_l)`$ and $`d^-_l=N(B^-_l)-N(A^-_l)`$ lie in $`\{0,1\}`$. We now write

```math
\Delta=c_0+\sum_{l=1}^m e^-_l+\sum_{l=1}^m e^+_l+\mathbf 1_{x< p_{m+1}},\qquad
\begin{aligned}
c_0&=N(M_0-1)-N(M_0),\\
e^-_l&=d^-_l-\mathbf 1_{x< s_l},\qquad e^+_l=\mathbf 1_{x< p_l}-d^+_l .
\end{aligned}
```

*The central term.* $`c_0=-\#\{a\in M_0:a=x+1\}\in\{0,-1\}`$, since $`M_0`$ has distinct entries, and $`c_0=0`$ unless $`x\in[-(k-1),k-2)`$.

*The negative pairs.* Here $`s_l=-2w_l+2H`$, so $`-2w_l-t< s_l`$ and $`-2w_l+t\le s_l`$ because $`t\le2H`$. If $`x<-2w_l-t`$, both blocks are counted in full and $`e^-_l=1-1=0`$. If $`x\ge s_l`$, nothing is counted and $`e^-_l=0`$. Otherwise $`\mathbf 1_{x< s_l}=1`$ and $`e^-_l\in\{0,-1\}`$. Thus $`e^-_l\in\{0,-1\}`$ and $`e^-_l=0`$ outside $`I^-_l=[-2w_l-t,s_l)`$.

*The positive pairs.* Here $`p_l=2w_l-2H-1<2w_l-t+1`$. If $`x< p_l`$, both blocks are counted in full and $`e^+_l=1-1=0`$. If $`x\ge2w_l+t-1`$, nothing is counted and $`e^+_l=0`$. Otherwise $`e^+_l=-d^+_l\in\{0,-1\}`$. Thus $`e^+_l\in\{0,-1\}`$ and $`e^+_l=0`$ outside $`I^+_l=[p_l,2w_l+t-1)`$.

*Disjointness.* The intervals $`I^\pm_l`$ have length $`2H+t\le4H`$, and $`I^\pm_{l+1}=I^\pm_l\pm4H`$; as they are half-open, the intervals of each sign are pairwise disjoint. All $`I^-_l`$ lie below $`s_1\le-4H`$ and all $`I^+_l`$ lie at or above $`p_1\ge4H-1`$, while $`[-(k-1),k-2)`$ lies in $`(-4H,4H-1)`$ because $`k-1<4H-1`$. So at each $`x`$ at most one of $`c_0,e^\pm_l`$ is nonzero, and $`c_0+\sum_le^-_l+\sum_le^+_l\in\{0,-1\}`$.

*The last entry.* Every interval above lies below $`p_{m+1}=p_m+4H`$: the right endpoint of $`I^+_m`$ is $`p_m+2H+t\le p_{m+1}`$, and the other intervals lie below $`p_1`$. Hence if $`x\ge p_{m+1}`$ all terms vanish and $`\Delta=0`$, while if $`x< p_{m+1}`$ we get $`\Delta=1+(c_0+\sum_le^-_l+\sum_le^+_l)\in\{0,1\}`$.

## Formalization

```lean
lemma gridParam_interlace x : (#{j | x < -D.gridParam true 0 D.m D.m τ j} - #{i | x < D.gridParam
  false 0 D.m D.m τ i} : ℤ) ∈ Icc 0 1 :=
```
