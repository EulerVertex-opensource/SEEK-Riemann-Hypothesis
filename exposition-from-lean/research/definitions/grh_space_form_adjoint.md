---
type: definition
title: "Adjoint of an adelic matrix with respect to two Gram matrices"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_2, grh_cm_type_2, grh_a, grh_to_adele_2]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Space.formAdjoint"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "63-64"
---

## Statement

Let $`E`$ be a CM field with a [chosen CM type](../definitions/grh_cm_type_2.md). Write $`\mathbb{A}_E`$ for the [adele ring](../definitions/grh_a.md) of $`E`$ and $`\mathrm{toAdele}\colon E \to \mathbb{A}_E`$ for the [diagonal embedding](../definitions/grh_to_adele_2.md). At each infinite place, the corresponding component of $`\mathrm{toAdele}`$ is the complex embedding selected by the CM type.

Let $`V_1`$ and $`V''`$ be [Hermitian spaces with chosen adelic Gram points](../definitions/grh_space_2.md) over $`E`$, indexed by finite sets $`\iota`$ and $`\iota'`$ with independent sign vectors $`\varepsilon`$ and $`\varepsilon'`$, respectively. Write $`J_1`$ and $`J''`$ for the Gram matrices of $`V_1`$ and $`V''`$, respectively. For $`y \in M_{\iota' \times \iota}(\mathbb{A}_E)`$, the adjoint of $`y`$ with respect to $`V_1`$ and $`V''`$ is

```math
V_1.\mathrm{formAdjoint}(V'', y) = \mathrm{toAdele}(J_1^{-1}) \cdot y^* \cdot \mathrm{toAdele}(J'') \in M_{\iota \times \iota'}(\mathbb{A}_E).
```

Here $`y^*`$ denotes the adelic conjugate transpose, and $`\mathrm{toAdele}`$ is applied entrywise to $`J_1^{-1}`$ and $`J''`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L63-L64)

```lean
noncomputable def Space.formAdjoint (y : Matrix ι' ι (𝔸 E)) :=
  V₁.J⁻¹.map toAdele * yᴴ * V''.J.map toAdele
```
