---
type: lemma
title: "Hom signs under a disjoint-union decomposition of the target"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_hom_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "homSigns_sum_target"
  module: "Lib.Weil.DualPair.PairSumNegation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/PairSumNegation.lean"
  lines: "182-184"
  statement_hash: "1d11695a1194"
  proof_hash: "ab7b0c37295d"
---

## Statement

Let $`n,n',n_1,n_2`$ be arbitrary types, with sign functions $`s\colon n\to\mathbb Z^\times`$, $`s'\colon n'\to\mathbb Z^\times`$, and $`s_k\colon n_k\to\mathbb Z^\times`$ for $`k=1,2`$. Let $`e\colon n_1\sqcup n_2\xrightarrow{\sim}n`$ be a bijection and assume $`s\circ e=s_1\sqcup s_2`$, where $`\sqcup`$ on functions denotes the function that restricts to the indicated function on each summand. For sign functions $`u\colon A\to\mathbb Z^\times`$ and $`v\colon B\to\mathbb Z^\times`$, let $`v\otimes u`$ be the [product sign vector](../definitions/grh_hom_signs.md), $`(v\otimes u)(i,j)=v(i)u(j)`$ on $`B\times A`$. Define $`D\colon(n_1\times n')\sqcup(n_2\times n')\to n\times n'`$ by $`D(\iota_k(i,j))=(e(\iota_k(i)),j)`$, with $`\iota_k`$ denoting the inclusion into the corresponding disjoint union. Then
```math
(s\otimes s')\circ D
=(s_1\otimes s')\sqcup(s_2\otimes s').
```

## Proof

At the element $`\iota_k(i,j)`$, with $`k\in\{1,2\}`$, $`i\in n_k`$ and $`j\in n'`$, the left-hand side is $`s(e(\iota_k(i)))s'(j)=s_k(i)s'(j)`$ by the hypothesis $`s\circ e=s_1\sqcup s_2`$, and the right-hand side is $`(s_k\otimes s')(i,j)=s_k(i)s'(j)`$ by definition.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/PairSumNegation.lean#L182-L184)

```lean
lemma homSigns_sum_target (hs : s ∘ e = s₁ ⊕ᵥ s₂ := by exact signs_comp_refl) :
  homSigns s' s ∘ (sumProdDistrib ..).symm.trans
  (e.prodCongr (.refl _)) = homSigns s' s₁ ⊕ᵥ homSigns s' s₂ := by aesop
```
