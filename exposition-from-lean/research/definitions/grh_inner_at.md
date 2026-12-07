---
type: definition
title: "Index-normalized twisted Weyl pairing on level forms"
status: draft
depends_on: [grh_std_level_index, grh_level_of_2, grh_smooth_pairing, grh_weyl_gram_over, grh_to_smooth_form, grh_level_places, grh_place_at, grh_level_form, grh_weyl_index, grh_class_integral, grh_class_sum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.innerAt"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "101-104"
  statement_hash: "a5a4436e1807"
  proof_hash: "185a8260761b"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md), specifying finite sets of chosen and twist indices, with associated [finite places](grh_place_at.md) $`w_i`$ indexed by their disjoint union. The combined family is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j`$. Let $`H\le\prod_i\mathrm{GL}_n(k_{w_i})`$, where $`k_{w_i}`$ is the residue field of the completion at $`w_i`$, and let $`\chi:H\to(\mathbb C,\cdot)`$ be a monoid homomorphism. Let $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$.

Let $`G_f`$ be the finite adelic unitary group for the identity matrix, let $`K_0`$ be the stabilizer of the standard lattice, and let $`K`$ be the [congruence level subgroup](grh_level_of_2.md) of $`K_0`$ whose reductions at the $`w_i`$ lie in $`H`$. Write $`r:K\to H`$ for the resulting reduction map. Let $`\mathcal A_{\kappa,e}`$ be the space of [level forms](grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$: the subspace of smooth algebraic forms of weight $`(\kappa,e)`$ on the standard definite space $`I_n`$ satisfying $`\phi(gk)=\chi(r(k))\phi(g)`$ for all $`g\in G_f`$ and $`k\in K`$. Write $`\iota`$ for the [inclusion](grh_to_smooth_form.md) of $`\mathcal A_{\kappa,e}`$ into the smooth form space. Smooth forms take values in $`\mathbb C^{I_{n,\kappa}}`$, where $`I_{n,\kappa}`$ is the [Weyl index set](grh_weyl_index.md) of families of chosen standard fillings, one at each infinite place, with row set $`n`$, heights below $`|n|`$, and multiplicities prescribed by $`\kappa`$. They have open right stabilizer and are left equivariant under the rational unitary group acting through the weight representation. Write $`\Gamma_f`$ for the image of that group in $`G_f`$.

For a field automorphism $`\sigma`$ of $`\mathbb C`$, put $`c_\sigma(z)=\sigma^{-1}(\overline{\sigma(z)})`$. Let $`G_{n,\kappa}`$ be the integer [Weyl Gram matrix](grh_weyl_gram_over.md) for $`(n,\kappa)`$, with its entries viewed in $`\mathbb C`$. The coefficient pairing on $`\mathbb C^{I_{n,\kappa}}`$ is

```math
B_\sigma(u,v)=\sum_{a,b\in I_{n,\kappa}} c_\sigma(u_a)(G_{n,\kappa})_{ab}v_b.
```

The [invariance of the Gram form after applying a ring endomorphism](../assets/grh_gram_form_map_weight_rep.md) of $`\mathbb C`$ to weight coordinates gives invariance under the rational weight action. Indeed, applying $`\sigma`$ to $`B_\sigma(u,v)`$ gives the ordinary Gram form on the coordinatewise $`\sigma`$-images of $`u`$ and $`v`$, since $`\sigma`$ fixes the integer entries. Thus the invariance identity for the ordinary Gram form on those images gives the required identity by injectivity of $`\sigma`$.

For $`\phi,\psi\in\mathcal A_{\kappa,e}`$, set $`F(g)=B_\sigma((\iota\phi)(g),(\iota\psi)(g))`$. We write $`\langle\phi,\psi\rangle_\sigma`$ for the index-normalized twisted pairing

```math
\langle\phi,\psi\rangle_\sigma
=[K_0:K]\,\int_{\Gamma_f\backslash G_f}F(g)\,dg_{K_0}.
```

Here the index $`[K_0:K]`$ is taken as a natural number, equal to zero if the index is infinite, and then viewed in $`\mathbb C`$. The [class integral](grh_class_integral.md) uses the normalization $`\mathrm{vol}(K_0)=1`$. More precisely, with $`K_F=K_0\cap\mathrm{Stab}_R(F)`$, where $`\mathrm{Stab}_R(F)`$ is the right stabilizer of $`F`$, it is the [class sum](grh_class_sum.md) $`\Sigma_{\Gamma_f\backslash G_f/K_F}F`$ multiplied by the rational inverse of the natural-valued index $`[K_0:K_F]`$ viewed in $`\mathbb Q`$. The inverse of zero is zero. The resulting map $`\mathcal A_{\kappa,e}\to\mathrm{Hom}_{\mathbb C}(\mathcal A_{\kappa,e},\mathbb C)`$, $`\phi\mapsto\langle\phi,\cdot\rangle_\sigma`$, is $`c_\sigma`$-semilinear, so the pairing is complex-linear in its second argument.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L101-L104)

```lean
/-- For σ ∈ Aut ℂ, the index of the level in K₀ times the pairing `smoothPairing` of smooth forms
for the Gram form with σ⁻¹ ∘ conj ∘ σ as conjugation. -/
@[irreducible] def LevelForm.innerAt := ((stdLevelIndex (levelOf _ H) : ℂ) • smoothPairing
  (toLinearMapₛₗ₂' ℂ (.comp ↑σ⁻¹ ((starRingEnd ℂ).comp σ)) _ (weylGramOver (κ := κ)))
  (σ.injective <| by simpa [Int.cast_comm] using
  gramForm_map_weightRep σ · · ·)).compl₂ (toSmoothForm (χ := χ)) ∘ₛₗ toSmoothForm (χ := χ) (e := e)
```
