---
type: definition
title: "The ℓ-adic avatar of the base change of ϑ⁻¹"
status: draft
depends_on: [grh_data_tame_char, lib_algebraic_hecke_character, grh_weil_data, grh_unram_cm_field, grh_the_prime, grh_padic_iso, grh_aut_char, grh_has_weight_to_algebraic, grh_avatar, grh_artin_map_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Data.TameChar.invAvatar"
  module: "New.Selmer.LevelPlacesChosen"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/LevelPlacesChosen.lean"
  lines: "59-60"
  statement_hash: "fa5f8c0270f3"
  proof_hash: "1ed435c98b9f"
uses_definitions: [grh_data_e]
---

## Statement

**Setting.** Let $`P`$ be parameters and $`D`$ admissible data for $`P`$, and let $`s`$ be the exponent of $`D`$. Write $`E=E(P,s)`$ for the [CM field attached](grh_data_e.md) to $`D`$, equipped with its CM type, its [Weil data](grh_weil_data.md) $`\mathcal W_E`$, and its embedding $`E\hookrightarrow\Omega`$ as a [CM number field containing a primitive](grh_unram_cm_field.md) $`5040`$-th root of unity. Let $`\ell`$ be [the fixed prime](grh_the_prime.md), with a [chosen ring isomorphism](grh_padic_iso.md) $`\iota_\ell:\mathbb C\xrightarrow{\sim}\overline{\mathbb Q}_\ell`$. Let $`G_E=\mathrm{Gal}(\Omega/E)`$ be the absolute Galois group of $`E`$, where $`\Omega`$ is the fixed algebraic closure of $`\mathbb Q`$ and $`E`$ embeds in $`\Omega`$ via the given embedding.

**Input.** Let $`\vartheta`$ be a [weight-zero tame character](grh_data_tame_char.md) for $`D`$. It consists of the following data and conditions.
- Its underlying automorphic character $`\vartheta_{\mathrm{aut}}\in\widehat{[U(1)]}`$, a [continuous circle-valued character](grh_aut_char.md) of $`U(1)(\mathbb A_E)`$ trivial on rational points.
- A finite set $`Q`$ of finite places of $`E`$.
- A family $`\psi=(\psi_w)_w`$ of residue-field characters, such that $`\vartheta_{\mathrm{aut}}`$ has weight $`0`$ and tame part $`\psi`$.
- $`\psi_w=1`$ for every $`w\notin Q`$.
- $`\overline w\notin Q`$ for every $`w\in Q`$.
- $`gN`$ is coprime to $`\prod_{w\in Q}q_w`$, where $`g=g_0g_1`$ is the product of the two primes of $`D`$, $`N`$ is the chosen prime level, and $`q_w`$ is the absolute norm of $`w`$.

**Definition.** We write $`\psi_{\vartheta,\iota_\ell}:G_E\to\overline{\mathbb Q}_\ell`$ for the monoid homomorphism obtained by composing the homomorphism $`\mu`$ below with the inclusion of $`\overline{\mathbb Q}_\ell^\times`$ in $`\overline{\mathbb Q}_\ell`$:
```math
\psi_{\vartheta,\iota_\ell}(g)=\mu(g)\in\overline{\mathbb Q}_\ell\qquad(g\in G_E),
```
where the data are built as follows.
1. Since $`\vartheta_{\mathrm{aut}}`$ has weight $`0`$ and tame part $`\psi`$, the inverse character $`\nu=\vartheta_{\mathrm{aut}}^{-1}`$ has weight $`-0=0`$ at every place and tame part $`\psi^{-1}`$. No inverse of tame characters for $`D`$ is used.
2. Let $`A=\nu^{\mathrm{alg}}_{0,0}\in\mathrm{Hecke}^{\mathrm{alg}}(E)`$ be the [algebraic Hecke character attached](grh_has_weight_to_algebraic.md) to $`\nu`$ with $`k=0`$ and $`j=0`$, using the Weil data of $`E`$; here $`\mathrm{Hecke}^{\mathrm{alg}}(E)`$ is the group of [algebraic Hecke characters](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md). Then $`A`$ is a pair $`(\theta,n)`$. The finite-idele character $`\theta`$ is the finite part of the base change $`x\mapsto\nu(x/\bar x)`$. The factor $`(\upsilon^0)^{-1}`$ and the twist by $`\lvert\cdot\rvert^{j-k/2}`$ (a square root of the finite idele norm raised to $`k=0`$) are trivial. The infinity type $`n`$ is $`j+(e-k)=0`$ and $`j-e=0`$ at every embedding.
3. Let $`\mu=\mathrm{av}(A):G_E\to\overline{\mathbb Q}_\ell^{\times}`$ be the $`\ell`$-adic [avatar](grh_avatar.md) of $`A`$. Here $`\mathrm{av}`$ is the chosen homomorphism from algebraic Hecke characters to Galois characters, evaluated at $`A`$. The homomorphism $`\mu`$ is continuous. Whenever $`x`$ is a finite idele and $`g\in G_E`$ with $`\mathrm{Art}(x)`$ equal to the class of $`g`$ in the topological abelianization,

   $`\displaystyle \mu(g)=\iota_\ell(\theta(x))\cdot\prod_\sigma\widehat{(\iota_\ell\circ\sigma)}(x)^{n_\sigma}.`$

   Here $`\mathrm{Art}`$ is the chosen [global Artin map on finite ideles](grh_artin_map_2.md), and $`\widehat{(\iota_\ell\circ\sigma)}`$ is the extension to the finite adeles of $`\iota_\ell\circ\sigma`$, with values in $`\overline{\mathbb Q}_\ell`$, at the place induced by $`\iota_\ell\circ\sigma`$. Since $`n=0`$ the product is $`1`$, so $`\mu(g)=\iota_\ell(\theta(x))`$.
4. The inclusion $`\overline{\mathbb Q}_\ell^\times\hookrightarrow\overline{\mathbb Q}_\ell`$ of the units into the field is the last step of the composite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/LevelPlacesChosen.lean#L59-L60)

```lean
/-- The ℓ-adic avatar, through ι, of the base change to E of ϑ⁻¹: a character of the absolute
Galois group of E with values in ℚ̄_ℓ. -/
noncomputable def Data.TameChar.invAvatar (ϑ : D.TameChar) : AbsGal D →* PadicAlgCl ℓ :=
  (coeHom _).comp (ϑ.hasWeight.inv.toAlgebraic 0 0).avatar
```
