---
type: lemma
title: "Trace formula for the adelic Hom bicharacter"
status: draft
source:
  kind: note
depends_on: [grh_map_j, grh_map_j_inv]
uses_definitions: [grh_hom_bicharacter, grh_std_add_char, grh_to_adele_2, grh_adelic_heis, grh_hom_at_point, grh_std_form_2, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.homBicharacter_eq"
  module: "Lib.Weil.Periods.BesselIntegral"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Periods/BesselIntegral.lean"
  lines: "33-35"
  statement_hash: "736a9bf85f7d"
  proof_hash: "deea776f6995"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`I,I'`$ be finite index sets, and let $`\varepsilon\colon I\to\mathbb Z^\times`$ and $`\varepsilon'\colon I'\to\mathbb Z^\times`$ be sign functions. Take Hermitian spaces with a chosen adelic point $`V`$ for $`(E,I,\varepsilon)`$ and $`V'`$ for $`(E,I',\varepsilon')`$. Thus $`V=(J,U)`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`U`$ satisfying $`U^H J_{\mathbb A}U=J_{\varepsilon,\mathbb A}`$, where $`J_{\mathbb A}`$ is obtained by applying the [diagonal embedding](../definitions/grh_to_adele_2.md) entrywise and the [standard form](../definitions/grh_std_form_2.md) $`J_{\varepsilon,\mathbb A}`$ has infinite components $`\mathrm{diag}(\varepsilon)`$ and finite component the identity. Write $`J',U',J_{\varepsilon',\mathbb A}`$ for the corresponding data of $`V'`$. Here $`H`$ denotes conjugate transpose for the adelic involution.

Fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$ on $`E`$, and write $`j`$ for its distinguished element. Let $`\psi_E`$ be the [standard additive character](../definitions/grh_std_add_char.md) of $`\mathbb A_E`$, with its unit-circle values viewed in $`\mathbb C`$. For every $`x,y\in\mathrm{Mat}_{I'\times I}(\mathbb A_E)`$, the [Hom bicharacter](../definitions/grh_hom_bicharacter.md) $`\beta_{V,V'}`$ satisfies

```math
\beta_{V,V'}(x,y)=\psi_E\!\left(\tfrac j2\,\mathrm{tr}\bigl(y^{\#}x\bigr)\right),
```

where $`j/2`$ is embedded diagonally and $`y^{\#}=(J^{-1})_{\mathbb A}y^H J'_{\mathbb A}`$ is the form adjoint with respect to $`V`$ and $`V'`$. The trace is taken over $`I`$.

## Proof

In the frame coordinates $`X_0=U'^{-1}xU`$ and $`Y_0=U'^{-1}yU`$, the bicharacter is $`\psi_E\bigl(\tfrac j2\mathrm{tr}(Y_0^HJ_{\varepsilon',\mathbb A}X_0J_{\varepsilon,\mathbb A})\bigr)`$, because the standard form for the product signs acts on vectorized matrices by $`X_0\mapsto J_{\varepsilon',\mathbb A}X_0J_{\varepsilon,\mathbb A}`$. Substituting, and using $`J'_{\mathbb A}=(U'^{-1})^HJ_{\varepsilon',\mathbb A}U'^{-1}`$, $`(J^{-1})_{\mathbb A}=UJ_{\varepsilon,\mathbb A}U^H`$ (as $`J_{\varepsilon,\mathbb A}^2=I`$) and cyclicity of the trace, turns the trace into $`\mathrm{tr}((J^{-1})_{\mathbb A}y^HJ'_{\mathbb A}x)=\mathrm{tr}(y^{\#}x)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Periods/BesselIntegral.lean#L33-L35)

```lean
lemma Space.homBicharacter_eq : V.homBicharacter V' x y = stdAddChar E
  (toAdele (A.j / 2) * (V.formAdjoint V' y * x).trace) := by simp [homBicharacter, adelicHeis,
  homAtPoint, kronecker_mulVec_eq_matToVec, formAdjoint, map_J_inv, map_J, V.x.1.trace_mul_cycle']
```
