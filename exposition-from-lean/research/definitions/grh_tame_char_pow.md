---
type: definition
title: "Natural powers of a tame character"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_2, grh_data_tame_char]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.TameChar.pow"
  module: "New.Exchange.LValueRatio"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/LValueRatio.lean"
  lines: "22-23"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`\vartheta`$ a [tame character](../definitions/grh_data_tame_char.md) of $`D`$ with underlying automorphic character $`\vartheta_{\mathrm{aut}}`$, finite place set $`Q`$, and tame part $`\psi`$, and $`n\in\mathbb N`$. The $`n`$-th power $`\vartheta^n`$ has underlying automorphic character $`\vartheta_{\mathrm{aut}}^n`$, place set $`Q`$, and tame part $`\psi^n`$. At each finite place $`w`$ with residue field $`k_w`$, define $`(\psi^n)_w(x)=\psi_w(x)^n`$ for $`x\in k_w^\times`$ and set $`(\psi^n)_w(0)=0`$ for every $`n`$, including $`n=0`$. For $`w\notin Q`$, $`\psi_w`$ is trivial, so $`(\psi^n)_w`$ is the trivial residue character, equal to $`1`$ on units and $`0`$ at zero. The formula for the weight of an integer power, applied to $`n\in\mathbb N`$ and weight $`0`$, gives weight $`n\cdot 0=0`$ with tame part $`\psi^n`$. The disjointness and coprimality conditions carry over because the place set is still $`Q`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/LValueRatio.lean#L22-L23)

```lean
noncomputable def Data.TameChar.pow ϑ n :=
  @mk P D (toAutChar ϑ ^ n) _ (ϑ.ψ ^ n) (mod_cast ϑ.hasWeight.zpow n) (by simp_all [ϑ.5]) ϑ.6 ϑ.7
```
