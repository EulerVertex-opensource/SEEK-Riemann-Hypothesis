---
type: lemma
title: "Restriction and extension by zero of finite adeles"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_adele_of_local, grh_af, grh_eval_places, grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "adeleOfLocal_evalPlaces"
  module: "Lib.Adelic.Adeles.ExtensionByZero"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/ExtensionByZero.lean"
  lines: "35-36"
---

## Statement

Let $`E`$ be a number field, let $`P`$ be a finite set of [finite places](../definitions/grh_fin_place.md) of $`E`$, and let $`x \in \mathbb{A}_{E,f}`$ be a [finite adele](../definitions/grh_af.md). Then applying [evaluation](../definitions/grh_eval_places.md) at $`P`$ followed by [extension by zero](../definitions/grh_adele_of_local.md) multiplies $`x`$ by the idempotent $`1_P`$ supported on $`P`$:

```math
\mathrm{adeleOfLocal}_P(\mathrm{evalPlaces}_P(x)) = 1_P \cdot x.
```

## Proof

Checking equality coordinatewise at every finite place $`w`$, both sides equal $`x_w`$ when $`w \in P`$ and $`0`$ when $`w \notin P`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/ExtensionByZero.lean#L35-L36)

```lean
lemma adeleOfLocal_evalPlaces x : adeleOfLocal P (evalPlaces P x) =
  idem P * x := by aesop (add simp idem_apply)
```
