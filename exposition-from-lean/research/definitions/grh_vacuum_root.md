---
type: definition
title: "The principal vacuum root"
status: draft
depends_on: [grh_chi_fin, grh_parameters_n1, grh_parameters_alpha, grh_weil_data]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.vacuumRoot"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "13-13"
  statement_hash: "fa1c04107d60"
  proof_hash: "360d8f2853f9"
uses_definitions: [grh_num_inf_places]
---

## Statement

Let $`P=(N_0,d)`$ be an admissible parameter pair with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. For each $`s\in\mathbb N`$, let $`K=\mathbb Q(i\sqrt d)`$, let $`N_1`$ be the [cyclotomic order](grh_parameters_n1.md) of $`P`$ at stage $`s`$, and let $`E=E_s`$ be the $`N_1`$-th cyclotomic extension of $`K`$. Write $`f=\#\mathrm{Inf}(E)`$ for the number of infinite places of $`E`$ and $`\zeta`$ for the chosen primitive $`N_1`$-th root of unity in $`E`$.

Let $`\alpha_s\in(\mathbb A_{E,f})^\times`$, the group of units of the finite adele ring of $`E`$, be the [finite idele attached](grh_parameters_alpha.md) to $`P`$ and $`s`$. At a finite place whose prime ideal contains the image of $`c_0=(1+\sqrt{-d})/2`$, its component is $`1/\Phi_{N_1}'(\zeta)`$, where $`\Phi_{N_1}`$ is the $`N_1`$-th cyclotomic polynomial. At every other finite place its component is $`1`$. Write $`\widetilde\alpha_s`$ for the full idele obtained by giving $`\alpha_s`$ component $`1`$ at every infinite place. Let $`\upsilon`$ be the splitting character of the [Weil datum](grh_weil_data.md) fixed on $`E`$, let $`\chi_f`$ be the [normalized finite idele character](grh_chi_fin.md), and let $`|\widetilde\alpha_s|_{\mathbb A_E}`$ denote the idele norm. We write $`\chi_f(\alpha_s)^{-1/f}`$ for the principal vacuum root, the complex number attached to $`(P,s)`$ by

```math
\chi_f(\alpha_s)^{-1/f}
=\bigl(\chi_f(\alpha_s)^{-1}\bigr)^{1/f}
=\left(\upsilon(\widetilde\alpha_s)^{-1}\sqrt{|\widetilde\alpha_s|_{\mathbb A_E}}\right)^{1/f}.
```

Here $`f`$ is viewed as a complex number, the square root is the nonnegative real square root viewed in $`\mathbb C`$, and the exponentiation is principal complex exponentiation. Thus the power uses the argument in $`(-\pi,\pi]`$ and gives the principal $`f`$-th root. The base is nonzero because $`\chi_f`$ is a monoid homomorphism and $`\alpha_s`$ is invertible, and $`f\ge 1`$ because $`E`$ is a number field.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/PeriodDefs.lean#L13-L13)

```lean
/-- The principal f-th root of the complex number υ(α)⁻¹|α|^(1/2), where α = `Parameters.α` and f
is the number of infinite places of E. -/
noncomputable def Parameters.vacuumRoot P s := (chiFin (α P s))⁻¹ ^ (numInfPlaces (P.E s) : ℂ)⁻¹
```
