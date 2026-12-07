---
type: definition
title: "Twice the Harish–Chandra parameter condition"
status: draft
depends_on: [grh_hc_parameter]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam"
  module: "Lib.GLn.SchurModule.WeightRepBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/GLn/SchurModule/WeightRepBasic.lean"
  lines: "41-41"
  statement_hash: "9982c33239e9"
  proof_hash: "fb7b876821b1"
---

## Statement

Let $`\Phi`$ and $`n`$ be finite sets, and let $`\kappa\colon\Phi\to\mathbb N\to\mathbb N`$, $`e\colon\Phi\to\mathbb Z`$, and $`l\colon\Phi\to n\to\mathbb Z`$. Put $`N=|n|`$, and write $`l_w(i)=l(w)(i)`$. We say that $`l`$ is twice the Harish–Chandra parameter of $`(\kappa,e)`$ if, for every $`w\in\Phi`$, the map $`l_w\colon n\to\mathbb Z`$ is injective and, for every $`i\in n`$, there exists a natural number $`p< N`$ such that

```math
l_w(i)=2\left(e(w)+\sum_{\substack{h\in\mathbb N\\p< h< N}}\kappa(w)(h)\right)+N-1-2p.
```

The right side is the [integer Harish–Chandra parameter](grh_hc_parameter.md) $`l_{\kappa,e}(w,p)`$ in rank $`N`$. The position $`p`$ is counted from zero. The finite sum is taken in $`\mathbb N`$ and is zero when its index set is empty. The sum, $`N`$, and $`p`$ are viewed as integers in the displayed formula, so its subtraction is integer subtraction.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/GLn/SchurModule/WeightRepBasic.lean#L41-L41)

```lean
/-- Each l_w is injective and is twice the Harish-Chandra parameter of (κ,e): l_w(i) =
2(e_w+λ(w,p)) + |n|−1−2p, p the number of j with l_w(j) > l_w(i). -/
def IsHCParam := ∀ w, (l w).Injective ∧ ∀ i, ∃ p < card n, l w i = hcParameter κ e (card n) w p
```
