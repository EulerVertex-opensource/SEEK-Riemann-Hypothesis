---
type: definition
title: "Right-translation representation of the finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_g, grh_gf, grh_cm_type_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "finRightRep"
  module: "Lib.Adelic.Reduction.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Reduction/Defs.lean"
  lines: "143-144"
---

## Statement

Let $`E`$ be a CM number field equipped with a [CM type](../definitions/grh_cm_type_2.md), a choice for each infinite place of $`E`$ of a complex embedding of $`E`$ inducing that place. Let $`n`$ be a finite index set and let $`s \colon n \to \{\pm 1\}`$ be a sign map.

The representation $`\mathrm{finRightRep}(E,s)`$ of the [finite adelic unitary group](../definitions/grh_gf.md) $`G_f(E, n)`$ on the space of all complex-valued functions on the [adelic unitary group](../definitions/grh_g.md) $`G(E, s)`$ is the pullback of the right regular representation of $`G(E,s)`$ along the inclusion $`k \mapsto (1, k)`$. With the project's right-translation convention, for $`k \in G_f(E,n)`$, $`F \colon G(E,s) \to \mathbb{C}`$, and $`g \in G(E,s)`$, the action is
```math
(\mathrm{finRightRep}(E,s)(k)F)(g) = F\bigl(g(1,k)\bigr).
```

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Reduction/Defs.lean#L143-L144)

```lean
abbrev _root_.finRightRep : Representation ℂ (Gf E n) (G E s → ℂ) :=
  (rightRegular ..).comp (.inr ..)
```
