---
type: definition
title: "The module of integral columns"
status: draft
depends_on: [grh_integral_forms_at, grh_column, grh_data_2, grh_last_entry, grh_alg_form, grh_column_level, grh_weyl_gauge, grh_weyl_rep]
tags: [lean, lean-source-deps, grh-lean, grh-batch1]
formal:
  system: lean4
  decl: "Data.integralColumns"
  module: "New.Exchange.CrudeModularData"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/CrudeModularData.lean"
  lines: "90-91"
  statement_hash: "0711c489f964"
  proof_hash: "be64e4b322b0"
uses_definitions: []
---

## Statement

For [admissible data](grh_data_2.md) $`D`$ for parameters $`P`$, a prime natural number $`p`$, and a chosen $`p`$-adic place with embedding $`\iota_p\colon\mathbb C\to\mathbb C_p`$, the integral columns form the module of columns whose Weyl gauge is at most $`1`$ at every finite adelic argument.

Let $`E`$ be the CM field of $`D`$, $`n=X_0`$ its basis index set at stage $`0`$, $`\kappa`$ its column-multiplicity datum, and $`e=e_0=0`$ its [determinant exponent](grh_last_entry.md) at stage $`0`$. Let
```math
\mathcal O_{\iota_p}=\{z\in\mathbb C:\ v(\iota_p(z))\le 1\}\subseteq\mathbb C
```
be the valuation subring of $`\mathbb C`$ defined by the $`p`$-adic place, where $`v`$ is the valuation of $`\mathbb C_p`$, so that $`\mathcal O_{\iota_p}`$ is the subring of elements whose image has valuation at most $`1`$. Write
```math
C=\mathcal C_D
=\left\{\varphi\in\mathcal A^{\mathrm{sm}}_{\kappa,e}(n):
\forall k\in K^{\mathrm{col}}_0,\quad
R_{\kappa,e}(k)\varphi=\varphi\right\}
```
for the [space of level-invariant columns](grh_column.md), where $`\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ is the space of [algebraic forms](grh_alg_form.md) of weight $`(\kappa,e)`$ over $`E`$, $`K^{\mathrm{col}}_0`$ is the [column congruence subgroup](grh_column_level.md) at stage $`0`$, and $`R_{\kappa,e}`$ is right translation on algebraic forms. Here the level character is the default trivial character. With $`j:C\hookrightarrow\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ the inclusion, we write $`\mathcal C_{\mathrm{int},\iota}`$ (with $`\iota=\iota_p`$ in this subscript) for the following $`\mathcal O_{\iota_p}`$-submodule of $`C`$:
```math
\mathcal C_{\mathrm{int},\iota}
=\left\{\varphi\in C:\ \forall g\in G_f(E,n),\quad
\lVert(j\varphi)(g)\rVert_{\iota_p,g}\leq 1\right\}.
```
The $`p`$-adic [Weyl gauge](grh_weyl_gauge.md) is given by
```math
\lVert\xi\rVert_{\iota_p,g}
=\left\|
\rho_{\kappa,e}
\left(\tau\mapsto
\widehat{\iota_p\circ\overline{\Phi}_\tau}\,(g^{-1})
\right)
\mathbin{\cdot}(\iota_p\circ\xi)
\right\|,
```
where $`\rho_{\kappa,e}`$ is the [determinant-twisted Weyl representation](grh_weyl_rep.md), $`\iota_p\circ\overline{\Phi}_\tau`$ is the weight embedding at the infinite place $`\tau`$, its hat denotes its extension to the finite adeles, applied entrywise to the matrix $`g^{-1}`$, and the dot is matrix–vector multiplication. Addition and scalar multiplication are inherited from $`C`$, with scalars restricted from $`\mathbb C`$ to $`\mathcal O_{\iota_p}`$. Equivalently, $`\mathcal C_{\mathrm{int},\iota}`$ is the inverse image under $`j`$ of the [valuation-ring submodule of forms integral at](grh_integral_forms_at.md) the identity, $`S^{\mathrm{int}}_{\iota_p,1}`$; the argument $`1`$ is the identity of $`G_f(E,n)`$, and since the argument is the identity, the gauge argument $`g\cdot1`$ is $`g`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/CrudeModularData.lean#L90-L91)

```lean
abbrev Data.integralColumns :=
  (integralFormsAt D.Column 1).comap (D.Column.subtype.restrictScalars _)
```
