---
type: lemma
title: "Multiplication by a character with trivial tame part preserves tameness at a fixed modulus"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_modulus_2, grh_aut_char, grh_is_tame_for, grh_has_weight]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameFor.mul"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "92-94"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), and let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$. Let $`\nu\in\widehat{[U(1)]}`$ be a [continuous character of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), let $`e`$ be an integer-valued function on the infinite places of $`E`$, and let $`\chi`$ be a complex-valued multiplicative character of the residue ring $`\mathcal O_E/\mathfrak m`$. Assume that $`\nu`$ is [tame for the modulus](../definitions/grh_is_tame_for.md) $`\mathfrak m`$, the weight $`e`$ and the character $`\chi`$. Let $`\mu\in\widehat{[U(1)]}`$ and let $`d`$ be an integer-valued function on the infinite places of $`E`$ such that $`\mu`$ [has weight](../definitions/grh_has_weight.md) $`d`$ with trivial tame residue characters, that is, with $`\psi_w=1`$ at every finite place $`w`$. Then $`\nu\mu`$ is tame for the modulus $`\mathfrak m`$, the weight $`e+d`$ (the pointwise sum) and the character $`\chi`$.

## Proof

Let $`\psi=(\psi_w)`$ witness that $`\nu`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m`$, $`e`$ and $`\chi`$; the same family witnesses tameness of $`\nu\mu`$ for $`\mathfrak m`$, $`e+d`$ and $`\chi`$. Conditions 2 and 3 do not involve the automorphic character and are unchanged. For condition 1, let $`u\in U(1)(\mathbb A)`$ have integral finite part. Then each finite component $`u_w`$ is a unit: the relation $`uu^*=1`$ writes $`u_w^{-1}`$ as the conjugate of the integral component $`u_{\bar w}`$. Hence $`\mathrm{red}_w(u_f)\in k_w^\times`$, and also $`u_v\ne0`$ at the infinite places. So every factor of the trivial residue characters is $`1`$, and the [weight condition](../definitions/grh_has_weight.md) for $`\mu`$ reads $`\mu(u)=\prod_vu_v^{d(v)}`$. Multiplying by the formula for $`\nu(u)`$ and using $`u_v\ne0`$ gives

```math
(\nu\mu)(u)=\prod_vu_v^{e(v)+d(v)}\prod^{\mathrm{fin}}_w\psi_w\bigl(\mathrm{red}_w(u_f)\bigr).
```

## Formalization

```lean
lemma IsTameFor.mul {E : Type} [Field E] [CMType E] {𝔪 : Modulus E}
    {ν e χ} (h : IsTameFor 𝔪 ν e χ) {μ d} (a : μ.HasWeight d 1) :
    IsTameFor 𝔪 (ν * μ) (e + d) χ
```
