---
type: lemma
title: "Galois conjugates of the vacuum root have a fixed absolute value"
status: draft
source:
  kind: note
depends_on: [grh_phi_mul, grh_v_alpha_mul_rel_different_gen, grh_different_eq_span_rel_different_gen_mul]
uses_definitions: [grh_parameters_2, grh_parameters_e, grh_parameters_k, grh_vacuum_root, grh_weil_data, grh_chi_fin, grh_gal_of_place, grh_rel_different_gen]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.norm_gal_vacuumRoot"
  module: "New.Curve.PeriodDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/PeriodDefs.lean"
  lines: "19-30"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, let $`E=E(P,s)`$ be the [cyclotomic field](../definitions/grh_parameters_e.md) attached to $`P`$ and $`s`$, with its fixed Weil datum, and let $`K=K(P)=\mathbb Q(i\sqrt d)`$ be the [imaginary quadratic field](../definitions/grh_parameters_k.md). Write $`v_s=\chi_f(\alpha_s)^{-1/f}`$ for the [vacuum root](../definitions/grh_vacuum_root.md), and $`\mathrm{rd}_E=|\mathrm{disc}(\mathcal O_E)|^{1/[E:\mathbb Q]}`$ for the root discriminant of $`E`$. Then for every field automorphism $`\sigma`$ of $`\mathbb C`$ fixing $`K`$ pointwise,
```math
|\sigma(v_s)|^2=\frac{\mathrm{rd}_E}{\sqrt d}.
```

## Proof

Write $`f`$ for the number of infinite places of $`E`$, so that $`[E:\mathbb Q]=2f`$ and $`[E:K]=f`$, write $`\alpha=\alpha_s`$, $`\widetilde\alpha`$ for the idele with finite part $`\alpha`$ and infinite components $`1`$, $`\upsilon`$ for the splitting character of the [Weil datum](../definitions/grh_weil_data.md), and $`|\cdot|_w`$ for the normalized absolute value at a finite place $`w`$. By the [definition of the vacuum root](../definitions/grh_vacuum_root.md), $`v_s^f=\chi_f(\alpha)^{-1}`$.

**Claim 1.** There is $`h\ge1`$ such that $`\chi_f(\alpha)^h\in K`$.

*Proof.* Let $`h`$ be the class number of $`E`$. The ideal of $`\alpha^h`$ is principal, so there is $`y\in E^\times`$ with $`v_w(\alpha_w^h)=v_w(y)`$ at every finite place $`w`$. The idele $`u=y^{-1}\widetilde\alpha^h`$ has finite part in $`\widehat{\mathcal O}_E^\times`$ and infinite components $`\Phi_w(y)^{-1}`$. Since $`\upsilon`$ is trivial on principal ideles and by its value on such ideles, $`\upsilon(\widetilde\alpha)^h=\upsilon(u)=\prod_w\overline{\Phi_w(y)}/|\Phi_w(y)|`$, and by the product formula $`|\widetilde\alpha|_{\mathbb A}^h=|u|_{\mathbb A}=\prod_w|\Phi_w(y)|^{-2}`$. By the [definition](../definitions/grh_chi_fin.md) of $`\chi_f`$,

```math
\chi_f(\alpha)^h=\upsilon(\widetilde\alpha)^h\,|\widetilde\alpha|_{\mathbb A}^{-h/2}=\prod_w\overline{\Phi_w(y)}=\prod_w\Phi_w(\bar y).
```

The chosen embeddings are $`\Phi_w=\lambda\circ\sigma_w`$, where $`\lambda`$ is the fixed $`K`$-embedding of $`E`$ and $`w\mapsto\sigma_w`$ is the [bijection of the infinite places](../definitions/grh_gal_of_place.md) with $`\mathrm{Gal}(E/K)`$ (compare [the composition rule for the chosen embeddings](grh_phi_mul.md)). Hence the product is $`\lambda(N_{E/K}(\bar y))\in K`$.

**Claim 2.** $`|\widetilde\alpha|_{\mathbb A}=\mathrm{rd}_E^{\,f}/d^{f/2}`$.

*Proof.* Let $`\delta=\delta_{E/K}`$ be the [relative different generator](../definitions/grh_rel_different_gen.md). By [the valuation](grh_v_alpha_mul_rel_different_gen.md) of $`\alpha\bar\alpha\delta`$, $`|\alpha_w|_w\,|\bar\alpha_w|_w\,|\delta|_w=1`$ at every finite place $`w`$. Complex conjugation permutes the finite places and preserves their absolute values, so $`|\widetilde{\bar\alpha}|_{\mathbb A}=|\widetilde\alpha|_{\mathbb A}`$, and the product formula for $`\delta`$ gives

```math
|\widetilde\alpha|_{\mathbb A}^2=\prod_{w\text{ finite}}|\delta|_w^{-1}=\prod_{v\text{ infinite}}|\Phi_v(\delta)|^2=|N_{E/\mathbb Q}(\delta)| .
```

By [the generator of the absolute different](grh_different_eq_span_rel_different_gen_mul.md), $`\mathfrak D_{E/\mathbb Q}=(\delta\sqrt{-d})`$, and the absolute norm of the different is $`|\mathrm{disc}(\mathcal O_E)|`$. Since $`|N_{E/\mathbb Q}(\sqrt{-d})|=N_{K/\mathbb Q}(\sqrt{-d})^{f}=d^f`$, we get $`|N_{E/\mathbb Q}(\delta)|=|\mathrm{disc}(\mathcal O_E)|/d^f=\mathrm{rd}_E^{\,2f}/d^f`$, which gives the claim.

Now let $`\sigma`$ fix $`K`$ pointwise and take $`h`$ from Claim 1. Then $`\sigma(v_s)^{fh}=\sigma(\chi_f(\alpha)^{-h})=\chi_f(\alpha)^{-h}`$, so $`|\sigma(v_s)|^{fh}=|\chi_f(\alpha)|^{-h}`$. Since $`\upsilon`$ takes values in the unit circle, $`|\chi_f(\alpha)|=|\widetilde\alpha|_{\mathbb A}^{-1/2}`$, and Claim 2 gives

```math
|\sigma(v_s)|^2=|\chi_f(\alpha)|^{-2/f}=|\widetilde\alpha|_{\mathbb A}^{1/f}=\frac{\mathrm{rd}_E}{\sqrt d}.
```

## Formalization

```lean
lemma Parameters.norm_gal_vacuumRoot P s (σ : Gal(ℂ/K P)) : ‖σ (vacuumRoot P s)‖ ^ 2 =
  rootDiscr (P.E s) / √P.d :=
```
