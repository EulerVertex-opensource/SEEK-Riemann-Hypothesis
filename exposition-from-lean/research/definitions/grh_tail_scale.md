---
type: definition
title: "Tail scale of a filling datum"
status: draft
depends_on: [grh_shape_k, grh_cm_type_2, grh_shape_2, grh_filling_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.tailScale"
  module: "New.Filling.Setup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/Setup.lean"
  lines: "292-292"
  statement_hash: "228ebc6ae0e7"
  proof_hash: "b7abfee7dbde"
uses_definitions: [grh_num_inf_places]
---

## Statement

For a filling $`S`$ of shape $`\mathfrak s`$ over a CM field $`E`$, the tail scale $`\tau_S`$ is the real number obtained by raising the real parameter $`b`$ of $`S`$ to the real power $`k f/4`$.

**Definition.** Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](grh_cm_type_2.md) (so $`E`$ is a number field), let $`\mathfrak s`$ be a [shape](grh_shape_2.md), and let $`S`$ be a [filling datum](grh_filling_2.md) over $`E`$ of shape $`\mathfrak s`$. Write

- $`b \in \mathbb R`$ for the real parameter of the filling $`S`$,
- $`k = |\kappa| \in \mathbb N`$ for the [number of indices](grh_shape_k.md) of the shape, the cardinality of its finite index set $`\kappa`$,
- $`f = \#\mathrm{Inf}(E) \in \mathbb N`$ for the number of infinite places of $`E`$, the cardinality of $`V_E^\infty`$.

We write $`\tau_S`$ for the real number

```math
\tau_S \;=\; b^{\,k f/4} \in \mathbb R,
```

where $`k`$ and $`f`$ are viewed in $`\mathbb R`$, the product $`kf`$ and the division by $`4`$ are computed in $`\mathbb R`$ (real division, not natural-number division), and the power is the real power $`x^y`$ with real exponent $`kf/4`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/Setup.lean#L292-L292)

```lean
def tailScale := S.b ^ (𝔰.k * numInfPlaces E / 4 : ℝ)
```
