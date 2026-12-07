---
type: lemma
title: "Hadamard bound for the squared covolume of level forms"
status: draft
source:
  kind: note
depends_on: [lib_hadamard_inequality, grh_pos_semidef_pairing_matrix, grh_is_open_level_of, grh_exists_is_compact_finite_part, grh_adelic_cutoff_finite_volume_level, grh_hadamard_det_inequality]
uses_definitions: [grh_covolume_sq, grh_norm_sq_at, grh_weyl_norm_sq, grh_pairing_matrix, grh_cm_type_2, grh_level_places, grh_place_at, grh_level_form, grh_level_of_2, grh_std_class_sum, grh_gram_form]
tags: [lean, lean-source-deps, grh-lean, grh-batch1, bridge, filled-from-lean]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.covolumeSq_le"
  module: "Lib.Adelic.CuspForms.LevelForms"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/CuspForms/LevelForms.lean"
  lines: "229-233"
  statement_hash: "be087b8e72a8"
  proof_hash: "fd5a0b6f5720"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding for each infinite place, let $`n`$ be a finite type, and let $`S:\mathsf{LevPlaces}(E)`$ (a level-places datum on $`E`$ as in [Definition A.116](../definitions/grh_level_places.md)). Write $`\mathbb F_{w^{S}(i)}`$ for the residue field at the $`i`$th place $`w^{S}(i)`$ in the combined family of $`S`$. Fix a subgroup

```math
H\leq \prod_i \mathrm{GL}_n(\mathbb F_{w^{S}(i)}),
```

a multiplicative homomorphism $`\chi:H\to\mathbb C`$, and functions $`\kappa:V^{\infty}(E)\to\mathbb N\to\mathbb N`$ and $`e:V^{\infty}(E)\to\mathbb Z`$. For every field automorphism $`\sigma:\mathbb C\simeq\mathbb C`$, every $`\beta\in\mathbb R`$, every $`k\in\mathbb N`$, and every family $`z:\{0,\ldots,k-1\}\to \mathcal A^{\mathrm{lev}}_S(H,\chi,\kappa,e)`$, suppose

```math
\forall a\in\{0,\ldots,k-1\},\qquad \|z_a\|_\sigma^2\leq \exp(\beta).
```

Then

```math
\mathrm{covol}_{\mathrm{sq}}(z,\sigma)\leq \exp(k\beta).
```

Here $`\|\varphi\|_\sigma^2`$ is the class sum at the level determined by $`S,H`$ of $`\bigl(\lVert\cdot\rVert_{G_{\mathrm{Weyl}}}^{2}\bigr)(\sigma\circ\varphi(g))`$. The squared covolume means $`|\det M|`$, where

```math
M_{ab}=\mathrm{class\,sum}_{K^{\mathrm{cong}}(S,H)}\bigl(g\mapsto\langle\cdot,\cdot\rangle_{G_{n,\kappa}}(\sigma\circ z_a(g),\sigma\circ z_b(g))\bigr).
```

Thus this definition does not require the family to be linearly independent. The natural number $`k`$ in the exponential is viewed as a real number.

## Proof

Let $`M`$ be the pairing matrix of $`z`$ for the constant family $`a\mapsto\sigma`$. By [Positive semidefiniteness of the pairing matrix of level forms](grh_pos_semidef_pairing_matrix.md), $`M`$ is positive semidefinite. Thus each $`M_{aa}`$ is real and nonnegative, so $`|M_{aa}|=\mathrm{Re}M_{aa}`$.

Let $`K=K^{\mathrm{cong}}(w^S,H)`$ in $`G_f=G_f(E,n)`$ and put $`\Gamma=\Gamma_{I_n,f}`$. The chosen and twist index sets of $`S`$ are finite, so $`w^S`$ is a finite family. By definition, $`K`$ lies in the standard integral subgroup, and [Lemma A.148](grh_is_open_level_of.md) gives that $`K`$ is open. Thus $`K`$ is a level subgroup. The standard space has identity Gram matrix and all signs $`+1`$. Part 6 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md) gives that $`\mathcal C=\Gamma\backslash G_f/K`$ is finite and that all its stabilizers are finite.

For each $`c\in\mathcal C`$, let $`g_c`$ be the representative shared by the two class sums and set

```math
q_c=|\Gamma\cap g_cKg_c^{-1}|^{-1}\in\mathbb Q,
\qquad v_{a,c}=\sigma\circ z_a(g_c),
```

where $`\sigma`$ is applied coordinatewise. On the common Weyl coordinates the pairing uses $`G_{n,\kappa}`$, and the Weyl squared norm of $`v_{a,c}`$ is $`\mathrm{Re}(v_{a,c}^*G_{n,\kappa}v_{a,c})`$. The weights are rational and the sums are finite. By real-linearity and the definitions,

```math
\begin{aligned}
|M_{aa}|&=\mathrm{Re}M_{aa}\\
&=\sum_{c\in\mathcal C}q_c\,\mathrm{Re}(v_{a,c}^*G_{n,\kappa}v_{a,c})\\
&=\|z_a\|_\sigma^2.
\end{aligned}
```

Thus $`0\leq |M_{aa}|\leq\exp(\beta)`$ for each $`a`$.

By [Hadamard’s determinant inequality for complex positive semidefinite matrices](grh_hadamard_det_inequality.md) (cf. [Horn and Johnson, *Matrix Analysis*]),

```math
\begin{aligned}
\mathrm{covol}_{\mathrm{sq}}(z,\sigma)
&=|\det M|\\
&\leq\prod_{a=0}^{k-1}|M_{aa}|\\
&\leq\prod_{a=0}^{k-1}\exp(\beta)\\
&=(\exp\beta)^k\\
&=\exp(k\beta).
\end{aligned}
```

For $`k=0`$, the determinant and both products are $`1`$, as is $`\exp(k\beta)`$.

*Results from the literature on which this result depends:* Hadamard's determinant inequality [Horn and Johnson, *Matrix Analysis*, Theorem 7.8.1, §7.8, p. 477].

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/CuspForms/LevelForms.lean#L229-L233)

```lean
lemma covolumeSq_le : covolumeSq z σ ≤ exp (k * β) := by
  grw [covolumeSq, hadamard_det_inequality posSemidef_pairingMatrix, exp_nat_mul,
    ← Fin.prod_const]; gcongr
  simpa [↓← Complex.re_eq_norm.2 posSemidef_pairingMatrix.diag_nonneg, pairingMatrix, normSqAt,
    weylNormSq, ← Complex.reLm_coe] using hz _
```
