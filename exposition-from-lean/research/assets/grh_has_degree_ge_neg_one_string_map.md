---
type: lemma
title: "The adelic string map has degree at least −1"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_grade_of, grh_string_map, grh_space_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasDegreeGe_neg_one_stringMap"
  module: "Lib.Weil.Periods.DegreeOfT"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeOfT.lean"
  lines: "23-24"
  statement_hash: "016fbd984730"
  proof_hash: "7d9b6f2e5858"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`\iota,\iota'`$ be finite index sets and $`X,X'`$ be sets. Fix $`s\in\mathbb N`$, sign functions $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$, and $`N\in E`$. Put $`t=\max(s-1,0)`$, the truncated subtraction $`s-1`$ in $`\mathbb N`$. Let $`V`$ and $`V'`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,\iota,\varepsilon)`$ and $`(E,\iota',\varepsilon')`$. Given a grading $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',t)`$, write $`w=\mathrm{gr}_Y`$ and $`w'=\mathrm{gr}_{Y'}`$ for their [grades](../definitions/grh_grade_of.md). These integer-valued grades are zero on the $`X`$ and $`X'`$ summands, and equal to $`s-1-2a`$ and $`t-1-2b`$ at string positions $`a\in\{0,\ldots,s-1\}`$ and $`b\in\{0,\ldots,t-1\}`$, respectively, with these grade formulas evaluated in $`\mathbb Z`$.

Let $`T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md), a matrix over the adele ring $`\mathbb A_E`$ with rows indexed by $`\iota'`$ and columns indexed by $`\iota`$. Then for every $`j\in\iota'`$ and $`i\in\iota`$,

```math
w'(j)< w(i)-1\quad\Longrightarrow\quad T_{ji}=0.
```

## Proof

In the coordinates of the grading bijections, the only possibly nonzero entries of $`T`$ lie in the string-to-string block at positions $`(b,a)`$ with $`b=a`$. There $`t=s-1`$, so $`w'(j)=t-1-2b=s-2-2a=w(i)-1`$, and the inequality $`w'(j)< w(i)-1`$ fails.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeOfT.lean#L23-L24)

```lean
lemma Grading.hasDegreeGe_neg_one_stringMap : HasDegreeGe Y'.gradeOf Y.gradeOf (-1)
  (Y.stringMap Y') := by simp [reindex_equiv Y.indexEquiv, reindex_equiv Y'.indexEquiv]; lia
```
