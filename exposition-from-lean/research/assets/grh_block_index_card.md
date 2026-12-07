---
type: lemma
title: "Cardinality of the block index type"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_block_index, grh_equiv_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "BlockIndex.card"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "248-249"
  statement_hash: "f0365667c426"
  proof_hash: "cb00cf3c0fac"
---

## Statement

Let $`S`$ and $`T`$ be finite sets, and let $`j\in\mathbb N`$. Write $`B_j=S\sqcup T^{\sqcup j}`$ for the [iterated disjoint union](../definitions/grh_block_index.md), so that $`B_0=S`$ and $`B_{k+1}=B_k\sqcup T`$, where $`\sqcup`$ denotes disjoint union. Then

```math
|B_j|=|S|+j\,|T|.
```

## Proof

Let $`I_j=\mathrm{Fin}(j)=\{i\in\mathbb N:i< j\}`$. Applying the [chosen bijection for iterated disjoint unions](../definitions/grh_equiv_sum.md) to the identity bijection on $`S`$ gives a bijection $`e_j`$ from $`B_j`$ to $`S\sqcup(I_j\times T)`$. Thus the two sets have the same cardinality. The two summands are disjoint, so their cardinalities add. For each of the $`j`$ choices of $`i\in I_j`$, the pairs whose first coordinate is $`i`$ form a copy of $`T`$. These copies are disjoint, so the product has cardinality $`j|T|`$. When $`j=0`$, the product is empty and contributes zero. Hence $`|B_j|=|S|+j|T|`$ for every $`j\in\mathbb N`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L248-L249)

```lean
@[simp] lemma _root_.BlockIndex.card : Fintype.card (BlockIndex S T j) = Fintype.card S + j *
  Fintype.card T := by simp [Fintype.card_congr (BlockIndex.equivSum (.refl _) j)]
```
