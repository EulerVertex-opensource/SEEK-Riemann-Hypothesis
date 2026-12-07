---
type: lemma
title: "Volume of the scaled integer ring at an integral place"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_integral_place, grh_integral_place_r, grh_semilocal_field, grh_place_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IntegralPlace.volume_setOf_mul_mem"
  module: "Lib.Adelic.Adeles.FinitePlaceDensity"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/Adeles/FinitePlaceDensity.lean"
  lines: "160-162"
---

## Statement

Let $`A`$ be a [semilocal field](../definitions/grh_semilocal_field.md) with involution equipped with an [integral place](../definitions/grh_integral_place.md) structure $`P`$, and let $`R \subset A`$ be its [ring of integers](../definitions/grh_integral_place_r.md). For every unit $`u \in A^\times`$,

```math
\mathrm{vol}(\{x \in A \mid u x \in R\}) = (\mathrm{md}_P(u))^{-1},
```

where $`\mathrm{md}_P(u)`$ is the Haar modulus of multiplication by $`u`$ in the underlying [place](../definitions/grh_place_2.md) $`P`$.

## Proof

Because $`R = O`$ is compact and hence measurable, and multiplication by $`u`$ is continuous and hence measurable, the measure of the preimage $`\{x \in A \mid u x \in R\}`$ equals the pushforward measure $`\mathrm{vol}_{\ast}(u \cdot {-})(R)`$ (`MeasureTheory.Measure.map_apply`). By the modulus scaling law $`\mathrm{vol}_{\ast}(u \cdot {-}) = (\mathrm{md}_P(u))^{-1} \mathrm{vol}`$ (`Place.map_mul_volume`) and the normalization $`\mathrm{vol}(R) = 1`$, this equals $`(\mathrm{md}_P(u))^{-1}`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/Adeles/FinitePlaceDensity.lean#L160-L162)

```lean
@[simp] lemma IntegralPlace.volume_setOf_mul_mem : volume {x | u.1 * x ∈ R} = (P.md u)⁻¹ :=
    (Measure.map_apply (by fun_prop) isCompact_O.measurableSet).symm.trans
  (by simp [P.map_mul_volume])
```
