---
type: lemma
title: "Conjugation criterion for subgroup membership after moving the adelic point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g, grh_space_2, grh_space_gamma, grh_space_move]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.mem_move_Γ"
  module: "Lib.Adelic.Unitary.SpaceBasic"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Unitary/SpaceBasic.lean"
  lines: "81-81"
---

## Statement

Let $`V`$ be a [Hermitian space](../definitions/grh_space_2.md) over a CM number field $`E`$, and let $`a, g \in`$ $`G(E, s)`$ [↗](../definitions/grh_g.md). Then $`g`$ belongs to the [rational subgroup](../definitions/grh_space_gamma.md) of the [moved space](../definitions/grh_space_move.md) $`V.\mathrm{move}(a)`$ if and only if $`a g a^{-1} \in \Gamma_V`$.

## Proof

By the definitions of the [moved space](../definitions/grh_space_move.md) and the [rational subgroup](../definitions/grh_space_gamma.md), replacing the adelic point $`x_V`$ by $`x_V a`$ conjugates the embedded rational unitary group by $`a^{-1}`$. Hence $`g\in\Gamma_{V\cdot a}`$ if and only if $`aga^{-1}\in\Gamma_V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Unitary/SpaceBasic.lean#L81-L81)

```lean
lemma mem_move_Γ a {g} : g ∈ (V.move a).Γ ↔ a * g * a⁻¹ ∈ V.Γ := by simp [move, G.mat]
```
