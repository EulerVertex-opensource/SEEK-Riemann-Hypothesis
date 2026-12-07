---
type: lemma
title: "The period factor times a conjugate integral coordinate is p-adically bounded"
status: draft
source:
  kind: note
depends_on: [grh_norm_map_chi_fin, grh_phi_algebra_map, grh_phi_mul, grh_valuation_map_rel_different_gen]
uses_definitions: [grh_parameters_2, grh_parameters_e, grh_period_factor, grh_place_embedding, grh_rel_different_gen, grh_vacuum_root, grh_parameters_alpha]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Parameters.norm_periodFactor_mul_conj_le_one"
  module: "New.Curve.TightFrameExists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/TightFrameExists.lean"
  lines: "45-48"
---

## Statement

Let $`P`$ be a [parameter record](../definitions/grh_parameters_2.md), let $`s\in\mathbb N`$, let $`E=E(P,s)`$ be the [field attached](../definitions/grh_parameters_e.md) to $`P`$ and $`s`$ with its fixed Weil datum and finite idele $`\alpha`$, let $`p`$ be a prime, and let $`\iota_p\colon\mathbb C\to\mathbb C_p`$ be a $`p`$-adic place of $`\mathbb C`$. Let $`\varpi_s`$ be the [period factor](../definitions/grh_period_factor.md). Let $`y\in E`$ be such that its finite adelic image $`c_f(y)=\alpha^{-1}y`$ lies in $`\widehat{\mathcal O}_E`$. Then for every infinite place $`\tau`$ of $`E`$, with [chosen embedding](../definitions/grh_place_embedding.md) $`\Phi_\tau`$,
```math
\bigl|\iota_p\bigl(\varpi_s\,\overline{\Phi_\tau(y)}\bigr)\bigr|_p\le1 .
```

## Proof

Write $`f`$ for the number of infinite places of $`E`$, $`\delta=\delta_{E/K}`$ for the [relative different generator](../definitions/grh_rel_different_gen.md) and $`c_0=(1+i\sqrt d)/2`$. For an infinite place $`v`$ put $`\sigma_v(t)=\iota_p(\Phi_v(\bar t))`$ for $`t\in E`$, where $`\bar t`$ is the CM conjugation, and let $`\hat\sigma_v\colon\mathbb A_{E,f}\to\mathbb C_p`$ be its extension to the finite adeles (projection to the completion $`E_{w_v}`$ at the finite place $`w_v`$ induced by $`\sigma_v`$, followed by the continuous extension of $`\sigma_v`$). It is multiplicative, restricts to $`\sigma_v`$ on $`E`$, and satisfies $`|\hat\sigma_v(z)|_p\le1`$ whenever $`z\in\widehat{\mathcal O}_E`$, since $`\sigma_v`$ maps $`\mathcal O_{E,w_v}`$ into the valuation ring of $`\mathbb C_p`$.

**Claim.** For every infinite place $`\tau`$ of $`E`$, $`|\iota_p(\varpi_s)|_p=|\hat\sigma_\tau(\alpha)|_p^{-1}`$.

*Proof of the claim.* By the [definition of the period factor](../definitions/grh_period_factor.md), $`\varpi_s=v_s/u_0`$ with $`|\iota_p(u_0)|_p=1`$, and the [vacuum root](../definitions/grh_vacuum_root.md) satisfies $`v_s^f=\chi_f(\alpha)^{-1}`$. By [the norm formula for the finite-idele character](grh_norm_map_chi_fin.md),

```math
|\iota_p(\varpi_s)|_p^f=|\iota_p(\chi_f(\alpha))|_p^{-1}=\prod_{v}|\hat\sigma_v(\alpha)|_p^{-1},
```

the product over the infinite places of $`E`$. It therefore suffices to show that $`|\hat\sigma_v(\alpha)|_p`$ does not depend on $`v`$. By the [definition](../definitions/grh_parameters_alpha.md) of $`\alpha`$, $`\hat\sigma_v(\alpha)=\sigma_v(\delta)^{-1}`$ if $`c_0\in\mathfrak p_{w_v}`$ and $`\hat\sigma_v(\alpha)=1`$ otherwise. Since $`c_0`$ lies in $`K`$ and every $`\Phi_v`$ is the identity on $`K`$ ([the chosen embeddings fix](grh_phi_algebra_map.md) $`K`$), $`\sigma_v(c_0)=\iota_p(\bar c_0)`$ for every $`v`$, so the condition $`c_0\in\mathfrak p_{w_v}`$, which says $`|\sigma_v(c_0)|_p<1`$, is independent of $`v`$. When it holds, write $`\Phi_v=\Phi_\tau\circ g`$ with $`g\in\mathrm{Gal}(E/K)`$ ([the embeddings differ by automorphisms](grh_phi_mul.md)), so that $`\sigma_v(\delta)=\iota_p(\Phi_\tau(h(\delta)))`$ for the automorphism $`h=g\circ c`$ of $`E`$, $`c`$ the CM conjugation. The absolute value $`t\mapsto|\iota_p(\Phi_\tau(t))|_p`$ on $`E`$ is a power of the valuation at the finite place it induces, and [automorphisms preserve every valuation](grh_valuation_map_rel_different_gen.md) of $`\delta`$, so $`v_w(h(\delta))=v_w(\delta)=v_w(c(\delta))`$ at every finite place $`w`$. Hence $`|\sigma_v(\delta)|_p=|\sigma_\tau(\delta)|_p`$, and the product above equals $`|\hat\sigma_\tau(\alpha)|_p^{-f}`$. Taking positive $`f`$-th roots proves the claim.

Now fix $`\tau`$. Complex conjugation on $`\mathbb C`$ corresponds to the CM conjugation of $`E`$ under every embedding, so $`\overline{\Phi_\tau(y)}=\Phi_\tau(\bar y)`$ and $`\iota_p(\overline{\Phi_\tau(y)})=\sigma_\tau(y)=\hat\sigma_\tau(y)`$. By the claim and multiplicativity of $`\hat\sigma_\tau`$,

```math
\bigl|\iota_p\bigl(\varpi_s\,\overline{\Phi_\tau(y)}\bigr)\bigr|_p=|\hat\sigma_\tau(\alpha)|_p^{-1}\,|\hat\sigma_\tau(y)|_p=\bigl|\hat\sigma_\tau(\alpha^{-1}y)\bigr|_p .
```

By hypothesis $`\alpha^{-1}y=c_f(y)\in\widehat{\mathcal O}_E`$, so the right-hand side is at most $`1`$.

## Formalization

```lean
lemma Parameters.norm_periodFactor_mul_conj_le_one {y} (h :
  finiteImage id y ∈ Ô (P.E s)) τ : ‖ιₚ (P.periodFactor s * conj (Φ τ y))‖ ≤ 1 :=
```
