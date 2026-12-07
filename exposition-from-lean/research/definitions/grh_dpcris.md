---
type: definition
title: "Potentially crystalline periods of a representation"
status: draft
depends_on: [grh_fixed_periods, lib_amax_bmax, lib_dpcris]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Dpcris"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "77-77"
  statement_hash: "72310130e578"
  proof_hash: "74cbb8b0052c"
---

## Statement

Let $`p`$ be a prime number and let $`G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$. Let $`\Gamma`$ be a group equipped with a group homomorphism $`j\colon\Gamma\to G_p`$ whose image is open. Let $`R`$ be a commutative $`\mathbb Z_p`$-algebra and let $`T`$ be an additive abelian group with $`R`$-module and $`\mathbb Z_p`$-module structures satisfying $`a\cdot(rt)=(ar)t`$ for $`a\in\mathbb Z_p`$, $`r\in R`$, and $`t\in T`$, where $`ar`$ uses the algebra map $`\mathbb Z_p\to R`$. Let $`\rho`$ be an $`R`$-linear representation of $`\Gamma`$ on $`T`$.

Write $`B_{\mathrm{cris}}=B^+[1/\mu]`$ for the [period ring](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) used here, Colmez's $`B_{\max}`$, where $`B^+=A_{\max}[1/p]`$ and the localization inverts the image in $`B^+`$ of $`\mu:=[\varepsilon]-1\in A_{\inf}`$. Here $`[\varepsilon]`$ is the Teichmüller lift of the tilt element represented by the chosen compatible system $`\varepsilon=(1,\zeta_p,\zeta_{p^2},\ldots)`$ of primitive $`p`$-power roots of unity. For each $`g\in\Gamma`$, let $`L_g`$ be the $`\mathbb Z_p`$-linear endomorphism of $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T`$ given on pure tensors by $`L_g(b\otimes t)=(j(g)\cdot b)\otimes\rho(g)t`$, using the $`G_p`$-action on the period ring. We write $`D_{\mathrm{pcris}}(\rho)`$ for the set of potentially crystalline periods of $`\rho`$, the subset

```math
D_{\mathrm{pcris}}(\rho)=\left\{x\in B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T\ \middle|\ \exists U\in\mathcal N_{G_p}(1)\;\forall g\in\Gamma,\quad j(g)\in U\implies L_g(x)=x\right\},
```

where $`\mathcal N_{G_p}(1)`$ is the neighborhood filter of the identity in $`G_p`$. The neighborhood $`U`$ may depend on $`x`$.

## Relation to the standard definition

This is the module $`D_{\mathrm{pcris}}`$ of [The module](../library/fontaine_ladic_potentiellement_semistables/definitions/lib_dpcris.md) $`D_{\mathrm{pcris}}`$ of potentially crystalline periods, in its description as the elements fixed by a neighborhood of $`1`$, with two changes: $`\Gamma`$ acts on the period ring through $`j`$, and the period ring $`B_{\mathrm{cris}}`$ used here is Colmez's $`B_{\max}`$ of [The period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}`$, $`B_{\max}^+`$ and $`B_{\max}`$ rather than Fontaine's crystalline period ring. When $`\Gamma=G_K`$ is an open subgroup of $`G_p`$, $`j`$ is the inclusion, and $`T`$ is a $`\mathbb Z_p`$-lattice in a $`p`$-adic representation $`V`$ of $`G_K`$, one has $`B_{\mathrm{cris}}\otimes_{\mathbb Z_p}T=B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$, and $`D_{\mathrm{pcris}}(\rho)`$ is the set of elements of $`B_{\mathrm{cris}}\otimes_{\mathbb Q_p}V`$ with open stabilizer in $`G_K`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L77-L77)

```lean
/-- D_pcris(T): the Z_p-submodule of B⊗T of elements fixed by j(g)⊗ρ(g) for all g with j(g) in
some neighbourhood of 1 in G_p. -/
abbrev Dpcris := fixedPeriods ρ Bcris (nearOne Γ)
```
