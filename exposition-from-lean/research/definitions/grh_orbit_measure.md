---
type: definition
title: "Orbit measure defined by a chosen cutoff"
status: draft
depends_on: [grh_is_cutoff, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "orbitMeasure"
  module: "Lib.General.Measure.SubgroupIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/Measure/SubgroupIntegral.lean"
  lines: "32-33"
  statement_hash: "0498d357f1e4"
  proof_hash: "aa619bb85775"
---

## Statement

Let $`H`$ and $`X`$ be measurable spaces equipped with a scalar multiplication $`(h,x)\mapsto h\cdot x`$ from $`H\times X`$ to $`X`$. Let $`\nu`$ be a measure on $`H`$ and $`\mu`$ a measure on $`X`$. A [cutoff](grh_is_cutoff.md) is a measurable function $`\beta\colon X\to[0,\infty]`$ such that for every $`x\in X`$,

```math
\int_H^{-}\beta(h\cdot x)\,d\nu(h)=1,
```

where $`\int^{-}`$ denotes the lower Lebesgue integral, defined even when the orbit section $`h\mapsto\beta(h\cdot x)`$ is nonmeasurable. Let $`\beta`$ be a function chosen by the axiom of choice (a Hilbert choice operator) applied to the [cutoff property](./grh_is_cutoff.md). The function space contains the zero function, so item 21 of the [total-function conventions](grh_formalization_conventions.md) applies. If a cutoff exists, the chosen function is a cutoff. Otherwise it is an unspecified function $`X\to[0,\infty]`$. We write $`\beta_\nu\mu`$ for the orbit measure, the measure $`\mu`$ with density $`\beta`$, so for every measurable $`A\subseteq X`$,

```math
(\beta_\nu\mu)(A)=\int_A^{-}\beta(x)\,d\mu(x).
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/Measure/SubgroupIntegral.lean#L32-L33)

```lean
/-- The measure βμ on X for a chosen cutoff β of the action of (H, ν); integrating an
H-invariant function against it gives the integral over H\X. -/
@[to_additive addOrbitMeasure] noncomputable abbrev orbitMeasure :=
  μ.withDensity (Classical.epsilon (IsCutoff ν))
```
