---
type: lemma
title: "Positive semidefiniteness of the pairing matrix of level forms"
status: draft
source:
  kind: note
depends_on: [grh_weyl_gram_pos_def, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_pairing_matrix, grh_std_class_sum, grh_level_of_2, grh_weyl_gram_over, grh_class_sum, grh_level_places, grh_place_at, grh_level_form, grh_weyl_index]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.posSemidef_pairingMatrix"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "211-215"
  statement_hash: "3ddd00dc1a48"
  proof_hash: "5fbea0041e68"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place, and let $`n`$ be a finite index set. Let $`\mathsf P`$ be a [level-places datum](../definitions/grh_level_places.md) for $`E`$. Its chosen and twist families of finite places have finite index sets $`I_{\mathrm{ch}}`$ and $`I_{\mathrm{tw}}`$. The [combined map](../definitions/grh_place_at.md) $`i\mapsto w_i`$ on $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j`$. Let $`H`$ be a subgroup of $`\prod_i\mathrm{GL}_n(k_{w_i})`$, where $`k_w`$ is the residue field of the completion at $`w`$ and the matrices have rows and columns indexed by $`n`$. Let $`\chi:H\to(\mathbb C,\cdot)`$ be a monoid homomorphism. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and fix weight data $`\kappa:V_E^\infty\to(\mathbb N\to\mathbb N)`$ and $`e:V_E^\infty\to\mathbb Z`$.

Let $`G_f`$ be the finite adelic unitary group of the standard definite space $`I_n`$, let $`\Gamma`$ be the image of its rational unitary group in $`G_f`$, and let $`K`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) attached to $`(w_i)`$ and $`H`$. Thus $`K`$ consists of the elements of the standard lattice stabilizer whose reductions at the $`w_i`$ belong to $`H`$. The space $`\mathcal A_{\kappa,e}`$ of [level forms](../definitions/grh_level_form.md) for $`(\mathsf P,H,\chi,\kappa,e)`$ consists of algebraic forms of weight $`(\kappa,e)`$ on $`I_n`$ on which right translation by $`x\in K`$ acts by $`\chi(\mathrm{red}(x))`$, with $`\mathrm{red}:K\to H`$ the reduction map.

For every finite index set $`J`$, every family $`(y_i)_{i\in J}`$ in this space, and every family $`(\sigma_i)_{i\in J}`$ of field automorphisms of $`\mathbb C`$, the complex [pairing matrix](../definitions/grh_pairing_matrix.md) $`P=\mathsf M_\sigma(y)`$ is positive semidefinite. More explicitly, let $`I_{n,\kappa}`$ be the finite [Weyl coordinate index set](../definitions/grh_weyl_index.md), let $`G_{n,\kappa}`$ be its [Weyl Gram matrix](../definitions/grh_weyl_gram_over.md) over $`\mathbb C`$, and put $`v_i(g)=(\sigma_i(y_i(g)(a)))_{a\in I_{n,\kappa}}`$. For each $`c\in\Gamma\backslash G_f/K`$, let $`g_c`$ be the representative chosen in the class sum. The entries of $`P`$ are

```math
P_{i\ell}=\sum_{c\in\Gamma\backslash G_f/K}
\frac{v_i(g_c)^*G_{n,\kappa}v_\ell(g_c)}{|\Gamma\cap g_cKg_c^{-1}|},
```

where $`^*`$ denotes conjugate transpose.

## Proof

Since $`E`$ is a CM number field, $`n`$ and $`I_{\mathrm{ch}}\sqcup I_{\mathrm{tw}}`$ are finite, and $`H\le\prod_i\mathrm{GL}_n(k_{w_i})`$, part 7 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) shows that $`K`$ is a level subgroup. Because $`E`$ has a CM type and the standard definite space $`I_n`$ has all signs equal to $`+1`$, part 6 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) implies that $`(\Gamma,K)`$ has finite type; in particular, the double-coset set $`\Gamma\backslash G_f/K`$ and every stabilizer $`\Gamma\cap g_cKg_c^{-1}`$ are finite. Each stabilizer is a subgroup of $`G_f`$ and therefore contains the identity, so $`m_c=|\Gamma\cap g_cKg_c^{-1}|>0`$. Consequently, the finite-support [class sum](../definitions/grh_std_class_sum.md) defining $`P`$ is an ordinary finite sum over $`c\in\Gamma\backslash G_f/K`$ with positive rational weights $`m_c^{-1}`$.

For each $`g\in G_f`$, let $`T_g`$ be the $`I_{n,\kappa}\times J`$ matrix with columns $`v_i(g)`$, that is, $`(T_g)_{a,i}=\sigma_i(y_i(g)(a))`$. Then $`(T_g^*G_{n,\kappa}T_g)_{i\ell}=v_i(g)^*G_{n,\kappa}v_\ell(g)`$, and since $`\Gamma\backslash G_f/K`$ is finite, evaluating the matrix sum entrywise gives

```math
P=\sum_{c\in\Gamma\backslash G_f/K} m_c^{-1}\,T_{g_c}^*G_{n,\kappa}T_{g_c}.
```

Since $`V_E^\infty`$ and $`n`$ are finite, $`G_{n,\kappa}`$ is positive definite by [positive definiteness of the complex Weyl Gram matrix](grh_weyl_gram_pos_def.md), and in particular positive semidefinite. For each $`c\in\Gamma\backslash G_f/K`$, the matrix $`T_{g_c}^*G_{n,\kappa}T_{g_c}`$ is Hermitian and satisfies $`u^*(T_{g_c}^*G_{n,\kappa}T_{g_c})u=(T_{g_c}u)^*G_{n,\kappa}(T_{g_c}u)\ge 0`$ for every $`u\in\mathbb C^J`$, hence is positive semidefinite. Scaling by $`m_c^{-1}>0`$ preserves positive semidefiniteness, and a finite sum of positive semidefinite matrices is positive semidefinite. Therefore $`P`$ is positive semidefinite.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L211-L215)

```lean
lemma posSemidef_pairingMatrix {σ} : (pairingMatrix y σ).PosSemidef := Eq.subst (a := stdClassSum
  (levelOf _ H) fun g ↦ let T := of fun a i ↦ σ i (y i g a); Tᴴ * weylGramOver * T) (by
    simp [pairingMatrix, classSum, Matrix.mul_assoc, Matrix.sum_apply, entrywise]) (finsum_nonneg
  fun _ ↦
  ((weylGram_posDef.posSemidef.conjTranspose_mul_mul_same _).smul (by simp)).nonneg).posSemidef
```
