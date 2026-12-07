---
type: lemma
title: "Distributivity of Hom signs over a disjoint union of source indices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "homSigns_sum_source"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "187-188"
  statement_hash: "33e204b91dab"
  proof_hash: "55804b4bd2f8"
---

## Statement

Let $`N',N_1,N_2`$ be arbitrary types, and let $`s'\colon N'\to\mathbb Z^\times`$, $`s_1\colon N_1\to\mathbb Z^\times`$, and $`s_2\colon N_2\to\mathbb Z^\times`$. Write $`f\sqcup g`$ for the function on a disjoint union that restricts to $`f`$ and $`g`$ on the two summands. For a sign function $`t`$ on a type $`M`$, let $`s'\otimes t`$ be the [product sign vector](../definitions/grh_hom_signs.md), $`(s'\otimes t)(i,j)=s'(i)t(j)`$ on $`N'\times M`$. Let $`D\colon N'\times(N_1\sqcup N_2)\to (N'\times N_1)\sqcup(N'\times N_2)`$ be the distributivity bijection given by $`D(i,\iota_k(j))=\iota_k(i,j)`$ for $`k\in\{1,2\}`$, with $`\iota_k`$ denoting the corresponding disjoint-union injection. Then
```math
\bigl(s'\otimes(s_1\sqcup s_2)\bigr)\circ D^{-1}
=(s'\otimes s_1)\sqcup(s'\otimes s_2).
```

## Proof

At the element $`\iota_k(i,j)`$, with $`k\in\{1,2\}`$, $`i\in N'`$ and $`j\in N_k`$, both sides take the value $`s'(i)s_k(j)`$, by the definitions of $`D`$, of the product sign vector, and of a function on a disjoint union.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L187-L188)

```lean
lemma homSigns_sum_source : homSigns (s₁ ⊕ᵥ s₂) s' ∘ (prodSumDistrib ..).symm =
  homSigns s₁ s' ⊕ᵥ homSigns s₂ s' := by simp
```
