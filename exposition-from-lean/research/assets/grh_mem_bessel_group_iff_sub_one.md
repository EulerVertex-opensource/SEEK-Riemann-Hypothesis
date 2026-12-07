---
type: lemma
title: "Entrywise criterion for membership in the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_bessel_group, grh_grade_of, grh_rat_coord_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.mem_besselGroup_iff_sub_one"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "117-119"
  statement_hash: "d04e35105ec8"
  proof_hash: "09f9580b1c65"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, $`X`$ a set, $`s\in\mathbb N`$, $`\varepsilon\colon\iota\to\mathbb Z^\times`$, and $`N\in E`$. Fix a Hermitian space with a chosen adelic point $`V`$ for $`(E,\iota,\varepsilon)`$, a grading $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, and $`g\in G(E,\varepsilon)`$, the adelic unitary group with form $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the identity form at the finite places.

Write $`e\colon X\sqcup\{0,\ldots,s-1\}\xrightarrow{\sim}\iota`$ for the indexing bijection of $`Y`$. Let $`d(k)=\mathrm{gr}_Y(k)`$ be the integer [grade](../definitions/grh_grade_of.md), which is $`0`$ if $`e^{-1}(k)`$ lies in $`X`$ and $`s-1-2j`$ if $`e^{-1}(k)`$ corresponds to $`j\in\{0,\ldots,s-1\}`$. Define $`t(k)=0`$ if $`e^{-1}(k)`$ lies in the string summand $`\{0,\ldots,s-1\}`$ and $`t(k)=1`$ otherwise. Let $`M=M_V(g)`$ be the [adelic matrix](../definitions/grh_rat_coord_matrix.md) of $`g`$ in rational coordinates and let $`I_\iota`$ be the identity matrix over the adele ring $`\mathbb A_E`$. Then, for the [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$,

```math
g\in B_Y
\quad\Longleftrightarrow\quad
\forall i,k\in\iota,\quad t(k)\le d(k)\ \Longrightarrow\ d(i)\le d(k)\ \Longrightarrow\ (M-I_\iota)_{ik}=0.
```

## Proof

By definition, $`B_Y`$ consists of the $`g`$ whose matrix $`M`$ agrees with the identity at every position $`(i,k)`$ with $`t(k)\le d(k)`$ and $`d(i)\le d(k)`$, and $`M_{ik}=(I_\iota)_{ik}`$ is the same as $`(M-I_\iota)_{ik}=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L117-L119)

```lean
/-- g lies in `Grading.besselGroup` if and only if it fixes each string vector of grade ≥ 0 up to
higher grades: for such an index k, the entry (i, k) of its matrix minus 1 vanishes whenever
grade(i) ≤ grade(k). -/
@[local simp] lemma mem_besselGroup_iff_sub_one : g ∈ Y.besselGroup ↔ ∀ i k,
  ite (Y.indexEquiv.symm k).isRight 0 1 ≤ Y.gradeOf k → Y.gradeOf i ≤
  Y.gradeOf k → (V.ratCoordMatrix g - 1) i k = 0 := forall₂_congr (by simp)
```
