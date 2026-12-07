---
type: lemma
title: "Components of the inverse of a finite idele unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_af, grh_fin_place, grh_eval_at]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "v_inv"
  module: "Lib.Adelic.Adeles.AdeleIdempotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/AdeleIdempotent.lean"
  lines: "27-28"
---

## Statement

Let $`E`$ be a number field, let $`w`$ be a [finite place](../definitions/grh_fin_place.md) of $`E`$, and let $`x \in (\mathbb{A}_{E,f})^\times`$ be a unit in the [finite adele ring](../definitions/grh_af.md). Then the $`w`$-component of $`x^{-1}`$ equals $`(x_w)^{-1}`$, and $`x_w \neq 0`$.

## Proof

The [evaluation map](../definitions/grh_eval_at.md) at $`w`$, $`\mathrm{evalAt}_w \colon \mathbb{A}_{E,f} \to E_w`$, is a ring homomorphism into a field. Hence it sends the unit $`x`$ to a unit $`x_w \in E_w^\times`$ (so $`x_w \neq 0`$) and sends $`x^{-1}`$ to $`(x_w)^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/AdeleIdempotent.lean#L27-L28)

```lean
lemma v_inv (x : (𝔸f E)ˣ) : x⁻¹.1 w = (x.1 w)⁻¹ ∧ x.1 w ≠ 0 := by
    simp [← evalAt_apply, x.isUnit.map _ |>.ne_zero]
```
