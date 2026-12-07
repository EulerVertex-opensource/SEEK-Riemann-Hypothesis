---
type: definition
title: "The $p$-adic avatar homomorphism for algebraic Hecke characters"
status: draft
depends_on: [lib_algebraic_hecke_character, lib_ladic_character_of_hecke_character]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AlgHeckeChar.avatar"
  module: "Lib.ClassField.Global.Avatars"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/ClassField/Global/Avatars.lean"
  lines: "256-256"
  statement_hash: "6b223b745a6b"
  proof_hash: "6ace7dc144f7"
uses_definitions: []
---

## Statement

Let $`K'`$ be a totally complex number field with a chosen embedding into the fixed algebraic closure $`\Omega`$ of $`\mathbb Q`$. Let $`p`$ be a prime and fix a ring isomorphism $`\iota_p\colon\mathbb C\xrightarrow{\sim}\overline{\mathbb Q_p}`$. Write $`G=\mathrm{Gal}(\Omega/K')`$ and let $`\mathbb A_{K',f}`$ be the ring of finite adeles of $`K'`$.

The group $`\mathrm{Hecke}^{\mathrm{alg}}(K')`$ of [algebraic Hecke characters](../library/schappacher_periods_hecke_characters/definitions/lib_algebraic_hecke_character.md) consists of pairs $`(\theta,n)`$ where $`\theta\colon\mathbb A_{K',f}^{\times}\to\mathbb C^{\times}`$ is a group homomorphism with open kernel and $`n`$ assigns an integer $`n_\sigma`$ to each field embedding $`\sigma\colon K'\hookrightarrow\mathbb C`$. The pair must satisfy, for every $`a\in K'^{\times}`$,

```math
\theta(a_f)=\prod_{\sigma:K'\hookrightarrow\mathbb C}\sigma(a)^{-n_\sigma},
```

where $`a_f`$ is the diagonal finite idele of $`a`$. The group law multiplies the characters pointwise and adds their infinity types.

The $`p`$-adic avatar is the homomorphism

```math
\mathrm{av}\colon\mathrm{Hecke}^{\mathrm{alg}}(K')\longrightarrow
\mathrm{Hom}(G,\overline{\mathbb Q_p}^{\times})
```

chosen among the homomorphisms provided by the existence of the $`p`$-adic avatar homomorphism. The target is the group of multiplicative homomorphisms under pointwise multiplication. For every $`(\theta,n)`$, the homomorphism $`\mu=\mathrm{av}(\theta,n)`$ is continuous for the profinite topology on $`G`$ and the $`p`$-adic topology on the target units. For every $`x\in\mathbb A_{K',f}^{\times}`$ and every $`g\in G`$, if $`\mathrm{Art}(x)=[g]`$ in the topological abelianization $`G/\overline{[G,G]}`$, then

```math
\mu(g)=\iota_p(\theta(x))\prod_{\sigma:K'\hookrightarrow\mathbb C}
\left(\widehat{\iota_p\circ\sigma}(x)\right)^{n_\sigma}.
```

Here $`\mathrm{Art}`$ is the global Artin map on finite ideles and $`[g]`$ is the quotient class of $`g`$. For each $`\sigma`$, $`\widehat{\iota_p\circ\sigma}`$ is the extension of $`\iota_p\circ\sigma`$ to the finite adeles: it evaluates the finite adele at the place above $`p`$ induced by $`\iota_p\circ\sigma`$ and then applies the chosen continuous extension of that embedding to the completion at that place. The displayed equality is in $`\overline{\mathbb Q_p}`$, with units viewed as field elements. Each factor raised to an integer power is nonzero because the ring homomorphism sends units to units.

## Relation to the standard definition

Take $`\ell=p`$ and $`\iota=\iota_p`$. Then $`\mathrm{av}(\theta,n)`$ is the $`\ell`$-adic character $`\psi_{\theta^{-1},\iota_p}`$ that The $`\ell`$-adic [character attached to an algebraic Hecke character](../library/serre_abelian_ladic_representations/definitions/lib_ladic_character_of_hecke_character.md) attaches to the algebraic Hecke character $`(\theta^{-1},n)`$, whose infinity type in that definition's convention is $`m=n`$. The inverse appears because the global Artin map of this project is the geometric one, $`\mathrm{Art}(x)=\mathrm{Art}_{K'}(x)^{-1}`$ on finite ideles (see [Global Artin map on finite ideles](grh_artin_map_2.md)). Thus $`\mathrm{Art}(x)=[g]`$ means $`\mathrm{Art}_{K'}(x^{-1})=[g]`$, and the library formula at $`x^{-1}`$ is the displayed formula above; the character is unique because it is continuous and the image of the Artin map is dense.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/ClassField/Global/Avatars.lean#L256-L256)

```lean
/-- The p-adic avatar: a chosen homomorphism sending the algebraic Hecke character (θ, n) to the
continuous character μ of Gal(Ω/K') with μ(Art x) = ι(θ(x)) ∏_σ (ισ)(x_p)^{n_σ}. -/
noncomputable def AlgHeckeChar.avatar := exists_avatar (K' := K').choose
```
