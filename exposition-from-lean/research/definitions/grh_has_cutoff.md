---
type: definition
title: "Existence of a cutoff for a scalar multiplication"
status: draft
depends_on: [grh_is_cutoff]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "HasCutoff"
  module: "Lib.General.Measure.SubgroupIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/SubgroupIntegral.lean"
  lines: "37-38"
  statement_hash: "91c0c2314094"
  proof_hash: "a46e4d746efc"
---

## Statement

Let $`H`$ and $`X`$ be measurable spaces, let $`\nu`$ be a measure on $`H`$, and let $`(h,x)\mapsto h\cdot x`$ be a scalar multiplication of $`H`$ on $`X`$ (an operation $`H\times X\to X`$ with no axioms required). We say that the action of $`H`$ on $`X`$ admits a [cutoff](grh_is_cutoff.md) with respect to $`\nu`$ if there exists a measurable function $`\beta\colon X\to[0,\infty]`$ such that for every $`x\in X`$,

```math
\int_H^{-} \beta(h\cdot x)\,d\nu(h)=1.
```

Here $`\int^{-}`$ is the extended nonnegative Lebesgue integral, defined even for a nonmeasurable integrand. The measurability requirement is on $`\beta`$ itself. The same $`\beta`$ must satisfy the integral identity for every $`x`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/SubgroupIntegral.lean#L37-L38)

```lean
/-- The hypothesis that the action of H, with measure ν, on X admits a cutoff: a measurable
weight with integral one over each orbit. -/
@[to_additive HasAddCutoff] abbrev HasCutoff X [MeasurableSpace X] [SMul H X] := Fact
    (∃ β, IsCutoff (X := X) ν β)
```
