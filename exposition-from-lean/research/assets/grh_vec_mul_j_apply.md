---
type: lemma
title: "Row-vector multiplication by the graded Gram matrix"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_to_adele_2, grh_string_reversal, grh_graded_gram, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.vecMul_J_apply"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "84-86"
  statement_hash: "5a6dc0d18c74"
  proof_hash: "edafdfcc83a6"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, and let $`\iota\colon E\to\mathbb A_E`$ be its [diagonal adelic embedding](../definitions/grh_to_adele_2.md). Let $`I`$ and $`X`$ be finite index sets, let $`s\in\mathbb N`$, let $`\varepsilon\colon I\to\mathbb Z^\times`$, and let $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ with index set $`I`$, signs $`\varepsilon`$ and Gram matrix $`J=J_V`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$ and indexing bijection $`e=e_Y\colon X\sqcup\{0,\dots,s-1\}\to I`$. Write $`J_{e,N}`$ for the [graded Gram matrix](../definitions/grh_graded_gram.md), the matrix over $`E`$ whose $`X`$-block is the identity, whose mixed blocks are zero, and whose string entry at row $`i`$ and column $`j`$ is $`-N`$ if $`i=j=s-1-j`$, $`1`$ if $`i=s-1-j`$ and $`i\ne j`$, and $`0`$ otherwise. Let the [string reversal](../definitions/grh_string_reversal.md) $`\mathrm{rev}_Y`$ fix the indices from $`X`$ and send the index $`e(j)`$ of the string position $`j`$ to $`e(s-1-j)`$. The string block and the reversal rule on string indices are vacuous when $`s=0`$.

For every row vector $`y\colon I\to\mathbb A_E`$ and every $`a\in I`$,

```math
\bigl(y\,\iota(J)\bigr)_a=y\bigl(\mathrm{rev}_Y(a)\bigr)\,\iota\bigl((J_{e,N})_{\mathrm{rev}_Y(a),a}\bigr),
```

where $`\iota(J)`$ means entrywise application of $`\iota`$.

## Proof

Since $`J=J_{e,N}`$, column $`a`$ of $`J`$ is supported in the single row $`\mathrm{rev}_Y(a)`$, as the identity block, the zero mixed blocks and the antidiagonal string block all have this shape. Hence the sum $`\sum_{b\in I}y(b)\,\iota(J_{b,a})`$ reduces to its term at $`b=\mathrm{rev}_Y(a)`$, as $`\iota(0)=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L84-L86)

```lean
lemma Grading.vecMul_J_apply y : ∀ a, (y ᵥ* V.J.map toAdele) a =
  y (Y.stringReversal a) * gradedGram Y.indexEquiv N (Y.stringReversal a) a := by
  simp [Y.2, gradedGram, vecMul_apply_eq_sum, reindex_equiv Y.indexEquiv, apply_ite toAdele]
```
