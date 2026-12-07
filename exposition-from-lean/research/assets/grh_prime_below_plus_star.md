---
type: lemma
title: "A finite place and its conjugate lie above the same prime of the maximal real subfield"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_prime_below_plus, grh_unram_cm_field, grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "primeBelowPlus_star"
  module: "New.Selmer.ReciprocityLaw"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/ReciprocityLaw.lean"
  lines: "42-43"
---

## Statement

Let $`E`$ be a [CM number field with a chosen embedding into the fixed algebraic closure](../definitions/grh_unram_cm_field.md) $`\Omega`$ of $`\mathbb Q`$ and containing a primitive $`5040`$-th root of unity. Write $`E^+`$ for its maximal real subfield, and let $`w`$ be any [finite place](../definitions/grh_fin_place.md) of $`E`$ with complex conjugate $`\bar w`$. Then the [contractions](../definitions/grh_prime_below_plus.md) to $`E^+`$ coincide:
```math
\mathrm{primeBelowPlus}(\bar w) = \mathrm{primeBelowPlus}(w).
```

## Proof

Every element $`x \in \mathcal O_{E^+}`$ is fixed by complex conjugation ($`\bar x = x`$). Hence $`x \in \bar w \iff \bar x \in w \iff x \in w`$, so the contractions of $`\bar w`$ and $`w`$ to $`\mathcal O_{E^+}`$ are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/ReciprocityLaw.lean#L42-L43)

```lean
lemma primeBelowPlus_star : primeBelowPlus (star w) = primeBelowPlus w := by
  ext x; exact congr($(Subtype.ext (mem_maximalRealSubfield_iff_star_eq.1 x.1.2)) ∈ w.1)
```
