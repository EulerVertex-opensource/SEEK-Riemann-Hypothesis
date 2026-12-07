---
type: definition
title: "Squared Gram norm of a level form at a complex automorphism"
status: draft
depends_on: [grh_level_of_2, grh_weyl_norm_sq, grh_class_sum, grh_level_places, grh_place_at, grh_level_form]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.normSqAt"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "164-164"
  statement_hash: "c9a9bc1f4859"
  proof_hash: "da51efe93503"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, let $`V_E^\infty`$ be its set of infinite places, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md), consisting of two finite index sets, one for chosen places and one for twist places, with a finite place assigned to each index. Write $`w_i`$ for the [combined family](grh_place_at.md) on their disjoint union. The combined assignment is injective and satisfies $`\overline{w_i}\ne w_j`$ for every pair of indices $`i,j`$.

Let $`H\le\prod_i\mathrm{GL}_n(k_{w_i})`$, where $`k_{w_i}`$ is the residue field of the completion at $`w_i`$, and let $`\chi`$ be a monoid homomorphism from $`H`$ to the multiplicative monoid of $`\mathbb C`$. Fix $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$. Write $`G_f`$ for the finite adelic unitary group of the identity Hermitian form and $`\Gamma=\Gamma_{I_n,f}`$ for the image in $`G_f`$ of the rational unitary group of that form. Let $`K`$ be the [congruence level subgroup](grh_level_of_2.md) of the standard lattice stabilizer whose reductions at the $`w_i`$ lie in $`H`$, with reduction map $`r:K\to H`$.

Take an algebraic level form $`\varphi\in\mathcal A_{\kappa,e}`$ for $`(\mathsf P,H,\chi,\kappa,e)`$ (see [level forms](grh_level_form.md)) and a field automorphism $`\sigma:\mathbb C\to\mathbb C`$. Here $`\varphi`$ is a function on $`G_f`$ with open right-translation stabilizer. It is left equivariant under the rational unitary group via its weight-$`(\kappa,e)`$ representation, and it satisfies $`\varphi(gk)=\chi(r(k))\varphi(g)`$ for all $`g\in G_f`$ and $`k\in K`$. Its values are complex coordinate vectors indexed by families of chosen standard tableaux, one for each $`\tau\in V_E^\infty`$, with row set $`n`$, rank parameter $`|n|`$, and column multiplicities $`\kappa(\tau)`$.

Let $`G_{n,\kappa}`$ be the integer Weyl Gram matrix on this coordinate index set, viewed as a complex matrix. Its entries are the coefficients of the Weyl kernel in the minor-product basis. For each double coset $`c\in\Gamma\backslash G_f/K`$, let $`g_c`$ be a fixed representative of $`c`$. Define $`\xi_c`$ by applying $`\sigma`$ to each coordinate of $`\varphi(g_c)`$, and let $`a_c`$ be the cardinality of $`\Gamma\cap g_cKg_c^{-1}`$. We write $`\|\varphi\|_\sigma^2`$ for the real number

```math
\|\varphi\|_\sigma^2
=\sum_{c\in\Gamma\backslash G_f/K}^{\mathrm f}
a_c^{-1}\,\mathrm{Re}\bigl(\overline{\xi_c}^{\mathsf T}G_{n,\kappa}\xi_c\bigr).
```

This is the [class sum](grh_class_sum.md) $`\Sigma_{\Gamma\backslash G_f/K}`$ of the function $`g\mapsto\mathrm{Re}\bigl(\overline{\sigma(\varphi(g))}^{\mathsf T}G_{n,\kappa}\,\sigma(\varphi(g))\bigr)`$, with $`\sigma`$ applied coordinatewise. The inverse is taken in $`\mathbb Q`$ and acts by scalar multiplication on the real summand. The cardinality $`a_c`$ is the ordinary cardinality for a finite stabilizer and is zero for an infinite one. The inverse of zero is zero. The finite-support sum adds the nonzero summands when their support is finite and is zero when their support is infinite.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L164-L164)

```lean
/-- For σ ∈ Aut ℂ, the number ‖φ‖²_σ: the class sum of the squared Gram norms of the vectors
σ(φ(g)). -/
def normSqAt := classSum stdRatPoints (levelOf _ H) fun g ↦ weylNormSq (σ ∘ φ g)
```
