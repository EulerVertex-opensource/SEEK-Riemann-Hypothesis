---
type: definition
title: "The central action of norm-one finite adeles on columns"
status: draft
depends_on: [grh_data_e, grh_column, grh_alg_form_central_rep, grh_weyl_index, grh_data_kappa, grh_weight_rep, grh_column_level, grh_chosen_level]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.centralRep"
  module: "New.Columns.ChainValuation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Columns/ChainValuation.lean"
  lines: "193-193"
  statement_hash: "d20e6e3eaaf9"
  proof_hash: "8eef6e35a542"
uses_definitions: [grh_af]
---

## Statement

For any parameters $`P`$ and any admissible datum $`D\in\mathrm{Data}(P)`$, let $`E`$ be the [CM field](grh_data_e.md) of $`D`$, let $`A=\mathbb A_{E,f}`$ be its finite adele ring with the involution $`z\mapsto z^\star`$ induced by CM conjugation, and let $`X_0=\mathrm{Fin}(\max\{n_0-1,0\})\sqcup\{*\}`$ be the stage-zero basis index set. Write $`1_{X_0}`$ for the identity matrix, and set
```math
U_1=\{z\in A:z^\star z=1\},\qquad G_f=\{g\in\mathrm{GL}_{X_0}(A):g^\dagger g=1_{X_0}\},
```
where $`g^\dagger`$ is conjugate transpose. The equation defining $`U_1`$ gives $`z^{-1}=z^\star`$.

The [column space](grh_column.md) $`\mathcal C_D`$ consists of functions $`F\colon G_f\to W`$, where $`W=\mathbb C^{I_{X_0,\kappa}}`$ is the coordinate space for the weight $`(\kappa,0)`$, with $`I_{X_0,\kappa}`$ the [Weyl index set](grh_weyl_index.md) and $`\kappa`$ the [column multiplicities](grh_data_kappa.md) of $`D`$. Let $`\iota\colon U(1_{X_0})(E)\to G_f`$ be the finite-adelic map for the standard definite Hermitian space $`V`$, and let $`\rho^{V}_{\kappa,0}`$ be its rational unitary [weight representation](grh_weight_rep.md) at $`(\kappa,0)`$. The functions in $`\mathcal C_D`$ satisfy $`F(\iota(\gamma)g)=\rho^{V}_{\kappa,0}(\gamma)F(g)`$ for every $`\gamma\in U(1_{X_0})(E)`$ and $`g\in G_f`$, have open stabilizer under right translation, and satisfy $`F(gk)=F(g)`$ for every $`g\in G_f`$ and $`k\in K^{\mathrm{col}}_0`$, the [column congruence subgroup](grh_column_level.md) at stage $`0`$. Here $`K^{\mathrm{col}}_0`$ is the intersection of the principal congruence subgroup $`K_{\mathrm{chosen}}`$ at the [chosen places](grh_chosen_level.md), for the index set $`X_0`$, with the subgroup of integral matrices in $`G_f`$ whose row indexed by $`*`$ agrees with that of $`1_{X_0}`$ modulo $`\pi\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of everywhere integral finite adeles. The level character is trivial.

We write $`\rho^{\mathrm{cen}}\colon U_1\to\mathrm{End}_{\mathbb C}(\mathcal C_D)`$ for the central action of norm-one finite adeles on columns, defined by
```math
\bigl(\rho^{\mathrm{cen}}(z)F\bigr)(g)=F\bigl(g(z1_{X_0})\bigr)\qquad(z\in U_1,\ F\in \mathcal C_D,\ g\in G_f).
```
This is the right-translation representation on algebraic forms composed with the scalar-matrix homomorphism $`z\mapsto z1_{X_0}`$ and restricted to $`\mathcal C_D`$, that is, the [central action on algebraic forms](grh_alg_form_central_rep.md) for this level. The scalar matrices commute with $`K^{\mathrm{col}}_0`$, so the restricted operators preserve the level-fixed subspace. They are complex-linear and send the identity and multiplication in $`U_1`$ to the identity operator and composition, respectively.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Columns/ChainValuation.lean#L193-L193)

```lean
/-- The representation of the norm-one finite adeles U(1)(𝔸_f) on columns, by right translation
by scalar matrices. -/
noncomputable def centralRep : Representation ℂ (unitary (𝔸f D.E)) D.Column := algFormCentralRep
```
