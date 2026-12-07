---
type: definition
title: "Scaled Lebesgue measure on a finite product of complex planes"
status: draft
depends_on: []
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "realMeasure"
  module: "Lib.General.LinearAlgebra.HaarUnique"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/General/LinearAlgebra/HaarUnique.lean"
  lines: "27-28"
  statement_hash: "e30a7106fc22"
  proof_hash: "ee35965548aa"
---

## Statement

Let $`\iota`$ be a finite index set, and equip $`\mathbb C^\iota`$ with the product of the usual Borel measurable structures on $`\mathbb C`$. Write $`\mathrm{vol}`$ for Lebesgue measure on $`\mathbb C^\iota`$. We write $`\mu_\iota`$ for the measure defined on every measurable set $`E \subseteq \mathbb C^\iota`$ by

```math
\mu_\iota(E) = (\pi^{-1})^{|\iota|}\,\mathrm{vol}(E).
```

Here $`|\iota|`$ is the number of coordinates, and $`(\pi^{-1})^{|\iota|}`$ is a nonnegative real scalar. The empty index set is allowed and gives a scaling factor of $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/General/LinearAlgebra/HaarUnique.lean#L27-L28)

```lean
/-- Lebesgue measure on ℂ^ι divided by π to the power of the number of coordinates. -/
noncomputable def realMeasure ι [Fintype ι] : Measure (ι → ℂ) :=
  NNReal.pi⁻¹ ^ Fintype.card ι • volume
```
