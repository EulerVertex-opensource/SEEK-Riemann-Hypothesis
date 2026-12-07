---
type: lemma
title: "The inverse of the chosen norm-minus-one unit"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_norm_neg_one, grh_weil_data, grh_af]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "normNegOne_inv"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "190-190"
  statement_hash: "2ea8495b3ba3"
  proof_hash: "fc5627966e18"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`\mathbb A_{E,f}`$ be its finite adele ring, let $`\widehat{\mathcal O}_E`$ be the subring of finite adeles integral at every finite place, and write $`\overline{x}`$ for the involution on $`\mathbb A_{E,f}`$ induced by CM conjugation. Let $`\varepsilon\in\widehat{\mathcal O}_E^{\times}`$ be the [chosen norm-minus-one unit](../definitions/grh_norm_neg_one.md). For a unit $`v`$, write $`[v]`$ for its underlying element viewed in $`\mathbb A_{E,f}`$. Then

```math
[\varepsilon^{-1}]=-\overline{[\varepsilon]}.
```

## Proof

By construction, $`\varepsilon`$ is the unit of $`\widehat{\mathcal O}_E`$ whose value is the chosen integral finite adele $`x`$ with $`\overline{x}x=-1`$ and whose inverse is $`-\overline{x}`$, which is integral since the involution preserves $`\widehat{\mathcal O}_E`$ and satisfies $`x(-\overline{x})=1`$ in the commutative ring $`\mathbb A_{E,f}`$. Hence $`[\varepsilon^{-1}]=-\overline{x}=-\overline{[\varepsilon]}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L190-L190)

```lean
lemma normNegOne_inv : normNegOne⁻¹.1.1 = -star (normNegOne.1.1 : 𝔸f E) := rfl
```
