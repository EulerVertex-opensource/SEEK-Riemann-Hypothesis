---
type: definition
title: "Ramified column subspace"
status: draft
depends_on: [grh_ramifying_op, grh_column, grh_central_rep, grh_central_gen, grh_pi_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.ramifiedColumns"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "202-202"
  statement_hash: "1144b6ec3f83"
  proof_hash: "9e3d0d2442cb"
uses_definitions: []
---

## Statement

For a [parameter record](grh_parameters_2.md) $`P`$ and [admissible data](grh_data_2.md) $`D\in\mathrm{Data}(P)`$, the ramified columns form the complex linear subspace of the column space $`\mathcal C_D`$ obtained as the image of the product of identity minus the chosen central translation operators.

Let $`\mathcal C_D`$ be the [space of level-invariant columns](grh_column.md), let $`\rho^{\mathrm{cen}}:\{\nu\in\mathbb A_{E,f}:\nu^*\nu=\nu\nu^*=1\}\to\mathrm{End}_{\mathbb C}(\mathcal C_D)`$ be the [representation by right translation by scalar matrices](grh_central_rep.md), where $`E`$ is the CM field of $`D`$, and let $`z_w^{\mathrm{ad}}`$ be the [chosen integral norm-one finite adele](grh_central_gen.md) for each $`w`$ in the finite set $`\mathcal P_\pi`$ of [places dividing](grh_pi_places.md) $`\pi`$. We write $`\mathcal C_{\mathrm{ram}}`$ for the ramified column subspace
```math
\mathcal C_{\mathrm{ram}}
:=\mathrm{im}\left(\prod_{w\in \mathcal P_\pi}(\mathrm{id}_{\mathcal C_D}-\rho^{\mathrm{cen}}(z_w^{\mathrm{ad}}))\right)
=\left\{\left(\prod_{w\in \mathcal P_\pi}(\mathrm{id}_{\mathcal C_D}-\rho^{\mathrm{cen}}(z_w^{\mathrm{ad}}))\right)x:x\in \mathcal C_D\right\}.
```
The product runs over every element of $`\mathcal P_\pi`$. Precisely, the operator is the image of $`\prod_w(1-[z_w^{\mathrm{ad}}])`$ under the algebra homomorphism induced by $`\rho^{\mathrm{cen}}`$, where $`[z_w^{\mathrm{ad}}]`$ denotes the corresponding monoid-algebra basis element; that is, it is the [ramifying operator](grh_ramifying_op.md) $`R_{\mathcal P_\pi}`$. The product of endomorphisms is composition; these central translation operators commute. The empty product is the identity, so an empty index set gives all of $`\mathcal C_D`$. Each $`z_w^{\mathrm{ad}}`$ is the fixed chosen element, rather than a newly quantified choice.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L202-L202)

```lean
noncomputable def ramifiedColumns := (D.ramifyingOp univ).range
```
