---
type: definition
title: "Everywhere integral ramified columns"
status: draft
depends_on: [grh_ramified_columns, grh_integral_forms_at, grh_column, grh_last_entry, grh_alg_form, grh_column_level, grh_ramifying_op, grh_weyl_gauge, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.integralRamified"
  module: "New.Endgame.ShortAndEnough"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Endgame/ShortAndEnough.lean"
  lines: "125-126"
  statement_hash: "f771f9ec7818"
  proof_hash: "e6fcdc211607"
uses_definitions: []
---

## Statement

For parameters $`P`$ and admissible data $`D`$ for $`P`$, an integral ramified column is a ramified column whose underlying algebraic form satisfies the unit Weyl-gauge bound at every prime and every choice of a $`p`$-adic place.

Let $`n=X_0`$ be the stage-zero index set of $`D`$, let $`\kappa`$ be the column multiplicity function of $`D`$, and let $`e_0=0`$ be the [determinant exponent](grh_last_entry.md) at stage $`0`$. Let
```math
\mathcal C_D
=\{f\in\mathcal A^{\mathrm{sm}}_{\kappa,e_0}(n):\ R_{\kappa,e_0}(k)f=f\text{ for every }k\in K^{\mathrm{col}}_0\},
```
be the [space of level-invariant columns](grh_column.md), where $`\mathcal A^{\mathrm{sm}}_{\kappa,e_0}(n)`$ is the space of [algebraic forms](grh_alg_form.md), $`R_{\kappa,e_0}`$ is right translation, and $`K^{\mathrm{col}}_0`$ is the [column congruence subgroup](grh_column_level.md) at stage $`0`$, and let
```math
\mathcal C_{\mathrm{ram}}
=\mathrm{im}\bigl(R_{\mathcal P_\pi}\bigr)\subseteq \mathcal C_D
```
be the [ramified column subspace](grh_ramified_columns.md), the image of the [ramifying operator](grh_ramifying_op.md) for the whole finite set $`\mathcal P_\pi`$ indexing it. For $`\varphi\in \mathcal C_{\mathrm{ram}}`$, write $`f_\varphi`$ for its underlying algebraic form. We write $`\mathcal C_{\mathrm{ram},\mathrm{int}}`$ for the set of integral ramified columns,
```math
\mathcal C_{\mathrm{ram},\mathrm{int}}
:=\left\{\varphi\in \mathcal C_{\mathrm{ram}}:\ \forall\ell\in\mathbb N\text{ prime},\ \forall\iota_\ell,\ \forall g\in G_f(E,n),\quad
\lVert f_\varphi(g)\rVert_{\iota_\ell,g}\le 1\right\}.
```
Here $`\iota_\ell`$ ranges over the $`\ell`$-adic places of $`\mathbb C`$, that is, over every ring homomorphism $`\iota_\ell:\mathbb C\to\mathbb C_\ell`$, after the prime is fixed. The gauge is the $`\ell`$-adic [Weyl gauge](grh_weyl_gauge.md) for the weights $`(\kappa,e_0)`$,
```math
\lVert\xi\rVert_{\iota_\ell,g}
=\left\|\rho_{\kappa,e_0}\!\left(\bigl(\hat\sigma_\tau(g^{-1})\bigr)_\tau\right)
\,\bigl(\iota_\ell\circ\xi\bigr)\right\|,
```
where $`\rho_{\kappa,e_0}`$ is the [determinant-twisted Weyl representation](grh_weyl_rep.md), $`\sigma_\tau=\iota_\ell\circ\overline\Phi_\tau`$ is the weight embedding at $`\tau`$, $`\hat\sigma_\tau`$ is its extension to the finite adeles, applied entrywise to the matrix $`g^{-1}`$, and the representation matrix acts by matrix–vector multiplication. Equivalently, the defining condition is $`f_\varphi\in(\mathcal C_D)^{\mathrm{int}}_{\iota_\ell,1}`$ for each $`\ell`$ and $`\iota_\ell`$, the [submodule of forms integral](grh_integral_forms_at.md) at $`1`$. This submodule is the intersection of $`\mathcal C_D`$, with scalars restricted to the valuation ring $`\mathcal O_{\iota_\ell}`$ of the valuation $`\lvert\iota_\ell(\cdot)\rvert_\ell`$, and the forms satisfying $`\forall g,\ \lVert f(g)\rVert_{\iota_\ell,g\cdot1}\le1`$. The element $`1`$ is the identity of $`G_f(E,n)`$. Thus an element of $`\mathcal C_{\mathrm{ram},\mathrm{int}}`$ is a ramified column together with this universal integrality condition, without additional chosen data.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Endgame/ShortAndEnough.lean#L125-L126)

```lean
abbrev Data.integralRamified :=
  {φ : D.ramifiedColumns | ∀ l [Fact l.Prime] [PadicPlace l], φ.1.1 ∈ integralFormsAt D.Column 1}
```
