---
type: definition
title: "The Chowla–Selberg normalized period factor"
status: draft
depends_on: [grh_parameters_2, grh_vacuum_root, grh_parameters_cm_curve, grh_parameters_e, grh_parameters_alpha, grh_rel_different_gen, grh_chi_fin, grh_chowla_selberg_const, grh_entire_l, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.periodFactor"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "46-47"
  statement_hash: "d55e645d0cf5"
  proof_hash: "bf21530ca4b0"
uses_definitions: [grh_formalization_conventions]
---

## Statement

Let $`P`$ be an [admissible parameter pair](grh_parameters_2.md), consisting of natural numbers $`N_0,d`$ satisfying $`18480\mid N_0`$, with $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For every $`s\in\mathbb N`$, let $`E=E_s=E(P,s)`$ be the [number field](grh_parameters_e.md) attached to $`P`$ and $`s`$, and fix once for $`(P,s)`$ the [Weil datum](grh_weil_data.md) $`\mathcal W_E`$ on $`E`$ supplied by [Weil data on the cyclotomic field of the parameters](../assets/grh_gap_inst_weil_data_e.md) (with its splitting character $`\upsilon`$ selected once for $`(P,s)`$ by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md)). Using this fixed Weil datum $`\mathcal W_E`$ and its splitting character $`\upsilon`$ in both the [finite-idele character](grh_chi_fin.md) $`\chi_f`$ and the [vacuum root](grh_vacuum_root.md) $`v_s`$, we write $`\varpi_s`$ for the period factor, the complex number

```math
\varpi_s=\frac{v_s}{u_0},\qquad v_s=\bigl(\chi_f(\alpha_s)^{-1}\bigr)^{1/f_s}.
```

Here $`v_s`$ is the [vacuum root](grh_vacuum_root.md) formed with this fixed Weil datum $`\mathcal W_E`$, $`f_s`$ is the number of infinite places of $`E`$, and the exponentiation is the principal branch of the complex power. The [finite idele](grh_parameters_alpha.md) $`\alpha_s`$ has component $`1/\delta_{E/K}`$ at places dividing $`c_0=(1+\sqrt{-d})/2`$ and component $`1`$ elsewhere, where $`\delta_{E/K}`$ denotes the [generator of the relative different](grh_rel_different_gen.md). The [finite-idele character](grh_chi_fin.md) attached to $`\mathcal W_E`$ is $`\chi_f(x)=\upsilon(\widetilde x)\bigl(\sqrt{|\widetilde x|_{\mathbb A_E}}\bigr)^{-1}`$ for the splitting character $`\upsilon`$ of $`\mathcal W_E`$, where $`\widetilde x`$ extends $`x`$ by $`1`$ at every infinite place and the nonnegative real square root is embedded in $`\mathbb C`$. Complex inversion and division use items 1 and 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md).

Put $`K=\mathbb Q(i\sqrt d)`$. The parameter conditions give $`d+1\equiv N_0/2\pmod{N_0}`$. Since $`16\mid 18480\mid N_0`$, both $`N_0`$ and $`N_0/2`$ are multiples of $`8`$, so $`d\equiv 7\pmod 8`$. Let $`C_P`$ be the [CM datum](grh_parameters_cm_curve.md) chosen by [the existence of a CM datum whose lattice is a scaling of a given invertible fractional ideal](../assets/grh_exists_lattice_module_eq_scaled_ideal.md) for the unit fractional ideal $`\mathcal O_K`$. Its lattice is a nonzero complex multiple of $`\mathcal O_K`$. Since $`C_P`$ is a CM lattice for the prime $`d\equiv 7\pmod 8`$, the [Chowla–Selberg normalization theorem for CM lattices](../assets/grh_cm_lattice_chowla_selberg.md) applies. Choose its witness $`u_0\in\mathbb C`$ once for $`C_P`$ by item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) and use it for every $`s`$. For every prime $`p`$ and every $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$ given by a ring homomorphism, it satisfies $`\|\iota_p(u_0)\|=1`$. For every $`\sigma\in\mathrm{Gal}(\mathbb C/K)`$, it also satisfies

```math
\mathrm{area}(C_P^\sigma)\,|\sigma(u_0)|^2=\pi\exp\bigl(C_{\mathrm{CS}}\bigr)\frac{2\pi}{\sqrt d}.
```

Here $`C_P^\sigma`$ is the [chosen Galois conjugate](../assets/grh_gal_conjugate.md) of $`C_P`$ used in the theorem, with invariant $`a_1`$ equal to $`\sigma(a_1(C_P))`$. At the identity automorphism, the right-hand side is positive because $`d>0`$, $`\pi>0`$, and the real exponential is positive, so $`u_0\ne 0`$. The area of a period pair $`(\omega_1,\omega_2)`$ is $`|\mathrm{Im}(\overline{\omega_1}\omega_2)|`$. The [Chowla–Selberg constant](grh_chowla_selberg_const.md) of $`d`$ is $`C_{\mathrm{CS}}=\gamma-\mathrm{Re}\bigl((L^{\mathrm{ent}})'(1,\chi_d)/L^{\mathrm{ent}}(1,\chi_d)\bigr)`$, where $`L^{\mathrm{ent}}(\cdot,\chi_d)`$ is the [entire Dirichlet](grh_entire_l.md) $`L`$-function of $`\chi_d`$, the quotient uses item 2 of the [total-function conventions](../definitions/grh_formalization_conventions.md), $`\gamma`$ is Euler’s constant, and $`\chi_d`$ is the Legendre character modulo $`d`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L46-L47)

```lean
/-- The number s₁ = s₀/u₀, with s₀ = `Parameters.vacuumRoot` and u₀ the unit chosen from
`CMLattice.chowla_selberg` for the curve 𝓔 (`Parameters.cmCurve`). -/
noncomputable def Parameters.periodFactor (P : Parameters) s :=
  P.vacuumRoot s / P.cmCurve.chowla_selberg.choose
```
