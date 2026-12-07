---
type: definition
title: "Set of finite places occurring in the level data"
status: draft
depends_on: [grh_place_at]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.places"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "65-65"
  statement_hash: "2a868961c7bb"
  proof_hash: "941145af6784"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field, and write $`\Sigma_f`$ for the set of finite places of $`E`$, the nonzero prime ideals of its ring of integers $`\mathcal O_E`$. Let $`\mathsf P`$ be a level-places datum consisting of two finite index sets $`I`$ and $`J`$ (the chosen and twist indices), maps $`c\colon I\to\Sigma_f`$ and $`t\colon J\to\Sigma_f`$, and the requirement that the combined map $`w\colon I\sqcup J\to\Sigma_f`$ is injective and satisfies $`\overline{w(x)}\ne w(y)`$ for every $`x,y\in I\sqcup J`$. Here the bar denotes conjugation of finite places induced by the CM involution, and the [combined map](grh_place_at.md) $`w`$ equals $`c`$ on $`I`$ and $`t`$ on $`J`$.

We write $`\mathrm{places}(\mathsf P)`$ for the subset of $`\Sigma_f`$ given by

```math
\mathrm{places}(\mathsf P)=\mathrm{range}(w)
=\{c(i)\mid i\in I\}\cup\{t(j)\mid j\in J\}.
```

A place belongs to this set exactly when it equals $`c(i)`$ for some $`i\in I`$ or $`t(j)`$ for some $`j\in J`$. Either index set may be empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L65-L65)

```lean
/-- The set of finite places that occur in the families `chosenPlace` or `twistPlace` of P. -/
abbrev places := Set.range P.placeAt
```
