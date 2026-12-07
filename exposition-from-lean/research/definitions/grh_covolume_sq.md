---
type: definition
title: "Squared covolume of a family of level forms at a complex field automorphism"
status: draft
depends_on: [grh_pairing_matrix, grh_level_places, grh_place_at, grh_level_of_2, grh_std_class_sum, grh_gram_form, grh_weyl_gram_over]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.covolumeSq"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "206-206"
  statement_hash: "8f9b49fe01f1"
  proof_hash: "04a330e443f2"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set. Let $`\mathsf P`$ be a [level-places datum](grh_level_places.md) with finite chosen and twist index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$. Write $`I=I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ for their disjoint union and $`w_i`$ ($`i\in I`$) for the corresponding [finite places](grh_place_at.md) of $`E`$. The map $`i\mapsto w_i`$ is injective, and the CM conjugate of $`w_i`$ differs from $`w_j`$ for every $`i,j\in I`$.

Let $`k_{w_i}`$ be the residue field of the completion of $`E`$ at $`w_i`$. Take a subgroup $`H\leq\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$ and a multiplicative monoid homomorphism $`\chi:H\to\mathbb C`$. Write $`K`$ for the [congruence level subgroup](grh_level_of_2.md) of the standard level $`K_0`$ whose reduction at the $`w_i`$ lies in $`H`$, and let $`\mathrm{red}:K\to H`$ be that reduction map. Take weight data $`\kappa:V_E^\infty\to\mathbb N\to\mathbb N`$ and $`e:V_E^\infty\to\mathbb Z`$. For a finite index set $`J`$, let $`y=(y_i)_{i\in J}`$ be a family of algebraic forms of weight $`(\kappa,e)`$ on the standard definite unitary space $`I_n`$, with right translation by $`K`$ acting through $`\chi\circ\mathrm{red}`$.

For a field automorphism $`\sigma:\mathbb C\to\mathbb C`$, let $`\mathsf M_\sigma(y)`$ be the complex $`J\times J`$ [pairing matrix](grh_pairing_matrix.md) of $`y`$ for the constant family $`\sigma`$, that is,

```math
\mathsf M_\sigma(y)_{ij}=\sum_{c\in\Gamma_{I_n,f}\backslash G_f/K}\frac{f_{ij}(g_c)}{\#\Gamma_c},\qquad f_{ij}(g)=\bigl\langle\sigma\circ y_i(g),\sigma\circ y_j(g)\bigr\rangle_{G_{n,\kappa}}.
```

Here $`g`$ ranges over the finite adelic unitary group $`G_f`$ of $`I_n`$ as the argument of the summand, and the sum is the [class sum](grh_std_class_sum.md) for the rational points $`\Gamma_{I_n,f}`$ of $`I_n`$ at level $`K`$. The same $`\sigma`$ acts on every complex coordinate of both values before pairing them. On coordinate vectors indexed by the Weyl index set $`I_{n,\kappa}`$, the pairing is the [Gram form](grh_gram_form.md) $`\langle u,v\rangle_{G_{n,\kappa}}=\overline{u}^{\,\mathsf T}G_{n,\kappa} v`$, where $`G_{n,\kappa}`$ is the integer [Weyl Gram matrix](grh_weyl_gram_over.md) viewed over $`\mathbb C`$. It is conjugate-linear in the first argument and linear in the second.

We write $`\mathrm{covol}_\sigma(y)`$ for the squared covolume, the real number

```math
\mathrm{covol}_\sigma(y)=\bigl|\det \mathsf M_\sigma(y)\bigr|,
```

where the determinant is taken over $`\mathbb C`$ and the bars denote complex modulus. If $`J`$ is empty, the empty determinant is $`1`$, so the squared covolume is $`1`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L206-L206)

```lean
/-- The squared covolume of the family y at σ: the absolute value of the determinant of the
matrix of products ⟨y_i, y_l⟩_σ of the σ-conjugated values. -/
def covolumeSq σ := ‖(pairingMatrix y fun _ ↦ σ).det‖
```
