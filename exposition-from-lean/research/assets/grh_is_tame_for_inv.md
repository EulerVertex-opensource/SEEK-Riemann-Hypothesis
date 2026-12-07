---
type: lemma
title: "Tameness for a modulus under inversion"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_modulus_2, grh_aut_char, grh_is_tame_for]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameFor.inv"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "88-90"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$. Let $`\nu\in\widehat{[U(1)]}`$ be a [continuous character of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\chi`$ be a complex-valued multiplicative character of the residue ring $`\mathcal O_E/\mathfrak m`$. If $`\nu`$ is [tame for the modulus](../definitions/grh_is_tame_for.md) $`\mathfrak m`$, the weight $`e`$ and the character $`\chi`$, then $`\nu^{-1}`$ is tame for the modulus $`\mathfrak m`$, the weight $`-e`$ and the character $`\chi^{-1}`$. Here $`(-e)(v)=-e(v)`$ at each infinite place $`v`$, and the inverse character $`\chi^{-1}`$ takes reciprocal values on units and vanishes on nonunits.

## Proof

Let $`\psi=(\psi_w)`$ witness that $`\nu`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m`$, $`e`$ and $`\chi`$; we show that the inverse characters $`\psi_w^{-1}`$ witness tameness of $`\nu^{-1}`$ for $`\mathfrak m`$, $`-e`$ and $`\chi^{-1}`$. If $`u\in U(1)(\mathbb A)`$ has integral finite part, then each finite component $`u_w`$ is a unit: the relation $`uu^*=1`$ writes $`u_w^{-1}`$ as the conjugate of the integral component $`u_{\bar w}`$. Hence $`\mathrm{red}_w(u_f)\in k_w^\times`$, and also $`u_v\ne0`$ at the infinite places. In particular each value $`\psi_w(\mathrm{red}_w(u_f))`$ is nonzero.

Condition 1: $`\psi_w^{-1}\ne1`$ exactly when $`\psi_w\ne1`$, so finitely many are nontrivial. For $`u`$ with integral finite part, inverting the formula for $`\nu(u)`$ factor by factor gives $`\nu^{-1}(u)=\prod_vu_v^{-e(v)}\prod^{\mathrm{fin}}_w\psi_w^{-1}(\mathrm{red}_w(u_f))`$, since a factor $`\psi_w^{-1}(\mathrm{red}_w(u_f))`$ differs from $`1`$ exactly when $`\psi_w(\mathrm{red}_w(u_f))`$ does. Condition 2 is unchanged. Condition 3: for a unit $`x`$ of $`\mathcal O_E/\mathfrak m`$, both sides are the inverses of the two sides for $`\chi`$. For a nonunit $`x`$, $`\chi^{-1}(x)=0`$; and $`x`$ lies in a maximal ideal of $`\mathcal O_E/\mathfrak m`$, which corresponds to some $`w\in S_{\mathfrak m}`$, so $`\rho_w(x)=0`$ and the factor $`\psi_w^{-1}(0)=0`$ makes the product, over the finite set $`S_{\mathfrak m}`$, vanish.

## Formalization

```lean
lemma IsTameFor.inv {E : Type} [Field E] [CMType E] {𝔪 : Modulus E}
    {ν e χ} (h : IsTameFor 𝔪 ν e χ) : IsTameFor 𝔪 ν⁻¹ (-e)
  χ⁻¹
```
