---
type: definition
title: "The imaginary quadratic field attached to the parameters"
status: draft
depends_on: [grh_parameters_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.K"
  module: "New.Data.Different"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Data/Different.lean"
  lines: "64-64"
  statement_hash: "4f932022822f"
  proof_hash: "7d005d079285"
uses_definitions: [grh_quad_field_2]
---

## Statement

Let $`P`$ be a [parameter record](grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ such that $`18480\mid N_0`$, $`d`$ is prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. We write $`K=K(P)`$ for the intermediate field of $`\mathbb C`$ over $`\mathbb Q`$ given by

```math
K(P)=\mathbb Q(i\sqrt d)\subseteq\mathbb C.
```

Here $`\sqrt d`$ is the nonnegative real square root, viewed in $`\mathbb C`$, and $`\mathbb Q(i\sqrt d)`$ is the subfield of $`\mathbb C`$ attached to $`d`$: the smallest subfield of $`\mathbb C`$ containing the canonical image of $`\mathbb Q`$ and the element $`i\sqrt d`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Data/Different.lean#L64-L64)

```lean
/-- The imaginary quadratic field K = ℚ(i√d), as a subfield of ℂ. -/
abbrev K := QuadField P.d
```
