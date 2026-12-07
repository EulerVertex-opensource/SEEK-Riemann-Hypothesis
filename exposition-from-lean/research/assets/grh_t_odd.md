---
type: lemma
title: "Oddness of the parameter $t$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_data_t, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.t_odd"
  module: "New.Data.Magnitudes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Magnitudes.lean"
  lines: "205-205"
  statement_hash: "87f40f077caa"
  proof_hash: "62aa9066d81a"
---

## Statement

For every [admissible parameter pair](../definitions/grh_parameters_2.md) $`P`$ and every [admissible datum](../definitions/grh_data_2.md) $`D`$ over $`P`$, with row rank $`r`$, the [natural number](../definitions/grh_data_t.md) $`t`$ of $`D`$, $`t=5r`$, is odd.

## Proof

By the definition of admissible data, there is an $`e\in\mathbb N`$ such that $`r=3^{e+1}`$. Every power $`3^n`$ with $`n\in\mathbb N`$ has the form $`2k+1`$ for some $`k\in\mathbb N`$. For $`n=0`$, take $`k=0`$. If $`3^n=2k+1`$, then $`3^{n+1}=3(2k+1)=2(3k+1)+1`$, giving the induction step. Applying this to $`n=e+1`$ gives $`r=2k+1`$ for some $`k\in\mathbb N`$. By the definition of $`t`$,

```math
t=5(2k+1)=2(5k+2)+1.
```

Thus $`5k+2`$ is a natural-number witness to the oddness of $`t`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Magnitudes.lean#L205-L205)

```lean
lemma t_odd : Odd D.t := by grind
```
