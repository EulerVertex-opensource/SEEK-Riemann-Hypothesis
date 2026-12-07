---
type: lemma
title: "Determinant of a level-K_f element under an automorphic character equals the tame-part character mod 𝔪"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_modulus_2, grh_aut_char, grh_has_weight, grh_char_of_tame_part, grh_modulus_places]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AutChar.HasWeight.apply_det_eq_charOfTamePart"
  module: "Lib.ClassField.HeckeCharacter.LevelModulus"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/HeckeCharacter/LevelModulus.lean"
  lines: "82-86"
  statement_hash: "54a05af0ffeb"
  proof_hash: "9d9dcaa7dc0d"
---

## Statement

Let $`E`$ be a number field with a [CM type](../definitions/grh_cm_type_2.md), so that it has a chosen complex embedding at each infinite place. Let $`n`$ be a finite index set. Let $`\mathfrak m`$ be a [modulus](../definitions/grh_modulus_2.md) of $`E`$, meaning a nonzero ideal of $`\mathcal O_E`$ not divisible by both $`w`$ and its conjugate, and let $`s\colon n\to\{\pm1\}`$ be a sign vector. A character of a finite residue field $`k_w`$ is a multiplicative character $`k_w\to\mathbb C`$, extended by $`0`$ at $`0`$. In particular $`\psi_w(0)=0`$ even when $`\psi_w`$ is trivial on units. The weight $`e`$ is a function from the set $`V_E^\infty`$ of infinite places of $`E`$ to $`\mathbb Z`$. Let $`\nu\in\widehat{[U(1)]}`$ be a [continuous circle-valued character of the norm-one adeles](../definitions/grh_aut_char.md) of $`E`$, trivial on $`E`$, and let $`\psi=(\psi_w)_w`$ be a family of such residue characters. Assume that $`\nu`$ [has weight](../definitions/grh_has_weight.md) $`e`$ with tame residue characters $`\psi`$. This means that only finitely many $`\psi_w`$ are nontrivial, and that $`\nu(u)=\prod_v u_v^{e(v)}\cdot\prod^{\mathrm{fin}}_w\psi_w(u_f\bmod w)`$ whenever $`u`$ has integral finite part. Assume also $`\psi_w=1`$ for every finite place $`w`$ not dividing $`\mathfrak m`$. Let $`G_f=G_f(E,n)`$ be the [finite adelic unitary group](../definitions/grh_gf.md). Let $`G_f=G_f(E,n)`$ be the [finite adelic unitary group](../definitions/grh_gf.md). Then for every $`k`$ in $`K_0=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$,
$`\nu(\det_f(k))=\chi_\psi(\det(\mathrm{red}_{\mathfrak m}(k)))`$ in $`\mathbb C`$. Here $`\det_f(k)`$ is the determinant of $`(1,k)`$ in the [adelic unitary group](../definitions/grh_g.md) $`G=G_\infty\times G_f`$ for the sign vector $`s`$, with the determinant viewed as a norm-one adele. The element $`\mathrm{red}_{\mathfrak m}(k)\in\mathrm{GL}_n(\mathcal O_E/\mathfrak m)`$ is the entrywise reduction along the chosen ring map $`\mathrm{red}_{\mathfrak m}\colon\widehat{\mathcal O}_E\to\mathcal O_E/\mathfrak m`$. The [character](../definitions/grh_char_of_tame_part.md) $`\chi_\psi=\prod_{w\mid\mathfrak m}\psi_w`$ is the multiplicative character $`x\mapsto\prod_{w\mid\mathfrak m}\psi_w(x\bmod w)`$ of the ring $`\mathcal O_E/\mathfrak m`$. Each factor uses the residue map $`\mathrm{red}^{\mathfrak m}_w\colon\mathcal O_E/\mathfrak m\to k_w`$.

## Proof

The norm-one adele $`\det_f(k)`$ has archimedean component $`1`$ and finite part $`\det(k)`$, a unit of $`\widehat{\mathcal O}_E`$. So the weight formula gives $`\nu(\det_f(k))=\prod_w\psi_w(\det(k)\bmod w)`$, where only the places $`w\mid\mathfrak m`$ contribute because $`\psi_w=1`$ otherwise. For $`w\mid\mathfrak m`$, reduction at $`w`$ factors through $`\mathrm{red}_{\mathfrak m}`$ and commutes with determinants, since ring homomorphisms do. The product is therefore $`\chi_\psi(\det(\mathrm{red}_{\mathfrak m}(k)))`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/HeckeCharacter/LevelModulus.lean#L82-L86)

```lean
lemma AutChar.HasWeight.apply_det_eq_charOfTamePart {E : Type} [Field E] [CMType E] {𝔪 : Modulus E}
    {ν : AutChar E} {e :
  InfinitePlace E → ℤ} {s : n → _} {ψ} (a : HasWeight ν e ψ) (b : ∀ w ∉ 𝔪.places, ψ w = 1) k :
  ν.1 (detFin s k.1) = 𝔪.charOfTamePart ψ (𝔪.reductionK₀ k).1.det := by
    simp [a.apply_det_eq_prod Subtype.val_injective (by simpa), charOfTamePart, det_apply]
```
