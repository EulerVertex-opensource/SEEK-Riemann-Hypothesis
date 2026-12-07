---
type: lemma
title: "Positivity of the Haar volume of a level subgroup of the finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_is_compact_kf]
uses_definitions: [grh_cm_type_2, grh_gf, grh_is_level_2, grh_kf, grh_formalization_conventions]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "measureReal_pos_of_isLevel"
  module: "Lib.Adelic.CuspForms.RealConvolution"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/RealConvolution.lean"
  lines: "53-54"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), which chooses for each infinite place $`w`$ of $`E`$ a complex embedding of $`E`$ inducing $`w`$. Let $`n`$ be a finite index set, and let $`K \le`$ $`G_f(E, n)`$ [↗](../definitions/grh_gf.md) be a [level subgroup](../definitions/grh_is_level_2.md). Let $`\mathrm{vol}_{\mathbb{R}}`$ denote the real-valued volume for the chosen Haar measure on $`G_f(E, n)`$ that gives the [integral subgroup](../definitions/grh_kf.md) $`K_f(E, n)`$ mass one. Then the underlying set of $`K`$ has strictly positive volume, $`\mathrm{vol}_{\mathbb{R}}(K) > 0`$.

## Proof

The level hypothesis gives $`K\subseteq K_f(E,n)`$ and makes $`K`$ open. Since $`1\in K`$, this open set has positive Haar measure. As an open subgroup, $`K`$ is also closed in $`G_f(E,n)`$. By [compactness of the integral subgroup](grh_is_compact_kf.md) for the given CM field $`E`$ and finite index set $`n`$, $`K`$ is a closed subset of a compact set. Thus $`K`$ is compact and has finite Haar measure. Its finite positive mass therefore gives $`\mathrm{vol}_{\mathbb{R}}(K)>0`$ by item 18 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/RealConvolution.lean#L53-L54)

```lean
lemma measureReal_pos_of_isLevel (K : Subgroup (Gf E n)) [o : IsLevel K] : 0 < volume.real
  (SetLike.coe K) := ENNReal.toReal_pos (o.2.measure_ne_zero _ (by simp)) o.isCompact.measure_ne_top
```
