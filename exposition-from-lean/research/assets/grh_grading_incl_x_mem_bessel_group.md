---
type: lemma
title: "The definite unitary factor maps into the Bessel subgroup"
status: draft
source:
  kind: note
depends_on: [grh_mem_bessel_group_iff_sub_one, grh_rat_coord_matrix_incl_x]
uses_definitions: [grh_grading_2, grh_bessel_group]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Grading.inclX_mem_besselGroup"
  module: "Lib.Weil.Periods.DegreeAndUnipotent"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/DegreeAndUnipotent.lean"
  lines: "121-121"
---

## Statement

Let $`Y`$ be a [grading](../definitions/grh_grading_2.md) of a Hermitian space $`V=(J,x)`$ with chosen adelic point $`x`$ over a CM field $`E`$ with a chosen CM type. Write $`\iota`$ for the finite index set of $`V`$ and $`X`$ for the finite index set of the definite summand. Let $`a`$ be an arbitrary element of the definite adelic unitary group $`G(E,\mathbf{1}_X)`$, where $`\mathbf{1}_X`$ is the constant sign $`1`$ on $`X`$. In rational coordinates, the definite-factor inclusion $`i_Y(a)`$ acts by $`a`$ on the $`X`$-summand and by the identity on the string. Then $`i_Y(a)`$ belongs to the [Bessel subgroup](../definitions/grh_bessel_group.md) $`B_Y`$.

## Proof

By the [entrywise membership criterion](../assets/grh_mem_bessel_group_iff_sub_one.md), a tested column from $`X`$ would have to have grade at least $`1`$. Each index from $`X`$ has grade $`0`$, so every tested column is a string column. By the [rational-coordinate block formula](../assets/grh_rat_coord_matrix_incl_x.md), reindexing by $`Y.\mathrm{indexEquiv}`$ gives a block diagonal matrix with the adelic matrix of $`a`$ on $`X`$ and the identity on the string. Thus every string column of $`V.\mathrm{ratCoordMatrix}(Y.\mathrm{inclX}(a)) - 1`$ is zero, giving all the entrywise equalities required for membership.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/DegreeAndUnipotent.lean#L121-L121)

```lean
lemma inclX_mem_besselGroup a : Y.inclX a ∈ Y.besselGroup := by simp [reindex_equiv Y.indexEquiv]
```
