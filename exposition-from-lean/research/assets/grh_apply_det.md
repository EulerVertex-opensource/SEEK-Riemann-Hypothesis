---
type: lemma
title: "Tame characters on determinants of the integral finite adelic unitary group"
status: draft
source:
  kind: note
depends_on: [grh_apply_det_eq_char_of_tame_part]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_cm_type_2, grh_modulus_2, grh_aut_char, grh_is_tame_for, grh_has_weight]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "IsTameFor.apply_det"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "96-99"
---

## Statement

Let $`n`$ be a finite index set and let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md). Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, let $`\nu\in\widehat{[U(1)]}`$ be a [continuous character of the norm-one adeles trivial on diagonal field elements](../definitions/grh_aut_char.md), let $`e\colon V_E^\infty\to\mathbb Z`$, let $`\chi`$ be a complex-valued multiplicative character of the residue ring $`\mathcal O_E/\mathfrak m`$, and let $`s\colon n\to\mathbb Z^\times`$ be a sign vector.

Assume that $`\nu`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m`$, the weight $`e`$ and the character $`\chi`$. Then for every $`k`$ in the [integral subgroup](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) $`K_0=K_0(E,n)`$ of the finite adelic unitary group,

```math
\nu\bigl(\det_f(k)\bigr)=\chi\bigl(\det\mathrm{red}_{\mathfrak m}(k)\bigr),
```

where $`\det_f`$ is the determinant of the finite unitary element $`(1,k)`$ in the adelic unitary group $`G(E,s)`$, $`\mathrm{red}_{\mathfrak m}(k)\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ is the entrywise reduction modulo $`\mathfrak m`$, and the circle-valued left side is viewed in $`\mathbb C`$.

## Proof

Since $`\nu`$ is [tame](../definitions/grh_is_tame_for.md) for $`\mathfrak m`$, $`e`$ and $`\chi`$, there is a family $`\psi=(\psi_w)`$ of residue characters such that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$ (condition 1), $`\psi_w=1`$ for every $`w\nmid\mathfrak m`$ (condition 2), and $`\chi(x)=\prod_{w\mid\mathfrak m}\psi_w(x\bmod w)`$ on $`\mathcal O_E/\mathfrak m`$ (condition 3), that is, $`\chi=\chi_\psi`$. The [determinant formula for characters with tame residue characters](grh_apply_det_eq_char_of_tame_part.md) then gives $`\nu(\det_f(k))=\chi_\psi(\det\mathrm{red}_{\mathfrak m}(k))=\chi(\det\mathrm{red}_{\mathfrak m}(k))`$.

## Formalization

```lean
lemma IsTameFor.apply_det {E : Type} [Field E] [CMType E] {𝔪 : Modulus E}
    {ν : AutChar E} {e : InfinitePlace E → ℤ} {χ :
  MulChar 𝔪.ResRing ℂ} {s : n → _} (h : IsTameFor 𝔪 ν e χ) k : ν.1 (detFin s k.1) =
  χ (𝔪.reductionK₀ k).1.det :=
```
