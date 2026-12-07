---
type: lemma
title: "Lowest $K$-type of a doubled Harish–Chandra parameter with all signs $+1$"
status: draft
source:
  kind: note
depends_on: [grh_eq_hc_parameter]
uses_definitions: [grh_diagram_weight, grh_rank_at, grh_lowest_k_type]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.lowestKType_eq"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "54-56"
  statement_hash: "b9e318e7d51c"
  proof_hash: "5584f842f288"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$, $`e\colon\Phi\to\mathbb Z`$, and $`l\colon\Phi\to(n\to\mathbb Z)`$. Write $`N=|n|`$ and $`D_w(q)=\sum_{q< t< N}\kappa_w(t)`$ for $`q\in\mathbb N`$, with the sum over natural numbers. Assume that for each $`w\in\Phi`$, the map $`l_w`$ is injective and, for every $`i\in n`$, there exists $`q\in\mathbb N`$ with $`q< N`$ such that
```math
l_w(i)=2\bigl(e_w+D_w(q)\bigr)+N-1-2q.
```
For every $`w\in\Phi`$ and $`i\in n`$, put $`p=|\{j\in n:l_w(i)< l_w(j)\}|`$. With the sign at every index equal to $`+1`$, the $`i`$-th coordinate of the [lowest](../definitions/grh_lowest_k_type.md) $`K`$-type $`\Lambda(l_w)`$ associated with $`l_w`$ is
```math
\Lambda(l_w)_i=e_w+D_w(p).
```
The arithmetic in both displayed identities is in $`\mathbb Z`$, with natural numbers viewed as integers.

## Proof

Let $`a=|\{j\in n:l_w(j)< l_w(i)\}|`$; by injectivity $`a+p+1=N`$. By the [Harish–Chandra parameter at the decreasing position](./grh_eq_hc_parameter.md), $`l_w(i)=2\mu+N-1-2p=2\mu+a-p`$ with $`\mu=e_w+D_w(p)`$, and with all signs $`+1`$ the shift $`2\rho(i)`$ is $`a-p`$. Hence $`\Lambda(l_w)_i=\lfloor(l_w(i)+a-p)/2\rfloor-(a-p)=\mu`$, the quotient being an integer.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L54-L56)

```lean
/-- If l is twice the Harish-Chandra parameter of (κ, e), then for signs all 1, `lowestKType` of l_w
at i equals e_w + Σ_{p<h<|n|} κ_w(h), p the number of j with l_w(j) > l_w(i). -/
lemma IsHCParam.lowestKType_eq i : (l w).lowestKType i = e w + diagramWeight (rankAt n) κ (w,
  decrPosition (l w) i) := by simp [HCParam.lowestKType, paramAddRho, twoRho]; grind
  [card_lt_add_card_gt_add_one _ i, h.eq_hcParameter]
```
