---
type: definition
title: "Integer grade of a basis index"
status: draft
depends_on: [grh_space_2, grh_grading_2, grh_graded_gram, grh_graded_blocks]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.gradeOf"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "44-44"
  statement_hash: "d593910a37fe"
  proof_hash: "506fce4801bd"
uses_definitions: []
---

## Statement

Let $`X`$ be a set, let $`\iota`$ be a finite set, and let $`s\in\mathbb N`$. Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Fix $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`N\in E`$. Let $`V`$ be a [space](grh_space_2.md) with index set $`\iota`$ and signs $`\varepsilon`$. Its data are a matrix $`J=J_V`$ over $`E`$ and an invertible matrix $`x`$ over the adeles of $`E`$, both indexed by $`\iota`$, with $`x^*(J\text{ mapped entrywise to the adeles})x`$ equal to the diagonal matrix that is $`\mathrm{diag}(\varepsilon)`$ at every infinite place and the identity at the finite adeles.

Let $`Y`$ be a [grading](grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. It consists of a bijection $`e_Y\colon X\sqcup\{0,\dots,s-1\}\to\iota`$, the required equality $`J=J_{e_Y,N}`$, the required conditions $`N\ne0`$ and $`\overline N=N`$, and an element $`c\in E`$ for which $`c\ne0`$ and $`\overline c=c`$ are required. Here the bar denotes the field involution. The [graded Gram matrix](grh_graded_gram.md) $`J_{e_Y,N}`$ is the [reindexed block-diagonal matrix](grh_graded_blocks.md) $`I_X\oplus_{e_Y,e_Y}B`$ formed with $`e_Y`$ as both index bijections, the identity $`I_X`$ on $`X`$, and the string block $`B`$ whose $`(j,k)`$ entry is $`-N`$ if $`j=k`$ and $`j+k=s-1`$, is $`1`$ if $`j\ne k`$ and $`j+k=s-1`$, and is $`0`$ otherwise. We identify $`X`$ and $`\{0,\dots,s-1\}`$ with the two summands of the disjoint union.

For each $`i\in\iota`$, we write $`\mathrm{gr}_Y(i)`$ for the grade of $`i`$, defined by

```math
\mathrm{gr}_Y(i)=
\begin{cases}
0 & \text{if }e_Y^{-1}(i)=u\in X,\\
s-1-2j
& \text{if }e_Y^{-1}(i)=j\in\{0,\dots,s-1\}.
\end{cases}
```

The string formula uses integer arithmetic, with $`s`$ and $`j`$ viewed in $`\mathbb Z`$. When $`s=0`$, the string summand is empty and every index has grade $`0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L44-L44)

```lean
/-- The grade of a basis index of V: 0 on the indices of X, and s − 1 − 2i on the i-th vector of
the string (0 ≤ i < s). -/
@[local simp] def gradeOf i := ((Y.indexEquiv.symm i).elim 0 (s - 1 - 2 * ·.1) : ℤ)
```
