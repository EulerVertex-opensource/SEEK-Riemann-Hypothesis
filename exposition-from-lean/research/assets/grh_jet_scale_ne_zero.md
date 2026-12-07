---
type: lemma
title: "Nonvanishing of the theta derivative scale"
status: draft
source:
  kind: note
depends_on: [grh_gap_norm_gal_vacuum_root, grh_root_discr_pos, grh_cm_lattice_chowla_selberg]
uses_definitions: [grh_jet_scale, grh_period_factor, grh_parameters_2, grh_vacuum_root, grh_parameters_cm_curve, grh_parameters_omega_0, grh_area_scale, grh_chowla_selberg_const, grh_parameters_e, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.jetScale_ne_zero"
  module: "New.Curve.ConjugateGenerator"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugateGenerator.lean"
  lines: "18-20"
  statement_hash: "9dd63b8b603d"
  proof_hash: "9728c182fb8e"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md) with natural numbers $`N_0`$ and $`d`$ satisfying $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, the [Taylor expansion scale](../definitions/grh_jet_scale.md)
```math
\mathrm{per}_P(s)=\frac{\varpi_s\sqrt{2\pi/\sqrt d}}{\Omega_0}
```
is nonzero. Here $`v_s=\bigl(\chi_f(\alpha_s)^{-1}\bigr)^{1/f}`$ is the designated [vacuum root](../definitions/grh_vacuum_root.md), taken as the principal $`f`$th root with $`f`$ the number of infinite places of the [cyclotomic field](../definitions/grh_parameters_e.md) $`E(P,s)`$. The [period factor](../definitions/grh_period_factor.md) is $`\varpi_s=v_s/u_0`$, with $`u_0`$ the witness already chosen in that factor from the [Chowla–Selberg normalization](grh_cm_lattice_chowla_selberg.md) for the designated [CM datum](../definitions/grh_parameters_cm_curve.md) $`C_P`$, by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The denominator $`\Omega_0`$ is the [chosen complex unit](../definitions/grh_parameters_omega_0.md) for which the lattice of $`C_P`$ is $`\Omega_0\mathcal O_K`$, where $`K=\mathbb Q(i\sqrt d)`$. The square roots are real and the resulting [area factor](../definitions/grh_area_scale.md) is viewed in $`\mathbb C`$. Complex division follows item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

## Proof

Fix $`P`$ and $`s`$. Since $`d`$ is prime, $`d>0`$ and hence $`\sqrt d>0`$. Evaluate the [norm formula for the Galois conjugates of the vacuum root](grh_gap_norm_gal_vacuum_root.md) at the identity of $`\mathrm{Gal}(\mathbb C/K)`$. The identity fixes $`v_s`$, so
```math
|v_s|^2=\frac{\mathrm{rd}(E(P,s))}{\sqrt d}>0.
```
The inequality uses [positivity of the root discriminant](grh_root_discr_pos.md) for the number field $`E(P,s)`$ and the positivity of $`\sqrt d`$. Thus $`v_s\ne 0`$.

By the parameter conditions, $`d`$ is prime and $`16\mid 18480\mid N_0\mid 2(d+1)`$, so $`8\mid d+1`$ and $`d\equiv 7\pmod 8`$. The [Chowla–Selberg normalization](grh_cm_lattice_chowla_selberg.md) thus applies to the chosen CM datum $`C_P`$ for $`d`$. The witness $`u_0`$ used in $`\varpi_s`$ was chosen from this theorem and satisfies its archimedean area identity. Apply the area identity to the identity of $`\mathrm{Gal}(\mathbb C/K)`$, which fixes $`u_0`$. Writing $`C_P^{\mathrm{id}}`$ for the chosen Galois conjugate of $`C_P`$ at the identity and $`C_{\mathrm{CS}}=C_{\mathrm{CS}}(d)`$ for the [Chowla–Selberg constant](../definitions/grh_chowla_selberg_const.md) gives
```math
\mathrm{area}(C_P^{\mathrm{id}})|u_0|^2=\pi e^{C_{\mathrm{CS}}}\frac{2\pi}{\sqrt d}>0.
```
The right side is positive because $`\pi>0`$, the real exponential is positive, and $`\sqrt d>0`$. If $`u_0=0`$, the left side is zero, a contradiction. Hence $`u_0\ne 0`$.

The factor $`\sqrt{2\pi/\sqrt d}`$ and the period $`\Omega_0`$ are complex units, so both are nonzero. Since $`v_s`$ and the chosen $`u_0`$ are nonzero, their quotient $`\varpi_s`$ is nonzero. Multiplying by the area factor and dividing by $`\Omega_0`$ gives $`\mathrm{per}_P(s)\ne 0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugateGenerator.lean#L18-L20)

```lean
/-- The scale per of the derivatives is non-zero, for all parameters and every s. -/
@[simp] lemma jetScale_ne_zero {P s} :
  jetScale P s ≠ 0 := by simpa [jetScale, periodFactor, ne_of_gt, rootDiscr_pos, ne] using
  (congr($(P.norm_gal_vacuumRoot s 1) / $(P.cmCurve.chowla_selberg.choose_spec.2 1) ≠ 0)).mpr
```
