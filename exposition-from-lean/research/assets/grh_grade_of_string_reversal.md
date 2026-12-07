---
type: lemma
title: "String reversal negates the grade"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_grade_of, grh_string_reversal, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.gradeOf_stringReversal"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "76-77"
  statement_hash: "6eb33db314ea"
  proof_hash: "d9dc7b63408f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite set, $`X`$ a set, $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$, with indexing bijection $`e\colon X\sqcup\{0,\dots,s-1\}\to\iota`$. Write $`\mathrm{gr}_Y\colon\iota\to\mathbb Z`$ for the [grade](../definitions/grh_grade_of.md), which is zero on the $`X`$ summand and is $`s-1-2a`$ on the string index $`a`$, with the grade computed in $`\mathbb Z`$. Let $`\mathrm{rev}_Y\colon\iota\to\iota`$ be [string reversal](../definitions/grh_string_reversal.md), which fixes the indices from $`X`$ and sends the index of $`a`$ in the string to the index of $`s-1-a`$. Then for every $`i\in\iota`$,
```math
\mathrm{gr}_Y(\mathrm{rev}_Y(i))=-\mathrm{gr}_Y(i).
```

## Proof

On indices from $`X`$ both sides are $`0`$. At the string index $`a`$, the reversed index is $`s-1-a`$, and $`s-1-2(s-1-a)=-(s-1-2a)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L76-L77)

```lean
@[simp] lemma Grading.gradeOf_stringReversal : ∀ i,
  Y₁.gradeOf (Y₁.stringReversal i) = -Y₁.gradeOf i := by simp +arith [reindex_equiv Y₁.indexEquiv]
```
