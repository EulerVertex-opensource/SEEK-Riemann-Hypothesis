---
type: lemma
title: "Number of negative signs at a grid node with zero offset"
status: draft
source:
  kind: note
depends_on: [grh_card_neg_grid_signs_eq_sum, grh_entry_sign_eq]
uses_definitions: [grh_grid_signs, grh_data_k, grh_grid_index, grh_entry_sign, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_neg_gridSigns"
  module: "New.Exchange.GridParameters"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridParameters.lean"
  lines: "81-83"
  statement_hash: "05bd0d17a115"
  proof_hash: "ad63d1d944c7"
---

## Statement

Let $`P`$ be a parameter record and $`D`$ an admissible data record for $`P`$, and let $`m`$ be the number of theta lifts of $`D`$. For every Boolean $`z`$ and all $`i,j\in\mathbb N`$, let $`b=0`$ for $`z`$ false (the grid $`V`$) and $`b=1`$ for $`z`$ true (the grid $`Z`$). On the finite [index set](../definitions/grh_grid_index.md) $`I_z(i,j)`$, the number of indices at which the zero-offset [sign function](../definitions/grh_grid_signs.md) $`\epsilon^{0}_{z,i,j}`$ takes the value $`-1\in\mathbb Z^\times`$ is
```math
\left\lfloor\frac{\max\{m-j,0\}+b}{2}\right\rfloor.
```

## Proof

Let $`r`$ be the natural number $`r`$ of $`D`$ and $`L=\log x`$ its stored logarithm. The data condition $`s\le 32\log x`$ gives $`0\le s\le 32L`$, with $`s`$ viewed as a real number, so $`L\ge 0`$. Put $`u=\exp(L/2)`$. The upper bound $`m\le2\sqrt x`$ and the lower bound $`x^5\le r`$ in the data conditions give, in the reals,
```math
m\le 2u\le u^2+1=\exp(L)+1\le \exp(5L)+1\le r+1.
```
Here $`2u\le u^2+1`$ follows from $`(u-1)^2\ge 0`$, and $`\exp(L)\le\exp(5L)`$ follows from $`L\ge0`$ and monotonicity of the exponential. Thus $`m\le r+1`$ also in $`\mathbb N`$. For the [rank](../definitions/grh_data_k.md) $`k`$ of $`D`$, the defining truncated subtraction therefore gives $`k+m=r+1`$.

Set $`N=r+b`$. By [the count of negative signs at a grid node](grh_card_neg_grid_signs_eq_sum.md), the number of negative signs is the sum over the natural numbers $`0\le n< N`$ of the indicator that $`\mathrm{sgn}_{0,j}(a_n)=-1`$, where $`a_n=\max\{n+1-k,0\}`$ and $`\mathrm{sgn}_{o,j}`$ is the [entry sign](../definitions/grh_entry_sign.md). By the [parity formula for the entry sign](grh_entry_sign_eq.md), this occurs exactly when $`a_n+\min\{a_n,j\}`$ is odd. If $`a_n\le j`$, the sum is $`2a_n`$ and is even. If $`a_n>j`$, the sum is $`a_n+j=2j+(a_n-j)`$. Consequently a negative sign occurs exactly when $`a_n=j+2q-1`$ for a positive integer $`q`$.

For such a $`q`$, the value $`j+2q-1`$ is positive, so $`a_n=j+2q-1`$ is equivalent to $`n+1=k+j+2q-1`$. The right-hand side is at least $`1`$, so this equation determines a unique natural number $`n`$. That number belongs to the summation range exactly when $`k+j+2q-1\le N`$. Using $`k+m=r+1`$ and $`N=r+b`$, this inequality is equivalent, in integer arithmetic, to $`2q\le m+b-j`$. Each negative sign counted by the sum thus corresponds to exactly one positive integer $`q`$ satisfying this bound.

If $`j\le m`$, the bound admits exactly $`\lfloor(m-j+b)/2\rfloor`$ positive integers. If $`j>m`$, then $`j\ge m+1`$ and $`b\le1`$, so $`m+b-j\le0`$ and there are no such integers. In this second case the claimed formula is $`\lfloor b/2\rfloor=0`$. This proves the formula for every $`i,j\in\mathbb N`$ and both values of $`z`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridParameters.lean#L81-L83)

```lean
/-- For offset 0, the number of signs −1 at the node (i, j) is ⌊(m − j + 1)/2⌋ in the grid Z and
⌊(m − j)/2⌋ in the grid V, with m − j truncated at 0. -/
lemma card_neg_gridSigns z i j : negCount (D.gridSigns z 0 i j) = (D.m - j + z.toNat) / 2 := by
  rw [card_neg_gridSigns_eq_sum]; trans (D.r + z.toNat + 1 - D.k - j) / 2; induction D.r + _
  repeat grind [entrySign_eq, units_ne_neg_self]
```
