---
type: lemma
title: "A unit string-map entry one grade higher"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_grade_of, grh_string_map, grh_agrees_with_t, grh_space_2, grh_grading_2, grh_graded_blocks, grh_to_adele_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.exists_gradeOf_succ_isUnit_stringMap"
  module: "Lib.Weil.Periods.UnfoldingStep"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/UnfoldingStep.lean"
  lines: "65-69"
  statement_hash: "a3d4dd9a9d37"
  proof_hash: "8a79ce3c6fd2"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and write $`\mathbb A_E`$ for its adele ring. Let $`\iota,\iota',X'`$ be finite index sets, let $`X`$ be an index set, and take $`s\in\mathbb N`$, $`N\in E`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and $`\varepsilon'\colon\iota'\to\mathbb Z^\times`$. Let $`V`$ and $`V'`$ be [spaces](../definitions/grh_space_2.md) over $`E`$ with index sets $`\iota`$ and $`\iota'`$ and signs $`\varepsilon`$ and $`\varepsilon'`$, respectively. Take [gradings](../definitions/grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$ and $`Y'`$ of $`V'`$ with parameters $`(N,X',s')`$, where $`s'=\max(s-1,0)`$.

Write $`e`$ and $`e'`$ for their indexing bijections from $`X\sqcup\{0,\ldots,s-1\}`$ and $`X'\sqcup\{0,\ldots,s'-1\}`$ to $`\iota`$ and $`\iota'`$, respectively. Write $`\mathrm{gr}_Y`$ and $`\mathrm{gr}_{Y'}`$ for their integer-valued [grades](../definitions/grh_grade_of.md). For either grading of length $`r`$, the grade is $`0`$ on the left summand and $`r-1-2j`$ at position $`j`$ in the string. Let $`\mathsf T=\mathsf T_{Y,Y'}`$ be the [string map](../definitions/grh_string_map.md). This is the $`\iota'\times\iota`$ matrix over $`\mathbb A_E`$ whose only potentially nonzero entries are $`\mathsf T(e'(j),e(j))`$, with $`j`$ in both string summands, at positions $`j`$ shared by the two strings. Such an entry is the image under the diagonal embedding $`E\to \mathbb A_E`$ of the product of two factors. The first is $`1`$ if the equivalence ‘$`s`$ is odd if and only if $`2j+1< s`$’ holds, and $`c_Y`$ otherwise. The second is $`-N`$ if $`2j+1=s`$, and $`1`$ otherwise. Here $`c_Y`$ is the scalar supplied by $`Y`$.

For every $`k\in\iota'`$ satisfying $`\mathrm{gr}_{Y'}(k)\ge 0`$ when $`e'^{-1}(k)`$ is in the right summand and $`\mathrm{gr}_{Y'}(k)\ge 1`$ when it is in the left summand, there exists $`a\in\iota`$ with $`\mathrm{gr}_Y(a)=\mathrm{gr}_{Y'}(k)+1`$ and $`\mathsf T(k,a)\in \mathbb A_E^\times`$. This same $`a`$ has the following property. For every matrix $`w\in \mathbb A_E^{\iota'\times\iota}`$ satisfying $`w(b,d)=\mathsf T(b,d)`$ for all $`b\in\iota'`$ and $`d\in\iota`$ with $`0<\mathrm{gr}_Y(d)`$ and $`\mathrm{gr}_{Y'}(b)<\mathrm{gr}_Y(d)`$, and every $`m\colon\iota'\to \mathbb A_E`$ satisfying $`m(l)=0`$ whenever $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(k)`$, one has

```math
\sum_{l\in\iota'} m(l)\,w(l,a)=m(k)\,\mathsf T(k,a).
```

## Proof

Fix an admissible $`k`$. By the definition of the grade, every index in the left summand of $`e'`$ has grade $`0`$, whereas the hypothesis would require grade at least $`1`$ there. Thus $`k=e'(j)`$ for some string position $`0\le j< s'`$ and $`\mathrm{gr}_{Y'}(k)\ge0`$. In particular $`s'>0`$, so $`s\ge2`$ and $`s'=s-1`$. For $`s=0`$ or $`s=1`$, the right summand is empty and there is no admissible $`k`$.

Since $`j< s'< s`$, take $`a=e(j)`$ using the same position in the longer string. By the definition of the grade, with arithmetic in $`\mathbb Z`$,

```math
\mathrm{gr}_Y(a)=s-1-2j=(s'-1-2j)+1=\mathrm{gr}_{Y'}(k)+1>0.
```

Unfolding the definitions of the string map and of the [reindexed block-diagonal matrix](../definitions/grh_graded_blocks.md) shows that the column at $`a`$ vanishes at every row in the left summand of $`e'`$ and at every string row whose position differs from $`j`$. Since $`e'`$ is a bijection, $`k`$ is the sole row at position $`j`$. At that row the matching-position condition holds. Also $`\mathrm{gr}_Y(a)>0`$ gives $`2j+1< s`$, so the second factor in the entry formula is $`1`$ and the first is $`1`$ for odd $`s`$ and $`c_Y`$ for even $`s`$. Both are nonzero in $`E`$ because the grading requires $`c_Y\ne0`$. They therefore have multiplicative inverses in $`E`$. The [diagonal embedding](../definitions/grh_to_adele_2.md), a unital ring homomorphism, sends each such scalar and its inverse to elements whose product is $`1`$, proving that $`\mathsf T(k,a)`$ is a unit of $`\mathbb A_E`$.

Now fix any $`w`$ and $`m`$ satisfying the stated conditions. If $`\mathrm{gr}_{Y'}(l)>\mathrm{gr}_{Y'}(k)`$, the summand at $`l`$ vanishes by the condition on $`m`$. If $`\mathrm{gr}_{Y'}(l)\le \mathrm{gr}_{Y'}(k)`$, then $`\mathrm{gr}_{Y'}(l)<\mathrm{gr}_Y(a)`$, so the condition that $`w`$ [agrees](../definitions/grh_agrees_with_t.md) with $`\mathsf T`$ above positive grades gives $`w(l,a)=\mathsf T(l,a)`$. In this case the summand vanishes for $`l\ne k`$ by the column calculation, and at $`k`$ it equals $`m(k)\mathsf T(k,a)`$. The finite sum therefore reduces to the single term at $`k`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/UnfoldingStep.lean#L65-L69)

```lean
/-- Let s = s' + 1, and k a string index of Y' of grade ≥ 0. Some index a of Y one grade higher and
adelic unit t give m·(w e_a) = m_k t whenever w satisfies `Grading.AgreesWithT` and m vanishes in
grades above that of k. -/
lemma Grading.exists_gradeOf_succ_isUnit_stringMap : ∀ k, ite (Y'.indexEquiv.symm k).isRight 0 1 ≤
  Y'.gradeOf k → ∃ a, Y.gradeOf a = Y'.gradeOf k + 1 ∧ IsUnit (Y.stringMap Y' k a) ∧ ∀ {w},
  Y.AgreesWithT Y' w → ∀ m, (∀ l, Y'.gradeOf l ≤ Y'.gradeOf k ∨ m l = 0) → m ⬝ᵥ (w · a) =
  m k * Y.stringMap Y' k a := by simpa [reindex_equiv Y.indexEquiv, reindex_equiv Y'.indexEquiv,
  stringMap, dotProduct] using fun k _ ↦ ⟨⟨k, by lia⟩, by grind [sum_eq_single k]⟩
```
