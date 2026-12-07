---
type: lemma
title: "Elementary positivity and non-vanishing bounds for the residue-field cardinality of a finite place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_fin_place]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "FinPlace.q_bounds"
  module: "Lib.Adelic.Adeles.CoprimeValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/CoprimeValuation.lean"
  lines: "71-71"
---

## Statement

Let $`E`$ be a number field and $`w`$ a [finite place](../definitions/grh_fin_place.md) of $`E`$, with absolute norm $`q_w = N(w) \in \mathbb{N}`$. Then

```math
0 < q_w - 1, \qquad q_w \ne 0, \qquad 1 \le q_w, \qquad 0 < q_w.
```

## Proof

Since $`w`$ is a nonzero prime ideal of $`\mathcal{O}_E`$, its absolute norm satisfies $`1 < q_w`$, from which all four inequalities follow immediately in $`\mathbb{N}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/CoprimeValuation.lean#L71-L71)

```lean
@[simp] lemma FinPlace.q_bounds : 0 < w.q - 1 ∧ w.q ≠ 0 ∧ 1 ≤ w.q ∧ 0 < w.q := by grind [one_lt_q]
```
