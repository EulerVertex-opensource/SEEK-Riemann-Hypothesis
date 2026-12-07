---
type: lemma
title: "Character names preserve power-one relations"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_char_name]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "charName_pow_eq_one"
  module: "Lib.LocalGL.Green.CuspidalInnerProduct"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/CuspidalInnerProduct.lean"
  lines: "71-72"
---

## Statement

Let $`k`$ be a finite field, let $`K`$ be an algebraically closed field extension of $`k`$ with an injective multiplicative character $`T : K^\times \to \mathbb{C}^\times`$, let $`\chi : k^\times \to \mathbb{C}^\times`$ be a multiplicative character of $`k`$, and let $`M \in \mathbb{N}`$. If $`\chi^M = 1`$, then the [character name](../definitions/grh_char_name.md) $`x_\chi = \mathrm{charName}_T(\chi) \in k^\times`$ satisfies $`x_\chi^M = 1`$ in $`k`$.

## Proof

Since $`\mathrm{charName}_T : \widehat{k^\times} \xrightarrow{\sim} k^\times`$ is a group isomorphism, it preserves powers: $`\mathrm{charName}_T(\chi)^M = \mathrm{charName}_T(\chi^M) = \mathrm{charName}_T(1) = 1`$, and coercing to $`k`$ gives $`x_\chi^M = 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/CuspidalInnerProduct.lean#L71-L72)

```lean
lemma charName_pow_eq_one {T} [IsFaithfulMulChar K T] {χ M} (h : χ ^ M = 1) :
    (charName T χ).1 ^ M = (1 : k) := mod_cast by simp [← map_pow, h]
```
