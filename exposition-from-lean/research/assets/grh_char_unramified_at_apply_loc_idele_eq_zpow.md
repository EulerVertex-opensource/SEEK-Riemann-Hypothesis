---
type: lemma
title: "An unramified finite idèle character is determined locally by its value on a uniformizer"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_uniformizer_2, grh_loc_field]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "CharUnramifiedAt.apply_locIdele_eq_zpow"
  module: "Lib.ClassField.HeckeL.HeckeContinuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeL/HeckeContinuation.lean"
  lines: "23-26"
---

## Statement

Let $`K`$ be a number field and $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`K`$. Write $`K_w`$ for the [completion](../definitions/grh_loc_field.md) of $`K`$ at $`w`$. For $`y \in K_w^\times`$, let $`\mathrm{locIdele}_w(y)`$ be the finite idèle with component $`y`$ at $`w`$ and $`1`$ at every other finite place.

Let $`\psi \colon (\mathbb{A}_{K,f})^\times \to \mathbb{C}^\times`$ be a finite-idèle character unramified at $`w`$, meaning that $`\psi(\mathrm{locIdele}_w(u)) = 1`$ for every $`u \in K_w^\times`$ with $`v_w(u) = 1`$. Then for every $`x \in K_w^\times`$,

```math
\psi(\mathrm{locIdele}_w(x)) = \psi(\mathrm{locIdele}_w(\varpi_w))^{-\log v_w(x)},
```

where $`\varpi_w`$ is the [chosen uniformizer](../definitions/grh_uniformizer_2.md) at $`w`$ and $`\log v_w(x) \in \mathbb{Z}`$ is the additive exponent of $`v_w(x)`$.

## Proof

Since $`v_w(\varpi_w) = \exp(-1)`$, the product $`u = x \cdot \varpi_w^{\log v_w(x)}`$ has valuation $`v_w(u) = v_w(x) \cdot \exp(-\log v_w(x)) = 1`$. Because $`\psi`$ is unramified at $`w`$, $`\psi(\mathrm{locIdele}_w(u)) = 1`$. By multiplicativity of $`\psi \circ \mathrm{locIdele}_w`$, $`\psi(\mathrm{locIdele}_w(x)) \cdot \psi(\mathrm{locIdele}_w(\varpi_w))^{\log v_w(x)} = 1`$, which rearranges to the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeL/HeckeContinuation.lean#L23-L26)

```lean
lemma CharUnramifiedAt.apply_locIdele_eq_zpow {w} (h : CharUnramifiedAt ψ w) x : ψ (locIdele w x) =
  ψ (locIdele w (uniformizer w)) ^ (-(v x.1).log)
  := by
  simpa [← div_eq_one] using h (x * _ ^ (v x.1).log) (by simp [-WithZero.inv_exp, WithZero.exp_neg])
```
