---
type: lemma
title: "Bound on powers of the filling parameter by the tail scale"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_shape_n, grh_tail_scale, grh_num_inf_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.pow_le_tailScale"
  module: "New.Filling.NearTerms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/NearTerms.lean"
  lines: "281-283"
  statement_hash: "7cd575c61b98"
  proof_hash: "1d4eecc8811e"
---

## Statement

Let $`\mathfrak s=(\varrho,\kappa,k_0)`$ be a shape, with $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$, and $`k_0\in\kappa`$. Let $`E`$ be a CM number field equipped, for each infinite place, with a chosen complex embedding inducing that place. Let $`S`$ be a filling datum for $`E`$ and $`\mathfrak s`$, with real scale $`b`$. Set $`n=\varrho+1`$, $`k=|\kappa|`$, and $`f=|V_E^\infty|`$, the number of infinite places of $`E`$. For every $`e\in\mathbb N`$ satisfying $`e\le 10^5n^9f`$ in $`\mathbb N`$, one has

```math
b^e\le \tau_S=b^{kf/4},
```

where $`\tau_S`$ is the [tail scale](../definitions/grh_tail_scale.md), the left-hand side is a natural-number power and the exponent $`kf/4`$ on the right is computed in $`\mathbb R`$.

## Proof

The filling data require $`1000(2\varrho+2)^9\le k`$. Since $`2\varrho+2=2n`$, this yields $`512000n^9\le k`$. Cast this inequality and the hypothesis on $`e`$ to $`\mathbb R`$. As $`n^9`$ and $`f`$ are nonnegative, multiplying by $`f`$ and dividing by $`4`$ gives the real exponent comparison

```math
e\le 10^5n^9f\le 128000n^9f\le \frac{kf}{4}.
```

The filling data also give $`b\ge 1000>1`$. Thus $`t\mapsto b^t=\exp(t\log b)`$ is increasing on $`\mathbb R`$, since $`\log b>0`$. The natural-number power $`b^e`$ agrees with the real power at the real cast of $`e`$. Applying monotonicity to the exponent comparison gives $`b^e\le b^{kf/4}`$, which is $`\tau_S`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/NearTerms.lean#L281-L283)

```lean
lemma pow_le_tailScale {e} (h : e ≤ 10 ^ 5 * 𝔰.n ^ 9 * numInfPlaces E) : S.b ^ e ≤ S.tailScale := by
  rify at h; grw [tailScale, ← rpow_natCast, ← S.pow_le_k,
    rpow_le_rpow_left_iff] <;> grind [thousand_le_b]
```
