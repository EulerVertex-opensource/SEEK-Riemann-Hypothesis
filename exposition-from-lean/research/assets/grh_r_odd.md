---
type: lemma
title: "The parameter r of admissible data is odd"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.r_odd"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "27-27"
  statement_hash: "e77d87ecaec8"
  proof_hash: "e4c9393e0eb4"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, the row rank $`r\in\mathbb N`$ of $`D`$ is odd, i.e. there exists $`k\in\mathbb N`$ with $`r=2k+1`$.

## Proof

By the definition of admissible data, there is $`e\in\mathbb N`$ with $`r=3^{e+1}`$. Fix such an $`e`$. We show by induction on $`n`$ that $`3^n`$ is odd. For $`n=0`$, $`3^0=1=2\cdot 0+1`$. For the step, if $`3^n=2a+1`$, then $`3^{n+1}=3(2a+1)=2(3a+1)+1`$, which is odd. Hence $`3^{e+1}`$ is odd, so $`r`$ is odd. No other condition on $`D`$ and no property of $`P`$ is used.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L27-L27)

```lean
lemma r_odd : Odd D.r := by grind [D.r_pow]
```
