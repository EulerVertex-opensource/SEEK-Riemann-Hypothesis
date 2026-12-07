---
type: lemma
title: "Bessel subgroup elements have degree at least zero in rational coordinates"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_group_iff]
uses_definitions: [grh_bessel_group, grh_grade_of, grh_rat_coord_matrix, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.hasDegreeGe_zero_of_mem_besselGroup"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "104-106"
  statement_hash: "521b7ce4717d"
  proof_hash: "8baffd3b9065"
---

## Statement

Let $`E`$ be a CM number field equipped with a chosen complex embedding inducing each infinite place. Let $`\iota`$ and $`X`$ be finite sets, let $`s\in\mathbb N`$, let $`\varepsilon\colon\iota\to\mathbb Z^\times`$ be a sign function, and let $`N\in E`$. Let $`V`$ be a [space](../definitions/grh_space_2.md) over $`E`$ indexed by $`\iota`$ with signs $`\varepsilon`$, and let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of $`V`$ with parameters $`(N,X,s)`$. Write $`e\colon X\sqcup\{0,\ldots,s-1\}\to\iota`$ for its indexing bijection and $`\mathrm{gr}_Y`$ for its integer-valued [grade function](../definitions/grh_grade_of.md). The grade is zero on indices coming from $`X`$ and is $`s-1-2a`$ on the index coming from $`a\in\{0,\ldots,s-1\}`$, with arithmetic in $`\mathbb Z`$.

Let $`g\in G(E,\varepsilon)`$, where $`G(E,\varepsilon)`$ is the product of the complex unitary groups for $`\mathrm{diag}(\varepsilon)`$ over the infinite places and the finite adelic unitary group for the identity form. If $`g`$ lies in the [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$, then its [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) $`A=M_V(g)\in\mathrm{Mat}_{\iota\times\iota}(\mathbb A_E)`$ satisfies

```math
\forall i,k\in\iota,\qquad \mathrm{gr}_Y(i)<\mathrm{gr}_Y(k)\ \Longrightarrow\ A_{ik}=0.
```

## Proof

If $`\mathrm{gr}_Y(i)<\mathrm{gr}_Y(k)`$, then $`i\ne k`$, and $`i`$ and $`k`$ do not both come from $`X`$, where the grade is $`0`$. The matrix-entry criterion for membership in $`B_Y`$ then gives $`A_{ik}=(I_\iota)_{ik}=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L104-L106)

```lean
lemma Grading.hasDegreeGe_zero_of_mem_besselGroup : g ∈ Y₁.besselGroup →
  HasDegreeGe Y₁.gradeOf Y₁.gradeOf 0
  (V.ratCoordMatrix g) := by simp [mem_besselGroup_iff, reindex_equiv Y₁.indexEquiv]; grind
```
