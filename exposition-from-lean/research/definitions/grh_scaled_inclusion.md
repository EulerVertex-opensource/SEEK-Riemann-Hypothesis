---
type: definition
title: "Scaled Inclusion of the Ramified Column Space"
status: draft
depends_on: [grh_ramified_columns, grh_column, grh_pi_places, grh_data_twist, grh_is_good_datum, grh_data_iota, grh_data_b_mu, grh_poincare]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.scaledInclusion"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "116-116"
  statement_hash: "184e0633d78c"
  proof_hash: "41b80c42f72d"
uses_definitions: []
---

## Statement

Let $`P`$ be a parameter record and let $`D`$ be admissible data for $`P`$. Write $`\mathcal C_D`$ for the [column space](grh_column.md), the complex vector space of algebraic forms on $`X_0`$ of weight $`(\kappa,0)`$ fixed by the stage-zero column level, where $`\kappa`$ is the column multiplicity function of $`D`$. Write $`\mathcal C_{\mathrm{ram}}\subseteq \mathcal C_D`$ for the [ramified column subspace](grh_ramified_columns.md), the image of $`\prod_{w\in \mathcal P_\pi}(I-z_w)`$ on $`\mathcal C_D`$, where $`\mathcal P_\pi`$ is the set of [finite places dividing](grh_pi_places.md) $`\pi`$ and $`z_w`$ is central translation by the chosen central generator $`z_w^{\mathrm{ad}}`$ at $`w`$. The product over an empty set is the identity. Let $`\jmath_D\colon \mathcal C_{\mathrm{ram}}\hookrightarrow \mathcal C_D`$ be the inclusion.

For each admissible datum $`D`$ over $`P`$, fix by classical choice one unit $`u_D\in\mathbb C^\times`$ satisfying the [seesaw identity](../assets/grh_data_seesaw.md) for $`D`$ for every twist. Let $`c_D\in\mathbb C`$ be its underlying nonzero scalar. For every [twist](grh_data_twist.md) $`\vartheta\in \mathrm{Twist}`$, there exists a finitely supported complex coefficient function $`\Psi`$ on the set $`\mathrm{Translations}`$ of chain translation matrices such that $`\Psi`$ is a [good datum](grh_is_good_datum.md) for $`\vartheta`$ and for every $`\phi\in \mathcal C_{\mathrm{ram}}`$,
```math
\iota_{\vartheta_0}\bigl(\mathcal P_D(c_D\,\jmath_D(\phi))\bigr)
= B_{\vartheta_0,\Psi}\bigl(\jmath_D(\phi)\bigr).
```
Here $`\vartheta_0`$ is the tame character underlying $`\vartheta`$, $`\mathcal P_D`$ is the [Poincaré map](grh_poincare.md) from the column space to principal-level forms on $`Y_0`$, $`\iota_{\vartheta_0}`$ is the [chain of theta lifts into algebraic forms](grh_data_iota.md), and $`B_{\vartheta_0,\Psi}`$ is the [restriction of weighted theta-lift chains](grh_data_b_mu.md) from columns to algebraic forms on $`Y_m`$.

We write $`i_N`$ for the scaled inclusion, the complex-linear map defined by
```math
i_N\colon \mathcal C_{\mathrm{ram}}\longrightarrow \mathcal C_D,\qquad i_N(\phi)=c_D\,\jmath_D(\phi).
```

Every projected Poincaré map for $`D`$ uses this same $`i_N`$ before applying $`\mathcal P_D`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L116-L116)

```lean
/-- The map i_N from the ramified columns to the columns: the inclusion times the non-zero
constant chosen from the seesaw identity `Data.seesaw`. -/
noncomputable def Data.scaledInclusion := D.seesaw.choose.1 • D.ramifiedColumns.subtype
```
