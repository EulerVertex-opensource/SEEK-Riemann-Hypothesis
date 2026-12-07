---
type: lemma
title: "The rational-coordinate matrix is conjugation by the adelic point"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_rat_coord_matrix, grh_std_form_2, grh_space_2, grh_g_mat]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.ratCoordMatrix_eq"
  module: "Lib.Weil.Periods.FiniteBesselGroup"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/FiniteBesselGroup.lean"
  lines: "130-130"
  statement_hash: "88197e8137e5"
  proof_hash: "de9c31144dbc"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of one complex embedding inducing each infinite place. Let $`\iota`$ be a finite index set and let $`\varepsilon\colon\iota\to\mathbb Z^\times=\{\pm1\}`$ be a sign vector. Write $`\mathbb A_E=(\prod_{w\mid\infty}\mathbb C)\times\mathbb A_{E,f}`$ for the adelic ring and $`J_{\varepsilon,\mathbb A}`$ for the [standard form](../definitions/grh_std_form_2.md), the adelic matrix with component $`\mathrm{diag}(\varepsilon)`$ at every infinite place and $`I_\iota`$ in the finite adeles. For a matrix $`H`$ over a ring $`R`$ with involution, write $`U_R(H)=\{a\in\mathrm{GL}_\iota(R):a^*Ha=H\}`$, where $`*`$ denotes conjugate transpose.

Let $`V=(J,x)`$ be a [space](../definitions/grh_space_2.md) with these signs, so $`J`$ is an $`\iota\times\iota`$ matrix over $`E`$, $`x\in\mathrm{GL}_\iota(\mathbb A_E)`$, and $`x^*J_{\mathbb A}x=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is the entrywise diagonal adelic image of $`J`$. For every $`g\in G(E,\varepsilon)=(\prod_{w\mid\infty} U_{\mathbb C}(\mathrm{diag}(\varepsilon)))\times U_{\mathbb A_{E,f}}(I_\iota)`$, write $`g`$ also for the [adelic matrix](../definitions/grh_g_mat.md) assembled from its components. Then the [matrix in rational coordinates](../definitions/grh_rat_coord_matrix.md) satisfies, in $`\mathrm{Mat}_{\iota\times\iota}(\mathbb A_E)`$,

```math
M_V(g)=x\,g\,x^{-1}.
```

Here $`x^{-1}`$ is the inverse in the adelic general linear group, viewed as a matrix.

## Proof

This holds by definition: the change to rational coordinates assembles $`g`$ into its adelic matrix and conjugates it by $`x`$, and $`M_V(g)`$ is the underlying matrix of the result.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/FiniteBesselGroup.lean#L130-L130)

```lean
lemma Space.ratCoordMatrix_eq g : V.ratCoordMatrix g = V.x * g.mat * V.x⁻¹ := rfl
```
