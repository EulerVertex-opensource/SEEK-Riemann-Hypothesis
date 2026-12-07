---
type: definition
title: "Shape of the Hermitian space $Y_0$"
status: draft
depends_on: [grh_shape_2, grh_data_u3f1, grh_data_x, grh_parameters_2, grh_data_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.shape"
  module: "New.Seesaw.IndexTypes"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Seesaw/IndexTypes.lean"
  lines: "263-263"
  statement_hash: "8d5e9c323f2a"
  proof_hash: "7f8015aeee58"
uses_definitions: []
---

## Statement

For any [admissible parameters](grh_parameters_2.md) $`P`$ and any [admissible data](grh_data_2.md) $`D`$ for $`P`$, let $`m`$ be the number of theta lifts and $`r`$ the row rank of $`D`$. The rank at index zero is $`n_0=k=\max(r+1-m,0)`$. We write $`\mathrm{shape}`$ for the [shape](grh_shape_2.md) $`\mathfrak s`$ attached to $`D`$ with number of hyperbolic planes $`\varrho`$ (the [truncated half-count of lifts](grh_data_u3f1.md)), [basis index set](grh_data_x.md) $`\kappa`$ for $`X_0`$, and distinguished index $`k_0`$ given by

```math
\varrho=\max\bigl(\lfloor m/2\rfloor-1,0\bigr),\qquad
\kappa=\mathrm{Fin}\bigl(\max(n_0-1,0)\bigr)\sqcup\{*\},\qquad
k_0=*\in\{*\}.
```

Here $`\mathrm{Fin}(q)`$ consists of the natural numbers strictly less than $`q`$, and $`k_0`$ is the point of the right summand $`\{*\}`$. The finite enumeration of $`\kappa`$ required by a shape is the canonical one on the disjoint union of this finite index set and the one-point set $`\{*\}`$. The right summand supplies the distinguished index of the last basis vector, even if the left summand is empty.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Seesaw/IndexTypes.lean#L263-L263)

```lean
/-- The shape of Y₀: ϱ = `Data.ϱ` hyperbolic planes, the basis indices of X₀, and the last
of them as distinguished index. -/
abbrev shape : Shape := ⟨D.ϱ, D.X 0, .inr ()⟩
```
