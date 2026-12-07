---
type: lemma
title: "Ring homomorphisms of CM number fields commute with complex conjugation"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_place_embedding]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "map_star_CM"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "214-215"
---

## Statement

Let $`K`$ and $`L`$ be CM number fields and let $`f \colon K \to L`$ be a ring homomorphism. Then for every $`x \in K`$,

```math
f(\bar{x}) = \overline{f(x)},
```

where the bar denotes CM complex conjugation on $`K`$ and $`L`$.

## Proof

Pick an infinite place $`w`$ of $`L`$ and a [complex embedding](../definitions/grh_place_embedding.md) $`\Phi_w \colon L \hookrightarrow \mathbb{C}`$ inducing $`w`$. Because $`\Phi_w`$ is injective, it suffices to verify $`\Phi_w(f(\bar{x})) = \Phi_w(\overline{f(x)})`$. Every complex embedding of a CM field intertwines CM conjugation with complex conjugation on $`\mathbb{C}`$. Applying this property to $`\Phi_w \circ f`$ on $`K`$ and to $`\Phi_w`$ on $`L`$ yields $`\Phi_w(f(\bar{x})) = \overline{\Phi_w(f(x))} = \Phi_w(\overline{f(x)})`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L214-L215)

```lean
lemma map_star_CM [IsCMField K] [IsCMField L] x : f (star x) = star (f x) :=
    (Φ ofNonempty).injective ((map_star_complex (.comp ..) x).trans (by simp))
```
