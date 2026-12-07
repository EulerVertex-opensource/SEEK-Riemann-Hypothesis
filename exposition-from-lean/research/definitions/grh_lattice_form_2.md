---
type: definition
title: "Real–complex forms tagged by an integer submodule"
status: draft
depends_on: [grh_real_complex_form, grh_fin_complex_space]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LatticeForm"
  module: "Lib.Shimura.Uniformisation.LieExponential"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Shimura/Uniformisation/LieExponential.lean"
  lines: "51-51"
  statement_hash: "34727df4d4ac"
  proof_hash: "7637012edb42"
uses_definitions: []
---

## Statement

Let $`V`$ be a [finite-dimensional complex normed vector space](grh_fin_complex_space.md), and let $`L\leq V`$ be a $`\mathbb Z`$-submodule of its underlying additive group. Write $`\mathcal L_{\mathbb K}(X,Y)`$ for the space of continuous $`\mathbb K`$-linear maps from $`X`$ to $`Y`$. A real–complex form tagged by $`L`$, written $`B`$, is an element of the space of [real–complex forms](grh_real_complex_form.md) on $`V`$:

```math
B\in\mathcal L_{\mathbb R}\bigl(V,\mathcal L_{\mathbb C}(V,\mathbb C)\bigr).
```

Thus $`B`$ is a continuous real-linear map from the underlying real normed space of $`V`$ to the space of continuous complex-linear maps $`V\to\mathbb C`$, equipped with its operator norm and viewed as a real normed space. The associated form is $`B(u,v)=B(u)(v)`$ for $`u,v\in V`$. Thus the data consist of the map with its real-linearity and continuity, and each value $`B(u)`$ is a map with its complex-linearity and continuity. The submodule $`L`$ is a tag supplied as a parameter. Every $`\mathbb Z`$-submodule is allowed, and the definition imposes no conditions on $`B`$ involving $`L`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Shimura/Uniformisation/LieExponential.lean#L51-L51)

```lean
/-- The type `RealComplexForm` V of forms on V, tagged with a subgroup L of V (the lattice) that
`RealComplexForm.thetaSpace` and `RealComplexForm.dualLattice` read from the type; no condition is
imposed. -/
abbrev LatticeForm (_ : Submodule ℤ V) := RealComplexForm V
```
