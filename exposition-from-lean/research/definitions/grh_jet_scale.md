---
type: definition
title: "Taylor expansion scale for theta functions"
status: draft
depends_on: [grh_parameters_2, grh_period_factor, grh_area_scale, grh_parameters_omega_0, grh_parameters_cm_curve, grh_chowla_selberg_const, grh_parameters_e, grh_parameters_alpha, grh_chi_fin, grh_vacuum_root]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.jetScale"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "51-51"
  statement_hash: "0e932c5f3303"
  proof_hash: "433946721470"
uses_definitions: []
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md), consisting of natural numbers $`N_0`$ and $`d`$ together with the conditions $`18480\mid N_0`$, $`d`$ prime, and $`N_0\mid 2(d+1)`$ and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, we write $`\mathrm{per}_P(s)`$ for the Taylor expansion scale, a complex number defined as follows.

Set $`K=\mathbb Q(i\sqrt d)\subseteq\mathbb C`$ and let $`\mathcal O_K`$ be its ring of integers. Let $`C_P`$ be the [chosen CM datum](grh_parameters_cm_curve.md) and $`\Omega_0\in\mathbb C^\times`$ the [chosen period](grh_parameters_omega_0.md), the witnesses chosen from [the existence of a CM datum whose lattice is a scaling of a given invertible fractional ideal](../assets/grh_exists_lattice_module_eq_scaled_ideal.md) at the unit fractional ideal $`\mathcal O_K`$. Thus the period lattice $`\Lambda_{C_P}`$, regarded as an $`\mathcal O_K`$-submodule of $`\mathbb C`$, is $`\Omega_0\mathcal O_K`$. Since $`16\mid 18480\mid N_0\mid 2(d+1)`$, we have $`8\mid(d+1)`$ and hence $`d\equiv 7\pmod 8`$. Let $`u_0=u_0(P)\in\mathbb C`$ be the witness chosen once for $`C_P`$ from [the Chowla–Selberg identity for a CM lattice](../assets/grh_cm_lattice_chowla_selberg.md) (the same witness used in the [period factor](grh_period_factor.md) $`\varpi_s`$). It satisfies $`\lVert\iota_p(u_0)\rVert=1`$ for every prime $`p`$ and every $`p`$-adic place $`\iota_p\colon\mathbb C\to\mathbb C_p`$. For every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$ it satisfies

```math
\mathrm{area}(C_P^\sigma)\,|\sigma(u_0)|^2
=\pi\exp(C_{\mathrm{CS}})\frac{2\pi}{\sqrt d},
```

where $`C_{\mathrm{CS}}`$ is the [Chowla–Selberg constant](grh_chowla_selberg_const.md) of $`d`$, $`C_P^\sigma`$ is the [chosen Galois conjugate](../assets/grh_gal_conjugate.md) of the CM datum $`C_P`$, and the area is the area of its fundamental period parallelogram.

Write $`f_s=\#\mathrm{Inf}(E_s)`$ for the number of infinite places of the [number field](grh_parameters_e.md) $`E_s`$ attached to $`P`$ and $`s`$. Let $`\alpha_s`$ be the [finite idele attached](grh_parameters_alpha.md) to $`P`$ and $`s`$, and $`\chi_f`$ the [normalized finite idele character](grh_chi_fin.md). The [vacuum root](grh_vacuum_root.md) $`v_s`$ and the [period factor](grh_period_factor.md) $`\varpi_s`$ are

```math
v_s=\bigl(\chi_f(\alpha_s)^{-1}\bigr)^{1/f_s},
\qquad \varpi_s=\frac{v_s}{u_0},
```

and the [area scale](grh_area_scale.md) is $`\sqrt{2\pi/\sqrt d}`$. Here the power is the principal branch of the complex power, with $`0^0=1`$ and $`0^z=0`$ for $`z\ne 0`$. Complex inversion takes $`0`$ to $`0`$, so complex division by $`0`$ gives $`0`$. Both square roots in the area scale are nonnegative real square roots, and the area scale is regarded as an element of $`\mathbb C^\times`$. The defining formula is

```math
\mathrm{per}_P(s)=\frac{\varpi_s\sqrt{2\pi/\sqrt d}}{\Omega_0}.
```


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L51-L51)

```lean
/-- The number per = s₁(2π/√d)^{1/2}/Ω₀, the scale at which Taylor series of theta functions are
taken. -/
noncomputable def Parameters.jetScale (P : Parameters) s := P.periodFactor s * P.areaScale / P.Ω₀
```
