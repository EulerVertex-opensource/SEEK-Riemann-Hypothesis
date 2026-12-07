---
type: definition
title: "Carrier theta lift to the unitary group of signature $(2m,m)$"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_lift, grh_pair_theta_ker, grh_std_space_2, grh_space_neg, grh_signed_space, grh_upsilon_u1, grh_mod_datum, grh_letter_minor, grh_poly_vector]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "carrierForm"
  module: "New.Rows.StackedDeterminants"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/StackedDeterminants.lean"
  lines: "289-291"
---

## Statement

Let $`E`$ be a CM field with a chosen [CM type](../definitions/grh_cm_type_2.md), given by one complex embedding inducing each infinite place of $`E`$, and with [Weil data](../definitions/grh_weil_data.md) for that choice. Let $`m\in\mathbb N`$. Write $`I_m^-`$ for the [negation](../definitions/grh_space_neg.md) of the [standard space](../definitions/grh_std_space_2.md) $`I_m`$, with its distinguished adelic point given by the negation construction.

The carrier form is the [theta lift](../definitions/grh_space_lift.md) of the constant function $`1`$ from the adelic unitary group $`U(I_m^-)`$ to the adelic unitary group of the [signed space](../definitions/grh_signed_space.md) of signature $`(2m,m)`$, indexed by $`\mathrm{Fin}(2m)\oplus\mathrm{Fin}(m)`$. The first character of the [pair theta kernel](../definitions/grh_pair_theta_ker.md) is $`\upsilon_{U(1)}^m`$, where $`\upsilon_{U(1)}`$ is the [restriction of the splitting character to the norm-one ideles](../definitions/grh_upsilon_u1.md). The second character is $`1`$.

For each infinite place $`\tau`$ of $`E`$, let $`y_\tau^-`$ be the block of indeterminates with entries
```math
(y_\tau^-)_{ab}=X_{(\tau,\mathrm{inr}(a),b)},\qquad a,b\in\mathrm{Fin}(m).
```

The lift uses the [modular datum](../definitions/grh_mod_datum.md) for the unit modulus, whose ideal is $`\mathcal O_E`$, with finite datum $`1`$ and the [Fock vector](../definitions/grh_poly_vector.md) of the polynomial
```math
\prod_{\tau}\det(y_\tau^-)^{2m},
```
where the product runs over the infinite places of $`E`$ and each determinant is the [minor](../definitions/grh_letter_minor.md) with row map $`\mathrm{inr}`$ and identity column map.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/StackedDeterminants.lean#L289-L291)

```lean
def carrierForm := Space.lift (pairThetaKer (stdSpace ..).neg (signedSpace E (1 ⊕ᵥ -1 :
  Fin (2 * m) ⊕ Fin m → _)) (upsilonU1 ^ m) 1)
  (modDatum _ _ (unitModulus E) 1 (polyVector _ (∏ τ, letterMinor τ .inr id ^ (2 * m)))) fun _ ↦ 1
```
