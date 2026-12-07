---
type: lemma
title: "Absolute bound for the doubled grid parameter at offset zero"
status: draft
source:
  kind: note
depends_on: [grh_w_le_two_mul_b]
uses_definitions: [grh_grid_param, grh_data_b, grh_data_w, grh_grid_block_equiv, grh_grid_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.abs_gridParam_le"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "142-144"
  statement_hash: "fca797ef1b6e"
  proof_hash: "8429b38a802d"
---

## Statement

For every $`j\in\mathbb N`$, every parameter record $`P`$, every admissible data record $`D`$ for $`P`$, every Boolean $`z`$, every $`i\in\mathbb N`$, and every infinite place $`\tau\in\Phi`$ of the CM field $`E`$ of $`D`$, assume $`i\le m`$ and $`j\le m`$, where $`m`$ is the number of theta lifts of $`D`$. Then every $`x\in I_z(i,j)`$, the [index set of the grid node](../definitions/grh_grid_index.md) $`(z,i,j)`$, satisfies

```math
\left|l^{0}_{z,i,j}(\tau)(x)\right|\le \lceil 20b\rceil_{\mathbb N},
```

where $`l^{0}_{z,i,j}`$ is the [doubled Harish–Chandra parameter](../definitions/grh_grid_param.md) at the grid node $`(z,i,j)`$ with offset $`0`$. Here $`b=\exp(\log b)`$ is the [scale](../definitions/grh_data_b.md) $`b`$ of $`D`$, and the natural-number ceiling $`\lceil u\rceil_{\mathbb N}=\max(0,\lceil u\rceil)`$ is viewed as an integer in the inequality.

## Proof

Let $`r`$ be the natural number $`r`$ of $`D`$, and write $`t=5r`$, $`k=\max(r+1-m,0)`$, and $`h_2=r^8`$. Put $`w_a=w_a(\tau)`$, the [weight](../definitions/grh_data_w.md) at $`\tau`$, and $`W=w_{2m}`$. For the fixed place $`\tau`$, the formula for $`w_a`$ is a fixed nonnegative base weight plus $`ah+h_2`$, with $`h`$ nonnegative. Thus $`w_a`$ is nondecreasing in $`a`$, and $`w_a\ge h_2`$. The data conditions give $`m=2^{e+1}`$ and $`r=3^{e'+1}`$ for some $`e,e'\in\mathbb N`$, so $`m\ge2`$ and $`r\ge3`$. In particular, $`W\ge r^8\ge r\ge1`$ and $`t\le5W`$. Applying the [upper bound of twice the scale](grh_w_le_two_mul_b.md) $`b`$ for the weights at $`a=2m`$ gives $`W\le2b`$ in the reals. Consequently $`10W\le20b\le\lceil20b\rceil_{\mathbb N}`$. It suffices to bound each integer entry by $`10W`$ in absolute value.

Let $`\delta\in\{0,1\}`$ be $`0`$ for $`z`$ false and $`1`$ for $`z`$ true, and let $`\mathrm{Fin}(n)=\{0,\ldots,n-1\}`$, with $`\mathrm{Fin}(0)=\varnothing`$. The [block numbering](../definitions/grh_grid_block_equiv.md) $`\beta_{z,i,j}`$ identifies the index set with the disjoint union of $`\mathrm{Fin}(r+\delta)`$, $`\mathrm{Fin}(i)\times\mathrm{Fin}(t+\delta)`$, and $`\mathrm{Fin}(j)\times\mathrm{Fin}(t-\delta)`$. Here $`t\ge\delta`$, so the last block size is the ordinary difference. By reindexing quantifiers along a bijection, we may check the bound on these three components. The definition of $`l^{0}_{z,i,j}`$ adds a common correction $`\varepsilon`$ to the unshifted entry. This correction is $`1`$ when $`z`$ is true, $`-1`$ when $`z`$ is false and $`j+i`$ is odd, and $`0`$ otherwise. Thus $`|\varepsilon|\le1`$.

For a base index $`q\in\mathrm{Fin}(r+\delta)`$, we have $`q\le r`$. If $`q+1< k`$, the row parameter is $`\lfloor k/2\rfloor-(q+1)`$. Since $`k\le r+1`$, both $`\lfloor k/2\rfloor`$ and, in this branch, $`q+1`$ lie in $`[0,r]`$. Their difference has absolute value at most $`r\le W`$. Otherwise the row parameter is $`h_2-w_a`$ with $`a=\max(q+2-k,0)`$. The inequalities $`q\le r`$ and $`k\ge r+1-m`$ give $`q+2-k\le m+1`$, hence $`a\le m+1\le2m`$. Therefore $`h_2\le w_a\le W`$, and the row parameter again has absolute value at most $`W`$. The grid entry is twice the row parameter plus $`\varepsilon`$, so its absolute value is at most $`2W+1\le10W`$.

For $`(\ell,u)\in\mathrm{Fin}(i)\times\mathrm{Fin}(t+\delta)`$, the entry is $`2w_{\ell+1}+(t-1-2u)+\varepsilon`$. Here $`\ell+1\le i\le m\le2m`$, so $`w_{\ell+1}\le W`$. The coordinate bound $`0\le u\le t+\delta-1`$ gives $`1-t-2\delta\le t-1-2u\le t-1`$ and hence $`|t-1-2u|\le t+1`$. The entry has absolute value at most $`2W+t+2\le7W+2\le10W`$.

For $`(\ell,u)\in\mathrm{Fin}(j)\times\mathrm{Fin}(t-\delta)`$, the offset is zero, so the entry is $`(t-1-2u)-2(w_{\ell+1}+\delta)+\varepsilon`$. We have $`\ell+1\le j\le m\le2m`$, so again $`w_{\ell+1}\le W`$. Since $`0\le u\le t-\delta-1\le t-1`$, we have $`|t-1-2u|\le t-1`$. The entry has absolute value at most $`(t-1)+2(W+1)+1=2W+t+2\le10W`$. The three components exhaust the index set, so the ceiling bound follows.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L142-L144)

```lean
lemma abs_gridParam_le : i ≤ D.m → j ≤ D.m → ∀ x, |D.gridParam z 0 i j τ x| ≤ ⌈20 * D.b⌉₊ := by
  have : 10 * D.w (2 * D.m) τ ≤ ⌈20 * D.b⌉₊ := by rify; grind [Nat.le_ceil, w_le_two_mul_b]
  simp [gridParam, reindex_equiv D.gridBlockEquiv.symm]; grind
```
