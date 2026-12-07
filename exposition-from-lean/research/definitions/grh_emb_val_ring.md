---
type: definition
title: "The valuation subring of the complex numbers defined by a $p$-adic place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "embValRing"
  module: "Lib.Adelic.CuspForms.ClassReps"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/ClassReps.lean"
  lines: "58-58"
---

## Statement

Let $`p`$ be a rational prime and let $`\iota_p \colon \mathbb{C} \to \mathbb{C}_p`$ be a chosen $`p`$-adic embedding. The valuation ring $`\mathcal{O}_{\iota} \subset \mathbb{C}`$ is the valuation subring of $`\mathbb{C}`$ associated to the pullback of the $`p`$-adic valuation on $`\mathbb{C}_p`$ along $`\iota_p`$, consisting of all $`z \in \mathbb{C}`$ with $`\|\iota_p(z)\|_p \le 1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/ClassReps.lean#L58-L58)

```lean
noncomputable abbrev embValRing := (valuation.comap ιₚ).valuationSubring
```
