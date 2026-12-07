---
type: definition
title: "Scaled trivial-character lift of a pair twisted by a tame character"
status: draft
depends_on: [grh_l_value_data_2, grh_trivial_lift, grh_vacuum_scale, grh_jet_scale, grh_form_v, grh_l_value_data_aux_pair, grh_gal_of_place, grh_parameters_2, grh_data_2, grh_parameters_e, grh_parameters_k, grh_cm_type_2, grh_weil_data, grh_data_pair, grh_has_lift_rank, grh_data_tame_char]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.Pair.trivialLift"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "249-250"
uses_definitions: []
---

## Statement

Let $`P`$ be [admissible parameters](grh_parameters_2.md) and $`D`$ [admissible data](grh_data_2.md) for $`P`$, with tower exponent $`s\in\mathbb N`$, [CM field](grh_parameters_e.md) $`E=E(P,s)`$ and set of infinite places $`\Phi`$. Let $`K`$ be the [imaginary quadratic field](grh_parameters_k.md) of $`P`$ and $`\lambda:E\hookrightarrow\mathbb C`$ the fixed embedding over $`K`$. At each $`\tau\in\Phi`$ take $`\varphi_\tau=\lambda\circ\sigma_\tau`$, where the [isomorphism from infinite places to the Galois group](grh_gal_of_place.md) sends $`\tau`$ to $`\sigma_\tau`$, so that $`\varphi_\tau`$ induces $`\tau`$; this equips $`E`$ with its [CM type](grh_cm_type_2.md). Equip $`E`$ with the [Weil datum](grh_weil_data.md) supplied for $`P`$ and $`s`$ with this CM type by [the Weil data construction on the cyclotomic field](../assets/grh_gap_inst_weil_data_e.md). The twisted L-value data use this CM type, and the class-sum kernel, vacuum scale and jet scale all use this same CM type and Weil datum. Let $`p=(\nu,c,\psi_p,z)`$ be a [pair](grh_data_pair.md) of $`D`$, let $`n`$ be a finite index set such that $`p`$ [has lift rank](grh_has_lift_rank.md) $`n`$ (that is, $`|n|=2z`$ and $`z\ge2`$), and let $`\vartheta`$ be a [weight-zero tame character](grh_data_tame_char.md) for $`D`$. Let $`X_\vartheta`$ be the [twisted L-value data](grh_l_value_data_2.md) of $`p`$ and $`\vartheta`$, and let $`\Xi^0_\vartheta\in\mathcal F_V`$ be its [class-sum lift of the trivial character](grh_trivial_lift.md), an element of the space $`\mathcal F_V`$ of [algebraic forms on the definite target](grh_form_v.md) of the [auxiliary pair](grh_l_value_data_aux_pair.md) of $`X_\vartheta`$.

Write $`\kappa_0=\kappa_0(s)\in\mathbb C`$ for the [rank-one vacuum scale](grh_vacuum_scale.md) of $`P`$ at $`s`$, $`\mathrm{per}=\mathrm{per}(s)\in\mathbb C`$ for the [jet scale](grh_jet_scale.md) of $`P`$ at $`s`$, and $`\pi_G\in\mathcal O_K`$ for the level element of $`D`$ (of norm $`g_0g_1`$), viewed in $`\mathbb C`$, with complex conjugate $`\overline{\pi_G}`$. The scaled lift is

```math
\Xi_\vartheta=\kappa_0^{\,|n|}\,\bigl(\overline{\pi_G}\cdot\mathrm{per}\bigr)^{\sum_{\tau\in\Phi}(c(\tau)-z)}\;\Xi^0_\vartheta\ \in\mathcal F_V,
```

the complex scalar multiple of $`\Xi^0_\vartheta`$; the differences $`c(\tau)-z`$ are natural numbers.
