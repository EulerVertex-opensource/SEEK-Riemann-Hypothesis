---
type: lemma
title: "Potential crystallinity of a lattice in the prescribed class"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [lib_amax_bmax, grh_in_class, grh_is_pot_crys, grh_is_killed_by, grh_linear_frob]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Lift.InClass.isPotCrys"
  module: "Lib.PadicHodge.Herr.GaloisLattices"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/PadicHodge/Herr/GaloisLattices.lean"
  lines: "44-44"
  statement_hash: "0da93ae7d182"
  proof_hash: "dd19f96752f1"
---

## Statement

Let $`p`$ be a prime, $`O`$ a commutative $`\mathbb Z_p`$-algebra, and $`\Gamma`$ a group equipped with a homomorphism $`j\colon\Gamma\to G_p=\mathrm{Gal}(\overline{\mathbb Q}_p/\mathbb Q_p)`$ with open image. Let $`F`$ be a filter on $`\Gamma`$, let $`K(s,Q)`$ be a predicate on $`\Gamma\times O[X]`$, and let $`U`$ assign a finite subset of $`\mathbb Z`$ to each $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$. Let $`Y`$ be a finite free $`O`$-module with a compatible $`\mathbb Z_p`$-module structure and an $`O`$-linear representation $`\rho`$ of $`\Gamma`$.

Write $`N=j^*\mathcal N(1)`$ for the pullback to $`\Gamma`$ of the neighborhood filter at the identity of $`G_p`$. Put $`B=B_{\mathrm{cris}}`$, the crystalline period ring ([Colmez’s](../library/colmez_theorie_iwasawa_representations/definitions/lib_amax_bmax.md) $`B_{\max}`$), and $`V=B\otimes_{\mathbb Z_p}Y`$. For a filter $`H`$ on $`\Gamma`$, let $`D_H`$ consist of the $`v\in V`$ such that $`(j(g)\otimes\rho(g))v=v`$ for $`H`$-almost all $`g`$.

Assume that $`Y`$ lies in the [class](../definitions/grh_in_class.md) $`(F,K,U)`$, that is, it satisfies the following three conditions:

1. $`D_{N\vee F}`$ spans $`V`$ over $`B`$, where $`\vee`$ denotes the supremum of filters.
2. For every $`\mathbb Z_p`$-algebra homomorphism $`\gamma\colon O\to\mathbb C_p`$ and every $`u\in\mathbb Z`$, if $`\mathrm{jump}(\rho,\gamma,u)\ne 0`$, then $`u\in U(\gamma)`$. Here the jump is the $`\overline{\mathbb Q}_p`$-dimension, taken to be zero in infinite dimension, of the space of $`\gamma`$-semilinear maps $`f\colon Y\to\mathbb C_p`$ such that for every $`y\in Y`$, the identity $`f(\rho(g)y)=\chi(g)^{-u}j(g)(f(y))`$ holds for $`N`$-almost all $`g`$, with $`\chi`$ the cyclotomic character pulled back along $`j`$.
3. For every $`s\in\Gamma`$ and $`Q\in O[X]`$, if $`K(s,Q)`$ holds and $`j(s)`$ is in inertia (the Weil-pair condition with exponent $`0`$), then $`Q`$ [kills](../definitions/grh_is_killed_by.md) $`\beta_{s,0}`$ on $`\rho`$. This requires potential crystallinity and $`Q(\beta_{s,0})=0`$, where $`\beta_{s,0}`$ is the [linear Frobenius](../definitions/grh_linear_frob.md) of $`\rho`$ at $`(s,0)`$ and coefficients act through the $`Y`$ factor of $`V`$.

Then $`\rho`$ is [potentially crystalline](../definitions/grh_is_pot_crys.md): $`D_N`$ spans $`V`$ over $`B`$.

## Proof

Since $`N\le N\vee F`$, every element fixed for $`(N\vee F)`$-almost all $`g`$ is fixed for $`N`$-almost all $`g`$. So $`D_{N\vee F}\subseteq D_N`$, and the first condition gives that $`D_N`$ spans $`V`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/PadicHodge/Herr/GaloisLattices.lean#L44-L44)

```lean
lemma InClass.isPotCrys (h : InClass F K U Y) : IsPotCrys Y.ρ := h.1.mono (by simp)
```
