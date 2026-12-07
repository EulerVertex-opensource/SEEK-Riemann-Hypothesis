---
type: lemma
title: "The change in the string map under the two Bessel group actions has degree at least zero"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_group, grh_grade_of, grh_rat_coord_matrix, grh_string_map, grh_graded_blocks, grh_agree_with_one_on, grh_graded_gram, grh_to_rat_coords]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasDegreeGe_zero_mul_stringMap_mul_sub"
  module: "Lib.Weil.Periods.DegreeOfT"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeOfT.lean"
  lines: "28-33"
  statement_hash: "f0d53bb3a0cd"
  proof_hash: "b1be7cc159d6"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota,\iota',X,X'`$ be finite sets, let $`s\in\mathbb N`$ and $`N\in E`$, and let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$ be sign functions. Take Hermitian spaces with a chosen adelic point $`V`$ for $`(E,\iota,\varepsilon)`$ and $`V'`$ for $`(E,\iota',\varepsilon')`$, with a grading $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and a grading $`Y'`$ of $`V'`$ with parameters $`(N,X',s')`$, where $`s'=\max(s-1,0)`$. Write $`w=\mathrm{gr}_Y`$ and $`w'=\mathrm{gr}_{Y'}`$ for their [grades](../definitions/grh_grade_of.md). Each grade function is zero on its $`X`$ or $`X'`$ indices and is $`m-1-2i`$, computed in $`\mathbb Z`$, at string index $`i`$ in a string of length $`m`$.

For every $`g\in G(E,\varepsilon)`$ and $`\delta\in G(E,\varepsilon')`$, suppose $`g\in B_Y`$ and $`\delta\in B_{Y'}`$, the [Bessel subgroups](../definitions/grh_bessel_group.md) of the two gradings. Put $`A=M_V(g)`$ and $`C=M_{V'}(\delta)`$, the [matrices in rational coordinates](../definitions/grh_rat_coord_matrix.md), and let $`T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). Then $`C(TA)-T`$, a matrix over the adele ring $`\mathbb A_E`$ with rows indexed by $`\iota'`$ and columns by $`\iota`$, has degree at least zero for the weights $`(w',w)`$. That is, for every $`b\in\iota'`$ and $`a\in\iota`$ with $`w'(b)< w(a)`$,

```math
\bigl(C(TA)-T\bigr)_{ba}=0.
```

## Proof

Use the two grading bijections to label the rows and columns by the disjoint unions $`X\sqcup\{0,\ldots,s-1\}`$ and $`X'\sqcup\{0,\ldots,s'-1\}`$. Reindexing in this way preserves matrix multiplication because it bijectively reindexes each finite sum. By the definitions of $`\mathsf T_{Y,Y'}`$ and of the [reindexed block-diagonal matrix](../definitions/grh_graded_blocks.md), an entry $`T_{kj}`$ can be nonzero only when $`k`$ and $`j`$ are string indices with the same numerical label. For such a pair the target string is nonempty, so $`s'=s-1`$ also as an integer, and $`w'(k)=w(j)-1`$.

We first record two consequences of Bessel membership. Let $`M`$ be either $`A`$ or $`C`$, and let $`u`$ be the corresponding grade function. Write $`I_{ij}`$ for the identity matrix entry. If $`j`$ is a string index with $`u(j)\ge 0`$, then $`M_{ij}=I_{ij}`$ whenever $`u(i)\le u(j)`$. This follows from the definition of the Bessel subgroup through the [subgroup agreeing with the identity on a relation](../definitions/grh_agree_with_one_on.md), since the column threshold for a string index is zero. The same rule applies to $`M^{-1}`$. Indeed, the Bessel group is a subgroup, and the rational-coordinate map takes the inverse of the group element to the inverse matrix.

There is also a row rule. If $`i`$ is a string index with $`u(i)\le 0`$, then $`M_{ij}=I_{ij}`$ whenever $`u(j)\ge u(i)`$. To prove it, let $`J`$ be the corresponding adelic Gram matrix. By the Gram identity required of the grading and the definition of the [graded Gram matrix](../definitions/grh_graded_gram.md), there is an involution $`i\mapsto i^*`$ on the indices that fixes the indices off the string and reverses the string. It satisfies $`u(i^*)=-u(i)`$. The only nonzero entry in column $`i`$ of $`J`$ is $`d_i=J_{i^*,i}`$, which is $`1`$ or the adelic image of $`-N`$. Both are units, since $`N\ne 0`$ by the grading. The rational-coordinate matrix is unitary for $`J`$ by the [change to rational coordinates](../definitions/grh_to_rat_coords.md), so $`JM=(M^{-1})^{\mathrm H}J`$. The $`(i^*,j)`$ entry gives

```math
d_i M_{ij}=\overline{(M^{-1})_{j^*,i^*}}\,d_j.
```

Here $`i^*`$ is a string index of nonnegative grade and $`u(j^*)\le u(i^*)`$. The column rule for $`M^{-1}`$ makes the right-hand side zero if $`j\ne i`$, and equal to $`d_i`$ if $`j=i`$. Cancellation gives the row rule.

Now fix $`a,b`$ with $`q=w'(b)< p=w(a)`$. If $`p>0`$, then $`a`$ is a string index. By the column rule for $`A`$, any nonzero entry $`A_{ja}`$ has $`w(j)\ge p`$. By the support of $`T`$, the column $`(TA)_{\cdot a}`$ is therefore supported on target string indices of grade at least $`p-1\ge 0`$. The column rule for $`C`$ gives $`C_{bk}=I_{bk}`$ for every index $`k`$ in that support, because $`q\le p-1\le w'(k)`$. Consequently $`(C(TA))_{ba}=(TA)_{ba}`$. In the sum for $`(TA)_{ba}`$, every nonzero $`T_{bj}`$ requires $`w(j)=q+1\le p`$, so the column rule for $`A`$ reduces that sum to $`T_{ba}`$.

If $`p\le 0`$, then $`q<0`$ and $`b`$ is a string index. For every $`k`$ with $`w'(k)\le q`$, any nonzero $`T_{kj}`$ requires a source string index $`j`$ with $`w(j)=w'(k)+1\le q+1\le p\le 0`$. The row rule for $`A`$ gives $`A_{ja}=I_{ja}`$ in every such term. Thus $`(TA)_{ka}=T_{ka}`$ for all $`k`$ with $`w'(k)\le q`$. In particular, if $`w'(k)< q`$, this entry is zero because a nonzero $`T_{ka}`$ would force $`w'(k)=p-1\ge q`$. For the remaining indices $`k`$, with $`w'(k)\ge q`$, the row rule for $`C`$ gives $`C_{bk}=I_{bk}`$. The finite sum for $`(C(TA))_{ba}`$ therefore equals $`(TA)_{ba}=T_{ba}`$.

These arguments apply also when either string is empty, since the support condition for $`T`$ then makes $`T`$ zero. Thus every entry required by the degree condition vanishes.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeOfT.lean#L28-L33)

```lean
/-- Let s' = s − 1. For g in `Grading.besselGroup` of Y and δ in that of Y', the map δTg − T has
degree at least 0, where T = `Grading.stringMap` and δ, g are read in rational coordinates. -/
lemma Grading.hasDegreeGe_zero_mul_stringMap_mul_sub {g δ} :
    g ∈ Y.besselGroup → δ ∈ Y'.besselGroup → HasDegreeGe Y'.gradeOf Y.gradeOf 0
  (V'.ratCoordMatrix δ * (Y.stringMap Y' * V.ratCoordMatrix g) - Y.stringMap Y') := by
  simp [reindex_equiv Y.indexEquiv, reindex_equiv Y'.indexEquiv]
  repeat' first | intro _ | constructor | grind [Finset.sum_eq_zero] | rw
    [Fintype.sum_eq_single ‹_›]
```
