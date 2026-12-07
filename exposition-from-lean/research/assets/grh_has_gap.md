---
type: lemma
title: "Every real gap bound holds for all-positive Harish–Chandra parameters"
status: draft
source:
  kind: note
depends_on: [grh_eq_hc_parameter]
uses_definitions: [grh_is_hc_param_2, grh_hc_param_has_gap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsHCParam.hasGap"
  module: "Lib.Adelic.CuspForms.WeightParameter"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/WeightParameter.lean"
  lines: "50-50"
  statement_hash: "eb16e9972917"
  proof_hash: "4d8724bc52d9"
---

## Statement

Let $`\Phi`$ and $`I`$ be finite sets, put $`N=|I|`$, and let $`\kappa\colon\Phi\times\mathbb N\to\mathbb N`$, $`e\colon\Phi\to\mathbb Z`$, and $`l\colon\Phi\times I\to\mathbb Z`$. Write $`l_w(i)=l(w,i)`$. Assume that for every $`w\in\Phi`$, the map $`l_w`$ is injective and that for every $`i\in I`$ there is a $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l_w(i)=2\left(e(w)+\sum_{\substack{r\in\mathbb N\\p< r< N}}\kappa(w,r)\right)+N-1-2p,
```

where the arithmetic on the right is in $`\mathbb Z`$; that is, $`l`$ [is twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. Equip $`I`$ with the constant sign function $`\varepsilon(i)=1\in\mathbb Z^\times`$. Then for every $`w\in\Phi`$ and every $`c\in\mathbb R`$, the parameter $`l_w`$ [has gap](../definitions/grh_hc_param_has_gap.md) $`c`$. This means that $`l_w`$ is injective, $`l_w(i)+N-1`$ is even for every $`i\in I`$, and for every $`i,j\in I`$ with $`\varepsilon(i)\ne\varepsilon(j)`$ one has $`2c\le |l_w(i)-l_w(j)|`$, with the integer absolute value viewed in $`\mathbb R`$.

## Proof

Injectivity of $`l_w`$ is part of the hypothesis, and $`l_w(i)+N-1=2\bigl(e(w)+\sum_{p< r< N}\kappa(w,r)+N-1-p\bigr)`$ is even. The gap condition is vacuous because all signs $`\varepsilon(i)`$ equal $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/WeightParameter.lean#L50-L50)

```lean
lemma IsHCParam.hasGap c : (l w).HasGap c := ⟨(h w).1, by grind [h.eq_hcParameter], nofun⟩
```
