---
type: definition
title: "The level-valued lift restricted to the row space"
status: draft
depends_on: [grh_m_fold_twist, grh_iota_at_level, grh_data_rows, grh_parameters_2, grh_data_2, grh_principal_forms, grh_space_y, grh_principal_rep, grh_data_e0, grh_good_forms, grh_last_level_char, grh_columns_y, grh_last_entry]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.Θ"
  module: "New.Rows.RowVolume"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/RowVolume.lean"
  lines: "27-27"
  statement_hash: "e8ef386534d6"
  proof_hash: "d88d9ed19678"
uses_definitions: []
---

## Statement

For [parameters](grh_parameters_2.md) $`P`$, [data](grh_data_2.md) $`D`$ over $`P`$, and an $`m`$-fold [twist](grh_m_fold_twist.md) $`\vartheta\in\mathrm{Twist}^{(m)}`$, we write $`\Theta_{D,\vartheta}`$ for the complex-linear map obtained by restricting the [theta-lift chain at the prescribed level](grh_iota_at_level.md) $`\iota^{\mathrm{lev}}_{\vartheta}`$ to the row subspace.

Explicitly, let $`\mathcal F_D(Y_0)`$ be the space of [forms fixed by the principal level](grh_principal_forms.md) on the [chosen space](grh_space_y.md) $`Y_0`$, let $`\rho_{D,Y_0}`$ be the [residue-group representation](grh_principal_rep.md) on it, extended linearly to the group algebra, and let $`e_0`$ be the [element attached to the good polynomial families](grh_data_e0.md). Put
```math
A=\mathcal F_D(Y_0),\qquad
T=\rho_{D,Y_0}(e_0),
```
so that the [row space](grh_data_rows.md), the space of [good forms](grh_good_forms.md), is
```math
R=\mathcal R_D=\mathcal F_D^{\mathrm{good}}(Y_0)=\mathrm{range}(T)\subseteq A.
```
Writing $`L_\vartheta`$ for the level-form space that is the codomain of $`\iota^{\mathrm{lev}}_{\vartheta}`$, with character the [last-level character](grh_last_level_char.md) $`\chi_{\vartheta}`$, weight the [column counts](grh_columns_y.md) $`c_Y`$, and exponent the [determinant exponent](grh_last_entry.md) at the natural number $`m`$ of $`D`$, the definition is
```math
\Theta_{D,\vartheta}:R\longrightarrow_{\mathbb C}L_\vartheta,
\qquad
\Theta_{D,\vartheta}=\iota^{\mathrm{lev}}_{\vartheta}\circ\mathrm{incl}_{R\hookrightarrow A}.
```
Thus, for every $`r\in R`$,
```math
\Theta_{D,\vartheta}(r)=\iota^{\mathrm{lev}}_{\vartheta}(r),
```
where the input on the right is regarded as an element of $`A`$. The twist enters $`\iota^{\mathrm{lev}}_{\vartheta}`$ through its underlying tame character; the inclusion of the row space is the canonical complex-linear inclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/RowVolume.lean#L27-L27)

```lean
noncomputable abbrev Data.Θ (ϑ : D.MFoldTwist) := D.iotaAtLevel ϑ ∘ₗ D.rows.subtype
```
