---
type: definition
title: "A nonzero field element as an additively written unit"
status: draft
depends_on: [grh_discrete_units]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "DiscreteUnits.ofNeZero"
  module: "Lib.ClassField.GaloisCohomology.DiscreteUnits"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/GaloisCohomology/DiscreteUnits.lean"
  lines: "225-225"
  statement_hash: "4ecc58299d68"
  proof_hash: "9f763f296f84"
---

## Statement

Let $`\Omega`$ be a field. For each $`a\in\Omega`$ with $`a\ne 0`$, we write $`[a]`$ for the unit of $`\Omega`$ with value $`a`$ and inverse $`a^{-1}`$, viewed as an element of [the unit group](grh_discrete_units.md) $`\Omega^\times`$ written additively; the identities $`aa^{-1}=1`$ and $`a^{-1}a=1`$ hold. The target $`\Omega^\times`$ is the multiplicative group of $`\Omega`$ written additively and equipped with the discrete topology. Addition in the target is multiplication of units, its zero is the unit $`1`$, and negation is inversion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/GaloisCohomology/DiscreteUnits.lean#L225-L225)

```lean
/-- A non-zero element a of the field Ω, viewed as an element of the additively written
multiplicative group `DiscreteUnits` Ω. -/
def _root_.DiscreteUnits.ofNeZero : a ≠ 0 → DiscreteUnits Ω := .mk0 a
```
