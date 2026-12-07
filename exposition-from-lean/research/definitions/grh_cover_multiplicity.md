---
type: definition
title: "Cover multiplicity of a point by subgroup translates"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "coverMultiplicity"
  module: "New.Seesaw.IntegralAsCosetSum"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IntegralAsCosetSum.lean"
  lines: "17-17"
  statement_hash: "f028e6b28f38"
  proof_hash: "e4a42ac05050"
---

## Statement

Let $`H`$ be a group, let $`S,A,J\le H`$, let $`T`$ be a finite subset of the left coset space $`H/J`$, and let $`t\in H/J`$. The group $`H`$ acts on $`H/J`$ by left multiplication, so $`r\cdot(hJ)=(rh)J`$. We write $`\mathrm{mult}_{S,A}(T,t)`$ for the cover multiplicity

```math
\mathrm{mult}_{S,A}(T,t)
=\#\bigl(\{r(S\cap A)\mid r\in S,\ r^{-1}\cdot t\in T\}\bigr).
```

Here $`r(S\cap A)`$ is a left coset in $`S/(S\cap A)`$. The condition $`r^{-1}\cdot t\in T`$ is equivalent to $`t\in r\cdot T`$. Each coset with at least one representative satisfying this condition is counted once. The cardinality $`\#`$ is the number of elements for a finite set, including zero for the empty set, with the convention that it is zero for an infinite set.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IntegralAsCosetSum.lean#L17-L17)

```lean
/-- The number of cosets r(S ∩ A) in S with t in the translate rT, counted as zero if infinite. -/
noncomputable def coverMultiplicity t := (mk (s := A.subgroupOf S) '' {r | r⁻¹ • t ∈ T}).ncard
```
