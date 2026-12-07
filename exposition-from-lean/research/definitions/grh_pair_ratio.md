---
type: definition
title: "Partial $L$-value ratios"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_pair, grh_data_tame_char, grh_is_chosen, grh_aut_char_l]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.Pair.ratio"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "47-48"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`p=(\nu,c,\psi,z)`$ a [pair](../definitions/grh_data_pair.md) for $`D`$, $`\vartheta`$ a [tame character](../definitions/grh_data_tame_char.md) of $`D`$ with underlying automorphic character $`\vartheta_{\mathrm{aut}}`$ and place set $`Q`$, and $`s\in\mathbb Z^\times`$ a sign (default $`s=1`$). Write $`\mathcal P_{\mathrm{ch}} = \{w : \mathrm{IsChosen}_D(w)\}`$ for the set of [chosen places](../definitions/grh_is_chosen.md) of $`D`$. The partial $`L`$-value ratio of $`p`$ and $`\vartheta`$ with sign $`s`$ is the nonnegative real number, viewed in $`\mathbb C`$, defined by
```math
\frac{\bigl|L^{\mathcal P_{\mathrm{ch}}\cup Q}\bigl(z,\,(\nu\,\vartheta_{\mathrm{aut}}^s)^{-1}\bigr)\bigr|}{\bigl|L^{\mathcal P_{\mathrm{ch}}}\bigl(z,\,\nu^{-1}\bigr)\bigr|},
```
For each displayed set $`S`$, the [partial](../definitions/grh_aut_char_l.md) $`L`$-function uses the base-change Hecke character of the corresponding inverse character and omits the Euler factors at $`S\cup\overline S`$, where $`\overline S`$ is the set of conjugate places. The division is totalized in $`\mathbb C`$, so the ratio is $`0`$ whenever the denominator is $`0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L47-L48)

```lean
noncomputable def Data.Pair.ratio (p : D.Pair) (ϑ : D.TameChar) (s : ℤˣ := 1) := (‖(p.ν *
  ϑ.toAutChar ^ s.1)⁻¹.L ({w | D.IsChosen w} ∪ ϑ.Q) p.z‖ / ‖p.ν⁻¹.L {w | D.IsChosen w} p.z‖ : ℂ)
```
