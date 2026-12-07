---
type: definition
title: "Potential crystallinity of a representation"
status: draft
depends_on: [grh_is_admissible_2, lib_potentially_crystalline_representation, lib_amax_bmax]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "IsPotCrys"
  module: "Lib.PadicHodge.Crystalline.Defs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Crystalline/Defs.lean"
  lines: "81-81"
  statement_hash: "d1dbe53f20aa"
  proof_hash: "7942c9f8c059"
---

## Statement

Let $`p`$ be a prime natural number, let $`R`$ be a commutative $`\mathbb Z_p`$-algebra, and let $`T`$ be an $`R`$-module with a $`\mathbb Z_p`$-module structure compatible with the scalar tower $`\mathbb Z_p\to R`$. Let $`\Gamma`$ be a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ whose image is open, and let $`\rho\colon\Gamma\to\mathrm{End}_R(T)`$ be a representation, with the endomorphism monoid taken under composition.

Use the period ring $`B=B_{\mathrm{cris}}=B^+[1/\mu]`$ (Colmez’s $`B_{\max}`$), where $`B^+=A_{\max}[1/p]`$ and the element inverted in $`B^+`$ is the image of $`\mu`$. Give $`B`$ its project-defined $`G_p`$-action and put $`V=B\otimes_{\mathbb Z_p}T`$. The tensor action of $`g\in\Gamma`$ sends $`b\otimes t`$ to $`(j(g)\cdot b)\otimes\rho(g)(t)`$.

The representation $`\rho`$ is potentially crystalline if

```math
\mathrm{span}_B\!\left\{x\in V\ \middle|\ \exists U\in\mathcal N_{G_p}(1),\ \forall g\in\Gamma,\ j(g)\in U\Longrightarrow (j(g)\otimes\rho(g))(x)=x\right\}=V.
```

Here $`\mathcal N_{G_p}(1)`$ is the neighborhood filter of the identity in $`G_p`$. The neighborhood $`U`$ may depend on $`x`$, and the span uses the $`B`$-module structure on the first tensor factor.

## Relation to the standard definition

Take $`\Gamma=G_K`$ for a finite extension $`K`$ of $`\mathbb Q_p`$, with $`j`$ the inclusion, $`R=\mathbb Q_p`$, and $`T=V`$ a $`p`$-adic representation. Then the condition says that the elements of $`B\otimes_{\mathbb Q_p}V`$ fixed by an open subgroup of $`G_K`$ span it. This is the characterization in [Potentially crystalline](../library/fontaine_padic_galois_representations/definitions/lib_potentially_crystalline_representation.md) $`p`$-adic representations, with $`B_{\mathrm{cris}}`$ replaced by Colmez's ring $`B_{\max}=B_{\max}^+[1/([\varepsilon]-1)]`$ of [The period rings](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`A_{\max}`$, $`B_{\max}^+`$ and $`B_{\max}`$. The two rings define the same notion: $`B_{\mathrm{cris}}^+\subseteq B_{\max}^+`$ and $`\varphi(B_{\max}^+)\subseteq B_{\mathrm{cris}}^+`$ compatibly with the Galois actions, so for every open subgroup the spaces of invariants have the same dimension.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Crystalline/Defs.lean#L81-L81)

```lean
/-- T is potentially crystalline: the elements of B⊗T fixed by all g with j(g) near 1 span B⊗T
over B. -/
abbrev IsPotCrys := IsAdmissible ρ (nearOne Γ)
```
