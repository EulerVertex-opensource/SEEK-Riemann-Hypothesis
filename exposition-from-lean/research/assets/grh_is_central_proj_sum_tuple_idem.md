---
type: lemma
title: "Finite sums of tuple idempotents are central idempotents in the group algebra of a product of finite general linear groups"
status: draft
source:
  kind: note
depends_on: [grh_tuple_idem_orthogonal, grh_is_central_proj_tuple_idem]
uses_definitions: [grh_is_central_proj, grh_tuple_idem]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "isCentralProj_sum_tupleIdem"
  module: "Lib.LocalGL.Green.LabelIdempotents"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/LocalGL/Green/LabelIdempotents.lean"
  lines: "124-125"
---

## Statement

Let $`\iota`$ and $`n`$ be finite index sets, let $`(k_w)_{w \in \iota}`$ be a family of finite fields, and let $`s`$ be a finite set of polynomial tuples $`c = (c_w)_{w \in \iota}`$ with $`c_w \in k_w[X]`$. Then the sum $`\sum_{c \in s} \mathrm{tupleIdem}_n(c)`$ of [tuple idempotents](../definitions/grh_tuple_idem.md) is a [central idempotent](../definitions/grh_is_central_proj.md) in the complex group algebra $`\mathbb{C}[\prod_{w \in \iota} \mathrm{GL}_n(k_w)]`$.

## Proof

Because the family of tuple idempotents consists of pairwise [orthogonal idempotents](../assets/grh_tuple_idem_orthogonal.md), any finite sum $`\sum_{c \in s} \mathrm{tupleIdem}_n(c)`$ is idempotent. Moreover, each summand is central by [centrality of tuple idempotents](../assets/grh_is_central_proj_tuple_idem.md), so their finite sum is also central.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/LocalGL/Green/LabelIdempotents.lean#L124-L125)

```lean
lemma isCentralProj_sum_tupleIdem {s} : IsCentralProj (∑ c ∈ s, tupleIdem (k := k) n c) :=
  ⟨tupleIdem_orthogonal.isIdempotentElem_sum, by simp [(isCentralProj_tupleIdem _).2]⟩
```
