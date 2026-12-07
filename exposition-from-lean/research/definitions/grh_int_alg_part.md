---
type: definition
title: "Normalized algebraic part of the twisted trivial-character lift"
status: draft
depends_on: [grh_chosen_group_order, grh_denom_bound, grh_trivial_lift_2, grh_data_tame_char, grh_has_lift_rank, grh_inner_at]
tags: [lean, grh-lean]
formal:
  system: lean4
  decl: "Data.Pair.intAlgPart"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "254-255"
uses_definitions: []
---

## Statement

Let $`P`$ be admissible parameters and $`D`$ admissible data for $`P`$. Let $`p`$ be a pair of $`D`$, let $`n`$ be a finite index set such that $`p`$ [has lift rank](grh_has_lift_rank.md) $`n`$, and let $`\vartheta`$ be a [weight-zero tame character](grh_data_tame_char.md) for $`D`$ with finite set of places $`Q_\vartheta`$ and level norm $`N(\vartheta)=\prod_{w\in Q_\vartheta}q_w`$ (empty product $`1`$). Write $`M`$ for the [chosen group order](grh_chosen_group_order.md) of $`D`$, $`\mathrm{den}(p)`$ for the [denominator bound](grh_denom_bound.md) of $`p`$, and $`\Xi_\vartheta`$ for the [scaled trivial-character lift](grh_trivial_lift_2.md) of $`p`$ twisted by $`\vartheta`$. Let $`O`$ be the auxiliary pair for the twist by $`\vartheta`$. On its target space of level forms, take the [index-normalized twisted Weyl pairing](grh_inner_at.md) for the level places, subgroup, level character, and weights of $`O`$. At the identity automorphism of $`\mathbb C`$, this pairing is the smooth Weyl pairing multiplied by $`[K_0:K]`$, where $`K_0`$ is the standard integral subgroup and $`K`$ is the congruence level of $`O`$. Its real diagonal value $`\langle\Xi_\vartheta,\Xi_\vartheta\rangle_{\mathrm{id}}`$ is $`\|\Xi_\vartheta\|^2`$.

The normalized algebraic part of $`p`$ at $`\vartheta`$ is the complex number

```math
\mathcal A_p(\vartheta)=\frac{\bigl(M\cdot\mathrm{den}(p)^2\bigr)\,\|\Xi_\vartheta\|^2}{N(\vartheta)^{\,|n|-1}}\in\mathbb C,
```

where the natural number $`M\mathrm{den}(p)^2`$ and the real number $`\|\Xi_\vartheta\|^2`$ are viewed in $`\mathbb C`$, and the exponent $`|n|-1`$ is a natural number. Since $`N(\vartheta)\ge1`$, $`\mathcal A_p(\vartheta)`$ is a nonnegative real number.
