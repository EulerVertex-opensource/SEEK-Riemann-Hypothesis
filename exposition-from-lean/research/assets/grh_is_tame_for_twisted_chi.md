---
type: lemma
title: "Tameness of the weight-zero twisted lift character"
status: draft
source:
  kind: note
depends_on: [grh_is_tame_for_of_has_weight, grh_omega_zpow_ne_one, grh_chi_has_weight]
uses_definitions: [grh_data_2, grh_lift_index, grh_data_twist, grh_data_chi, grh_data_u1d52a, grh_is_chosen, grh_is_tame_for, grh_char_of_tame_part, grh_lift_tame_part, grh_data_omega]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "Data.isTameFor_twistedChi"
  module: "New.Exchange.GridModuli"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/GridModuli.lean"
  lines: "113-115"
---

## Statement

Let $`D`$ be an [admissible datum](../definitions/grh_data_2.md), $`c\ge 1`$ a natural number, $`j`$ a [lift index](../definitions/grh_lift_index.md) with $`1\le j\le D.m`$, and $`\vartheta`$ a [twist](../definitions/grh_data_twist.md) of $`D`$. Write $`D.\chi`$ for the [fixed weight-zero character](../definitions/grh_data_chi.md) with tame part $`\omega`$ and $`\mu`$ for the automorphic character of $`\vartheta`$.

The [modulus](../definitions/grh_data_u1d52a.md) $`\mathfrak m(\vartheta,c)`$ has underlying ideal

```math
\left(\prod_{w\text{ chosen}}\mathfrak p_w\right)^c
\cdot \prod_{w\in\vartheta.Q}\mathfrak p_w,
```

where the first product is over the [chosen places](../definitions/grh_is_chosen.md) of $`D`$, $`\vartheta.Q`$ is the twist's set of places, and $`\mathfrak p_w`$ is the prime ideal corresponding to $`w`$.

Then $`(D.\chi)^j\mu`$ has weight $`0`$ and is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m(\vartheta,c)`$ with the residue-ring character [induced by](../definitions/grh_char_of_tame_part.md) the [lift tame part](../definitions/grh_lift_tame_part.md) $`\omega^j\cdot\vartheta.\psi`$. Here $`\omega`$ is the family of [residue characters attached](../definitions/grh_data_omega.md) to $`D`$ and $`\vartheta.\psi`$ is the twist's tame part.

## Proof

Let $`u`$ be a norm-one adele with integral finite part $`u_f`$. Its inverse is its conjugate, so its inverse also has integral finite part. Thus each residue $`x_w=\mathrm{red}_w(u_f)`$ is a unit, with inverse $`\mathrm{red}_w((u^{-1})_f)`$. By the [weight-zero formula for the fixed character](grh_chi_has_weight.md) and the defining weight-zero formula for $`\mu`$ in the [twist](../definitions/grh_data_twist.md), the families $`\omega`$ and $`\vartheta.\psi`$ have finite support. Let $`S`$ be the union of their supports. Outside $`S`$ both local characters are trivial and take the value $`1`$ on $`x_w`$, so both formulas can be evaluated over $`S`$. Raising the first product to the $`j`$th power and multiplying by the second gives
```math
\bigl((D.\chi)^j\mu\bigr)(u)
= \bigl((D.\chi)(u)\bigr)^j\mu(u)
= \left(\prod_{w\in S}\omega_w(x_w)\right)^j
  \prod_{w\in S}(\vartheta.\psi)_w(x_w)
= \prod_{w\in S}\bigl(\omega_w^j(\vartheta.\psi)_w\bigr)(x_w).
```
The family $`\omega^j\cdot\vartheta.\psi`$ is trivial outside $`S`$ and hence has finite support. The displayed formula therefore proves the [weight-zero identity](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/LineCoordinates.lean#L69-L70) with this tame part.

Since $`1\le j\le D.m\le 8D.m`$, the [support characterization of powers](../assets/grh_omega_zpow_ne_one.md) of $`\omega`$ gives $`\omega_w^j\ne 1`$ if and only if $`w`$ is chosen. Since $`c\ge 1`$ gives $`c\ne 0`$, the [tameness criterion from weight and support](../assets/grh_is_tame_for_of_has_weight.md) applies with the weight-zero identity and this support characterization.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/GridModuli.lean#L113-L115)

```lean
lemma isTameFor_twistedChi j (ϑ : D.Twist) :
    IsTameFor (D.𝔪 ϑ c) (twistedChi ϑ j) 0 (Modulus.charOfTamePart _ (D.liftTamePart ϑ j)) :=
  isTameFor_of_hasWeight _ (twistedChi_hasWeight ..) (omega_zpow_ne_one j (by grind))
```
