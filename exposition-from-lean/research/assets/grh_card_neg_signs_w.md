---
type: lemma
title: "Number of negative basis signs for the lift W_j"
status: draft
source:
  kind: note
depends_on: [grh_card_filter_basis_number]
uses_definitions: [grh_signs_w, grh_pos_rank, grh_parameters_2, grh_data_2, grh_data_k, grh_basis_number, grh_neg_count]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.card_neg_signsW"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "53-54"
  statement_hash: "399d77170836"
  proof_hash: "7809c13b1523"
---

## Statement

Let $`P`$ be a [parameter object](../definitions/grh_parameters_2.md), and let $`D`$ be [admissible data](../definitions/grh_data_2.md) for $`P`$ with $`m`$ theta lifts. For every $`j\in\mathbb N`$ with $`1\le j\le m`$, exactly $`m-j`$ indices in the finite basis index set $`I_Y`$ have sign $`-1\in\mathbb Z^\times`$ under the [signs](../definitions/grh_signs_w.md) $`\varepsilon_j`$ of the [signed diagonal space](../definitions/grh_space_w.md) $`W_j`$.

## Proof

Write $`r`$ for the row rank and $`X=\log x`$ for the stored logarithm of the scale $`x`$. The requirement on $`D`$ relating $`m`$ and $`s`$ gives an $`e\in\mathbb N`$ with $`s=22(e+1)`$, so the upper bound $`s\le 32\log x`$ gives $`22\le s\le 32X`$, with $`s`$ viewed as a real number. Thus $`X\ge 11/16`$ and $`5X\ge X/2+1`$. Since $`\exp(1)\ge 2`$ by the first two terms of its power series, the upper bound in the size interval $`\sqrt x\le m\le2\sqrt x`$ and the lower bound in the size interval $`x^5\le r\le3x^5`$ give
```math
m\le 2\exp(X/2)\le \exp(X/2+1)\le \exp(5X)\le r.
```
In particular $`m\le r`$ in $`\mathbb N`$.

Let $`a=\max\{k+j-1,0\}`$ be the [positive rank](../definitions/grh_pos_rank.md) at $`j`$. By its definition and that of [the rank](../definitions/grh_data_k.md) $`k`$, $`a=((r+1)-m)+j-1`$. The bound $`m\le r`$ gives $`(r+1)-m\ge 1`$, so both subtractions in this expression agree with ordinary integer subtraction. Since $`j\le m\le r`$, it follows that
```math
a=r-(m-j)\qquad\text{and}\qquad r-a=m-j.
```

For a row index $`i`$, let $`\beta(i)\in\{0,\dots,r-1\}`$ be its [basis number](../definitions/grh_basis_number.md), so $`\beta(i)< r`$. The definition of $`\varepsilon_j`$ assigns $`-1`$ exactly when $`a\le \beta(i)`$, and assigns $`1`$ otherwise. Hence the negative indices are precisely those with $`\beta(i)\in[a,r)\cap\mathbb N`$. Applying [the count of row indices in a half-open interval of basis numbers](grh_card_filter_basis_number.md) to this predicate with endpoints $`a`$ and $`r`$ gives $`r-a`$ indices, since the required upper-endpoint bound is $`r\le r`$. The number of indices with sign $`-1`$, $`\#\varepsilon_j^{-1}(-1)`$, is the cardinality of this filtered finite set. It is therefore $`r-a=m-j`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L53-L54)

```lean
/-- For 1 ≤ j ≤ m, exactly m − j basis indices of W_j have sign −1. -/
lemma Data.card_neg_signsW : negCount (D.signsW j) =
  D.m - j := by grind [negCount, D.card_filter_basisNumber (D.posRank j) D.r]
```
