---
type: lemma
title: "Theta products along tight frames"
status: draft
source:
  kind: note
depends_on: [grh_gap_inst_weil_data_e]
uses_definitions: [grh_parameters_2, grh_parameters_e, grh_parameters_k, grh_parameters_cm_curve, grh_cm_lattice_theta, grh_twisted_translate, grh_is_tight_frame, grh_linear_series, grh_place_embedding, grh_gal_of_place, grh_parameters_alpha]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.thetaProducts"
  module: "New.Curve.ThetaProducts"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ThetaProducts.lean"
  lines: "48-51"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, let $`E=E(P,s)`$ be the [field attached](../definitions/grh_parameters_e.md) to $`P`$ and $`s`$, and let $`\mathcal O_K`$ be the ring of integers of the [imaginary quadratic field](../definitions/grh_parameters_k.md) $`K=K(P)`$. Use the CM type on $`E`$ whose [chosen embedding](../definitions/grh_place_embedding.md) at each infinite place $`\tau`$ is $`\Phi_\tau=\lambda\circ\sigma_\tau`$, where $`\lambda\colon E\hookrightarrow\mathbb C`$ is the fixed embedding over $`K`$ and $`\sigma_\tau`$ is the [Galois automorphism attached](../definitions/grh_gal_of_place.md) to $`\tau`$. Equip $`E`$ with the [Weil datum](grh_gap_inst_weil_data_e.md) for $`P`$ and $`s`$, whose [finite idele](../definitions/grh_parameters_alpha.md) is $`\alpha(P,s)`$. Let $`p`$ be a prime with a $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. Let $`C_P`$ be the [chosen CM datum](../definitions/grh_parameters_cm_curve.md), with [theta function](../definitions/grh_cm_lattice_theta.md) $`\theta_{C_P}`$, period lattice $`\Lambda_{C_P}`$ and [twisted translates](../definitions/grh_twisted_translate.md) $`\mathrm{sh}^{(1)}_y`$. For an entire function $`f`$ write $`T_{\iota_p}f\in\mathbb C_p[[X]]`$ for the image under $`\iota_p`$ of its Taylor expansion at $`0`$.

For $`\delta\in\mathcal O_K`$, $`r\in\mathbb R`$ and a finite set $`c`$, write $`\mathcal T^\theta_{\delta,r}(c)`$ for the set of power series $`\Theta`$ over $`\mathbb C_p`$ in the variables $`X_{\tau,k}`$ ($`\tau`$ an infinite place of $`E`$, $`k\in c`$) for which there are a finite set $`J`$, a family $`w\colon J\to E`$, natural numbers $`M,n`$, a complex number $`b`$ and a family $`y\colon J\times c\to\mathbb C`$ such that $`(w,1)`$ is a [tight frame](../definitions/grh_is_tight_frame.md) of length $`M`$ for these data (so $`\alpha(P,s)^{-1}w_j`$ is integral at every finite place for each diagonally embedded $`w_j`$), $`p`$ is prime to $`M`$ and to $`n`$, $`|\iota_p(b)|_p=r`$, $`n\delta\,y_{j,k}\in\Lambda_{C_P}`$ for all $`(j,k)`$, and
```math
\Theta=\prod_{(j,k)\in J\times c}\bigl(T_{\iota_p}\mathrm{sh}^{(1)}_{y_{j,k}}\theta_{C_P}\bigr)\Bigl(\sum_\tau\iota_p\bigl(b\,\overline{\Phi_\tau(w_j)}\bigr)X_{\tau,k}\Bigr),
```
the substitution of the [linear form](../definitions/grh_linear_series.md) in the variables $`X_{\tau,k}`$ for the variable of each Taylor series.

## Proof

A series belongs to the set exactly when it has the displayed product representation for data satisfying the stated conditions.

## Formalization

```lean
def thetaProducts (δ : 𝓞 P.K) r c [Fintype c] := {Θ | ∃ J, ∃ (_ : Fintype J) (w : J → P.E s), ∃ M n
  b, ∃ y : J × c → ℂ, IsTightFrame w 1 M ∧ Θ = ∏ i, (taylorVia ιₚ (P.cmCurve.twistedTranslate 1 (y
  i) P.cmCurve.θ)).subst (linearSeries fun (τ, k) ↦ ite (k = i.2) (ιₚ (b * conj (Φ τ (w i.1)))) 0) ∧
  (p.Coprime M ∧ p.Coprime n) ∧ ‖ιₚ b‖ = r ∧ ∀ i, n * δ * y i ∈ P.cmCurve.Λ}
```
