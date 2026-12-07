---
type: lemma
title: "Containment of a product of finite-place ideals in a finite-place ideal"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "prod_places_le_iff"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "134-135"
---

## Statement

Let $`E`$ be a number field, let $`u \colon \iota \to \mathrm{FinPlace}(E)`$ be a finite family of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`w`$ be a finite place of $`E`$. Viewing each finite place as a nonzero prime ideal of $`\mathcal{O}_E`$,

```math
\prod_{i \in \iota} u_i \subseteq w \iff \exists i \in \iota,\; u_i = w.
```

## Proof

Since $`w`$ is a prime ideal, $`\prod_i u_i \subseteq w`$ holds if and only if $`u_i \subseteq w`$ for some $`i`$. Because each $`u_i`$ is a nonzero prime ideal in the Dedekind domain $`\mathcal{O}_E`$, it is maximal, so $`u_i \subseteq w`$ is equivalent to $`u_i = w`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L134-L135)

```lean
lemma prod_places_le_iff {ι} [Fintype ι] {u : ι → FinPlace E} {w} : ∏ i, (u i).1 ≤ w.1 ↔ ∃ i, u i =
  w := by simp [prod_le, IsMaximal.eq_iff_le, ne_top, (u _).ext_iff]
```
