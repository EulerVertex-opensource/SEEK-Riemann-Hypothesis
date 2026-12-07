---
type: lemma
title: "Finite-dimensionality of algebraic modular forms of fixed level and character"
status: draft
source:
  kind: note
depends_on: [grh_exists_is_compact_finite_part]
uses_definitions: [grh_space_2, grh_space_forms]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "Space.finite_formTranslation_levelSpace"
  module: "Lib.Adelic.CuspForms.FormRepresentation"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/FormRepresentation.lean"
  lines: "29-33"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`n`$ be a finite index set, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of signature $`1`$ (positive definite), with finite adelic unitary group $`G_f`$. Let $`\kappa`$ be a weight and let $`R_{V,\kappa}`$ be the right translation representation of $`G_f`$ on the space $`\mathcal A_\kappa(V)`$ of algebraic modular forms of weight $`\kappa`$. Let $`K\le G_f`$ be an open subgroup and $`\chi\colon K\to\mathbb C`$ a monoid homomorphism into the multiplicative monoid of $`\mathbb C`$ (by default $`\chi=1`$). Then the level space

```math
\mathcal A_\kappa(V)^{K,\chi}=\{f\in\mathcal A_\kappa(V):R_{V,\kappa}(k)f=\chi(k)f\text{ for every }k\in K\}
```

is a finite-dimensional complex vector space.

## Proof

Write $`\Gamma_{V,f}\le G_f`$ for the image of $`U(J)(E)`$ under $`\gamma\mapsto(x^{-1}\gamma x)_f`$, and $`K_f=G_f\cap\mathrm{GL}_n(\widehat{\mathcal O}_E)`$, a compact open subgroup of $`G_f`$. Put $`H=K\cap K_f`$; it is open, being an intersection of two open subgroups, and compact, being an open (hence closed) subgroup of the compact group $`K_f`$.

**The double cosets $`\Gamma_{V,f}\backslash G_f/H`$ are finite.** By [cocompactness of the finite adelic image](grh_exists_is_compact_finite_part.md) there is a compact $`C_f\subseteq G_f`$ such that every $`g\in G_f`$ has a left translate $`hg\in C_f`$ with $`h\in\Gamma_{V,f}`$. The open cosets $`cH`$, $`c\in C_f`$, cover $`C_f`$, so finitely many of them, say $`c_1H,\dots,c_mH`$, already do. Every double coset $`\Gamma_{V,f}gH`$ then contains some $`c_i`$, so there are at most $`m`$ of them.

**Evaluation at representatives is injective.** Choose representatives $`r_1,\dots,r_h`$ of $`\Gamma_{V,f}\backslash G_f/H`$. Since $`H\le K`$, every $`f\in\mathcal A_\kappa(V)^{K,\chi}`$ satisfies $`f(gk)=(R_{V,\kappa}(k)f)(g)=\chi(k)f(g)`$ for $`k\in H`$. Writing an arbitrary $`g\in G_f`$ as $`g=(x^{-1}\gamma x)_fr_ik`$ with $`\gamma\in U(J)(E)`$ and $`k\in H`$, the left equivariance in the definition of [algebraic modular forms](../definitions/grh_space_forms.md) gives
```math
f(g)=\chi(k)\,\rho^V_{\kappa_1,\kappa_2}(\gamma)\,f(r_i).
```
Hence the complex-linear map
```math
\mathcal A_\kappa(V)^{K,\chi}\to W_\kappa^{\,h},\qquad f\mapsto(f(r_1),\dots,f(r_h)),
```
is injective. Since $`W_\kappa=\mathbb C^{I_{n,\kappa_1}}`$ is finite-dimensional, so is $`W_\kappa^{\,h}`$, and therefore so is $`\mathcal A_\kappa(V)^{K,\chi}`$.

## Formalization

```lean
lemma finite_formTranslation_levelSpace {K : Subgroup _} (hK : K.IsOpen) (χ : K →* ℂ := 1) :
  Module.Finite ℂ (levelSpace (V.formTranslation κ) K χ) :=
```
