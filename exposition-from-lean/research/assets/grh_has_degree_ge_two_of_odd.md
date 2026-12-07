---
type: lemma
title: "An odd-length grading string forces unipotent matrices to raise grades by at least two"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_unipotent, grh_grade_of, grh_rat_coord_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasDegreeGe_two_of_odd"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "110-111"
  statement_hash: "6b490c943f54"
  proof_hash: "c85a5f16e59b"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, let $`X`$ be a set, let $`s\in\mathbb N`$, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and let $`N\in E`$. Fix a Hermitian space with a chosen adelic point $`V`$ for $`(E,\iota,\varepsilon)`$ with adelic point $`x`$, a grading $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, and an element $`g\in G(E,\varepsilon)`$ of the adelic unitary group. Write $`w=\mathrm{gr}_Y\colon\iota\to\mathbb Z`$ for the [grade](../definitions/grh_grade_of.md). Under the grading bijection $`X\sqcup\{0,\ldots,s-1\}\simeq\iota`$, the grade is $`0`$ on $`X`$ and $`s-1-2i`$ on string index $`i`$, with the expression evaluated in $`\mathbb Z`$. Let $`M=M_V(g)-I=xgx^{-1}-I`$, where $`M_V`$ is the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md), a matrix over the adele ring of $`E`$.

If $`s`$ is odd and $`g`$ lies in the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$, then for every row index $`b\in\iota`$ and column index $`a\in\iota`$, $`w(b)< w(a)+2`$ implies $`M_{ba}=0`$.

## Proof

For $`s=2k+1`$ every grade is even, being $`0`$ on $`X`$ and $`2(k-i)`$ at string index $`i`$, so $`w(b)< w(a)+2`$ forces $`w(b)< w(a)+1`$. Membership in $`N_Y`$ means that $`M`$ has degree at least $`1`$ for the weights $`(w,w)`$, so $`M_{ba}=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L110-L111)

```lean
lemma hasDegreeGe_two_of_odd : Odd s → g ∈ Y.unipotent → HasDegreeGe Y.gradeOf Y.gradeOf 2
  (V.ratCoordMatrix g - 1) := by simp [reindex_equiv Y.indexEquiv]; grind
```
