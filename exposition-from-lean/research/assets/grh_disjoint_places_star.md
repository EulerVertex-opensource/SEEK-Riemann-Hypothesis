---
type: lemma
title: "The finite places dividing a modulus are disjoint from their conjugates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_modulus_2, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Modulus.disjoint_places_star"
  module: "Lib.Weil.MixedModel.NameModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameModulus.lean"
  lines: "84-84"
  statement_hash: "aaf073420dbe"
  proof_hash: "3842f970d232"
---

## Statement

Let $`E`$ be a CM number field and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, with ideal also written $`\mathfrak m\subseteq\mathcal O_E`$. Let $`S=\mathrm{places}(\mathfrak m)`$ be the set of finite places $`w`$ of $`E`$ whose corresponding prime ideals contain $`\mathfrak m`$. If $`c`$ denotes complex conjugation on finite places, then

```math
S\cap c^{-1}(S)=\varnothing.
```

## Proof

If $`w\in S`$ and $`c(w)\in S`$, then $`\mathfrak m`$ is contained in both $`w`$ and $`c(w)`$, which the defining condition of a modulus rules out.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameModulus.lean#L84-L84)

```lean
lemma disjoint_places_star : 𝔪.places.IsConjDisjoint := by grind
```
