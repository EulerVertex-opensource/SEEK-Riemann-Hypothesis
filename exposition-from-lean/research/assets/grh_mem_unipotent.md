---
type: lemma
title: "Unipotent subgroup membership and degree in rational coordinates"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_unipotent, grh_grade_of, grh_rat_coord_matrix]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.mem_unipotent"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "106-107"
  statement_hash: "f27afb9506eb"
  proof_hash: "9adb877f07b3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set, $`X`$ a set, $`s\in\mathbb N`$, $`\varepsilon:\iota\to\mathbb Z^\times`$, and $`N\in E`$. Let $`V=(J,x)`$ be a Hermitian space with a chosen adelic point for $`(E,\iota,\varepsilon)`$, let $`Y`$ be a grading of $`V`$ with parameters $`(N,X,s)`$, and let $`g\in G(E,\varepsilon)`$, the adelic unitary group for the form $`\mathrm{diag}(\varepsilon)`$ at the infinite places and the identity at the finite places. Write $`w=\mathrm{gr}_Y:\iota\to\mathbb Z`$ for the [grade](../definitions/grh_grade_of.md) and let $`M=M_V(g)=xgx^{-1}`$ be the [matrix](../definitions/grh_rat_coord_matrix.md) of $`g`$ in rational coordinates, with entries in the adele ring $`\mathbb A_E`$. Then, for the [unipotent subgroup](../definitions/grh_unipotent.md) $`N_Y`$,
```math
g\in N_Y\quad\Longleftrightarrow\quad M-I\text{ has degree at least }1\text{ for the weights }(w,w).
```
The degree condition means that for every row $`i\in\iota`$ and every column $`k\in\iota`$, $`(M-I)_{ik}=0`$ whenever $`w(i)< w(k)+1`$, or equivalently whenever $`w(i)\leq w(k)`$.

## Proof

By definition, $`N_Y`$ is the inverse image under $`M_V`$ of the matrices agreeing with the identity at the positions $`(i,k)`$ with $`-w(i)\ge-w(k)`$, that is $`w(i)\le w(k)`$, which for integers is $`w(i)< w(k)+1`$. This is the degree condition for $`M-I`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L106-L107)

```lean
/-- g lies in the unipotent group `Grading.unipotent` if and only if its matrix in rational
coordinates, minus 1, has degree at least 1: the entry (i, k) vanishes whenever grade(i) ≤
grade(k). -/
@[simp] lemma mem_unipotent : g ∈ Y.unipotent ↔
  HasDegreeGe Y.gradeOf Y.gradeOf 1 (V.ratCoordMatrix g - 1) := forall₂_congr (by simp)
```
