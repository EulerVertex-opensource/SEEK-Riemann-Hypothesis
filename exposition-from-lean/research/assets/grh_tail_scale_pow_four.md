---
type: lemma
title: "Fourth power of the tail scale"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_tail_scale, grh_shape_k, grh_filling_2, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tailScale_pow_four"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "285-286"
  statement_hash: "41e8f669a793"
  proof_hash: "1eef7aa88c56"
---

## Statement

Let $`\mathfrak{s}=(\varrho,\kappa,k_0)`$ be a shape, where $`\varrho\in\mathbb N`$, $`\kappa`$ is a finite index set, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped with a choice, for each infinite place, of a complex embedding that induces that place. Let $`S`$ be a [filling datum](../definitions/grh_filling_2.md) for $`(E,\mathfrak{s})`$. Write $`b\in\mathbb R`$ for the real scale of $`S`$, $`k=|\kappa|`$ for the [number of indices](../definitions/grh_shape_k.md), and $`f=|V_E^\infty|`$ for the number of infinite places. Let $`\tau_S=b^{kf/4}`$ be the [tail scale](../definitions/grh_tail_scale.md), defined using real exponentiation with $`k`$ and $`f`$ viewed as real numbers. Then
```math
\tau_S^4=b^{kf},
```
where both powers in the conclusion have natural-number exponents.

## Proof

By the defining properties of $`S`$, $`1000\le b`$, so $`b\ge 0`$. Set $`a=kf/4\in\mathbb R`$. The definition of $`\tau_S`$ and the power law $`(b^a)^n=b^{an}`$ for the nonnegative base $`b`$ and $`n\in\mathbb N`$ give
```math
\tau_S^4=(b^a)^4=b^{4a}.
```
Since $`4`$ is nonzero in $`\mathbb R`$, multiplying by $`4`$ cancels the division by $`4`$ in $`a`$. The resulting real exponent is the real number $`kf`$. Finally, the real power with exponent the real number $`kf`$ equals the natural-number power $`b^{kf}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L285-L286)

```lean
lemma tailScale_pow_four : S.tailScale ^ 4 = S.b ^ (𝔰.k * numInfPlaces E) := by
  erw [← rpow_mul_natCast, ← rpow_natCast] <;> grind [thousand_le_b]
```
