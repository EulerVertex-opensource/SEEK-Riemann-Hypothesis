---
type: lemma
title: "Block number zero characterizes the first block"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_block_number, grh_first_block, grh_block_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "blockNumber_eq_zero"
  module: "New.Seesaw.GradingsOfY"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/GradingsOfY.lean"
  lines: "69-70"
  statement_hash: "9a961c9ca3bc"
  proof_hash: "cfe68c19fb9c"
---

## Statement

Let $`R`$ and $`T`$ be arbitrary sets. For every $`j\in\mathbb N`$ and every $`i\in R\sqcup T^{\sqcup j}`$, the [block number](../definitions/grh_block_number.md) $`\mathrm{blk}_j(i)`$ is zero in $`\mathrm{Fin}(j+1)=\{0,\ldots,j\}`$ if and only if $`i`$ lies in the image of the [first-block embedding](../definitions/grh_first_block.md) $`\iota_j\colon R\hookrightarrow R\sqcup T^{\sqcup j}`$. Here the [iterated disjoint union](../definitions/grh_block_index.md) $`R\sqcup T^{\sqcup j}`$ starts at $`R`$ for $`j=0`$ and is extended at each successor by taking the disjoint sum with one new copy of $`T`$ on the right.

## Proof

Write $`B_j=R\sqcup T^{\sqcup j}`$. Fix $`R`$ and $`T`$ and induct on $`j`$, with the claim quantified over all $`i\in B_j`$. For $`j=0`$, we have $`B_0=R`$, $`\mathrm{blk}_0(i)=0`$ for every $`i`$, and $`\iota_0`$ is the identity, so each $`i`$ is in its image with witness $`i`$.

Suppose the equivalence holds at $`j`$. The successor set is $`B_{j+1}=B_j\sqcup T`$, and $`\iota_{j+1}(r)=\mathrm{inl}(\iota_j(r))`$ for every $`r\in R`$. If $`i=\mathrm{inl}(k)`$ for $`k\in B_j`$, then $`\mathrm{blk}_{j+1}(i)`$ is $`\mathrm{blk}_j(k)`$ regarded as an element of $`\mathrm{Fin}(j+2)`$. This inclusion into $`\mathrm{Fin}(j+2)`$ preserves the underlying natural number, so $`\mathrm{blk}_{j+1}(i)=0`$ exactly when $`\mathrm{blk}_j(k)=0`$. By the induction hypothesis this is equivalent to the existence of $`r\in R`$ with $`\iota_j(r)=k`$. By injectivity of the left sum injection, that is equivalent to the existence of $`r\in R`$ with $`\iota_{j+1}(r)=i`$.

If $`i=\mathrm{inr}(t)`$ for $`t\in T`$, then $`\mathrm{blk}_{j+1}(i)`$ is the last element $`j+1`$ of $`\mathrm{Fin}(j+2)`$, whose underlying natural number is $`j+1>0`$. Also, $`i`$ cannot be in the image of $`\iota_{j+1}`$ because every value of $`\iota_{j+1}`$ is in the left summand and the two sum constructors have disjoint images. Thus both sides are false in this case. The two cases exhaust $`B_{j+1}`$, completing the induction.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/GradingsOfY.lean#L69-L70)

```lean
lemma blockNumber_eq_zero {R T} j : ∀ i, @blockNumber R T j i = 0 ↔ i ∈ Set.range
  (BlockIndex.firstBlock j) := j.rec (by tauto) fun _ _ ↦ show ∀ i, _ ↔ ∃ _, Sum.inl _ = i by simpa!
```
