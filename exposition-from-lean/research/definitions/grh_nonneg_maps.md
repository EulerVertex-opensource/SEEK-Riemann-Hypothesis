---
type: definition
title: "Additive subgroup of rational matrices of nonnegative degree"
status: draft
depends_on: [grh_grade_of, grh_space_2, grh_grading_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Grading.nonnegMaps"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "37-38"
  statement_hash: "c58b51e58652"
  proof_hash: "9b68f0542041"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type, so that each infinite place has a chosen complex embedding inducing that place. Let $`\iota`$ be a finite index set and $`\iota'`$ and $`X`$ be arbitrary sets. Fix $`s\in\mathbb N`$, a sign function $`\varepsilon\colon\iota\to\mathbb Z^\times`$, an element $`N\in E`$, a [space](grh_space_2.md) $`V`$ over $`E`$ with index set $`\iota`$ and signs $`\varepsilon`$, a [grading](grh_grading_2.md) $`Y`$ of $`V`$ with parameters $`(N,X,s)`$, and a target weight function $`d\colon\iota'\to\mathbb Z`$.

Write $`\mathbb A_E`$ for the product of one copy of $`\mathbb C`$ per infinite place and the finite adele ring of $`E`$. Let $`R=\mathrm{Mat}_{\iota'\times\iota}(E)`$ be the additive group of rational adelic matrices: the $`\iota'\times\iota`$ matrices over $`\mathbb A_E`$ in the image of the entrywise diagonal embedding from matrices over $`E`$. The [grade](grh_grade_of.md) $`\mathrm{gr}_Y(a)`$ of a column index $`a\in\iota`$ is determined by the grading bijection $`X\sqcup\{0,\ldots,s-1\}\simeq\iota`$. It is $`0`$ on the $`X`$ summand and $`s-1-2i`$ on the string index $`i\in\{0,\ldots,s-1\}`$, with the arithmetic taken in $`\mathbb Z`$.

We write $`\mathcal M^{\ge0}_{Y,d}`$ for the additive subgroup of rational matrices of nonnegative degree, with underlying set

```math
\mathcal M^{\ge0}_{Y,d}=\{W\in R\mid \forall b\in\iota'\;\forall a\in\iota,\quad d(b)<\mathrm{gr}_Y(a)\ \Longrightarrow\ W_{ba}=0\}.
```

When $`d(b)=\mathrm{gr}_Y(a)`$, the degree condition imposes no restriction on that entry. The subgroup contains the zero matrix and is closed under entrywise addition and negation. At every position where vanishing is required, these properties follow from $`0+0=0`$ and $`-0=0`$ in $`\mathbb A_E`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L37-L38)

```lean
/-- For a grading d of the target indices, the additive group of rational matrices whose entry
(b, a) vanishes whenever d(b) is less than the grade of a. -/
def Grading.nonnegMaps : AddSubgroup
  (ratMatrices E ι' ι) := by use! {w | HasDegreeGe d Y.gradeOf 0 w.1} <;> simp_all [HasDegreeGe]
```
