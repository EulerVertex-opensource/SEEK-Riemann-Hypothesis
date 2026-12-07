---
type: definition
title: "Ramifying operator on the column space"
status: draft
depends_on: [grh_central_rep, grh_central_gen, grh_column, grh_pi_places]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.ramifyingOp"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "197-198"
  statement_hash: "ed17bec4f926"
  proof_hash: "be1f1c458271"
uses_definitions: []
---

## Statement

For data $`D\in\mathrm{Data}(P)`$ and a finite subset $`s`$ of $`\mathcal P_\pi`$, the ramifying operator is the complex-linear endomorphism of the column space $`\mathcal C_D`$ obtained by applying the central representation to the product of the differences between the identity and the chosen central generators.

Let $`E`$ be the CM field of $`D`$, let $`\mathbb A_{E,f}`$ be its finite adele ring, and set
```math
G=\{\nu\in\mathbb A_{E,f}:\nu^*\nu=1\ \text{and}\ \nu\nu^*=1\},
```
and let $`\mathcal C_D`$ be the [space of level-invariant columns](grh_column.md). Let $`\rho^{\mathrm{cen}}:G\to\mathrm{End}_{\mathbb C}(\mathcal C_D)`$ be the [representation by scalar translation](grh_central_rep.md), and let $`\widetilde\rho:\mathbb C[G]\to\mathrm{End}_{\mathbb C}(\mathcal C_D)`$ be its induced complex-algebra homomorphism. For each $`w`$ in the set $`\mathcal P_\pi`$ of [finite places dividing](grh_pi_places.md) $`\pi`$, write $`z_w^{\mathrm{ad}}`$ for the [chosen integral norm-one finite adele](grh_central_gen.md), the fixed witness selected from [its existence statement](../assets/grh_exists_central_gen.md). With $`[z_w^{\mathrm{ad}}]`$ denoting the basis element of the monoid algebra $`\mathbb C[G]`$ corresponding to $`z_w^{\mathrm{ad}}`$, we write $`R_s`$ for the ramifying operator
```math
R_s
:=\widetilde\rho\!\left(\prod_{w\in s}(1-[z_w^{\mathrm{ad}}])\right)
\in\mathrm{End}_{\mathbb C}(\mathcal C_D).
```
Here $`s`$ is a finite subset of $`\mathcal P_\pi`$, so each element occurs once; $`1`$ inside the product is the algebra identity. The empty product is $`1`$, hence $`R_\varnothing=\mathrm{id}_{\mathcal C_D}`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L197-L198)

```lean
noncomputable def ramifyingOp s :=
  D.centralRep.asAlgebraHom (∏ w ∈ s, (1 - .of _ _ (D.centralGen w)))
```
