---
type: lemma
title: "Vanishing of the amplitude sum when the unipotent characters disagree"
status: draft
source:
  kind: note
depends_on: [grh_amplitude_sum_bessel_u_mul]
uses_definitions: [grh_agrees, grh_amplitude_sum, grh_filling_is_admissible, grh_filling_g_2, grh_filling_classes, grh_g_res, grh_bessel_index, grh_filling_g_fin, grh_unipotent_char, grh_terms_over, grh_amplitude]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Filling.amplitudeSum_eq_zero_of_not_agrees"
  module: "New.Filling.AmplitudeSums"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/AmplitudeSums.lean"
  lines: "192-194"
  statement_hash: "feebf4d0c498"
  proof_hash: "d0abdc3ee602"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place, let $`\mathfrak s`$ be a shape, and let $`S`$ be filling data over $`E`$ of shape $`\mathfrak s`$. Fix a side $`\sigma\in\{\mathrm{full},\mathrm{cut}\}`$. Assume that $`E`$ contains a primitive $`5040`$th root of unity and that $`S`$ satisfies the [admissibility conditions](../definitions/grh_filling_is_admissible.md).

Let $`T\subseteq G_S(E)`$, where $`G_S(E)`$ is the [unitary group of the rational filling form](../definitions/grh_filling_g_2.md). Let $`c\in\mathcal C_S`$, $`s\in\mathsf G_S`$, and $`c'\in\mathcal C_S`$. Here $`\mathcal C_S`$ is the [double-coset set](../definitions/grh_filling_classes.md) $`\Gamma_f\backslash G_f/K_c`$ for the standard unitary form on the index set $`\kappa`$, with $`\Gamma_f`$ the finite-adelic image of the rational unitary group and $`K_c`$ the column level of $`S`$. The [residue group](../definitions/grh_g_res.md) $`\mathsf G_S`$ is the product, over $`i\in\{0,1\}`$ and $`w\in\mathcal P_i`$ (the chosen places of $`S`$ over the level prime $`g_i`$), of the general linear groups indexed by the [Bessel index set](../definitions/grh_bessel_index.md) $`I_{\mathrm{Bessel}}`$ over the residue fields at $`w`$.

Assume that for every $`u,u'`$ in the rational Bessel unipotent subgroup and every $`\gamma\in G_S(E)`$, one has $`u^{-1}\gamma u'\in T`$ if and only if $`\gamma\in T`$. Write $`K^{\mathrm{lat}}`$ for the lattice stabilizer, let $`U_f`$ be the Bessel unipotent subgroup of the [finite adelic unitary group in lattice coordinates](../definitions/grh_filling_g_fin.md) $`G^{\mathrm{lat}}_f`$, write $`\bar u=\mathrm{red}(u)`$ for the reduction at the chosen places of $`u\in K^{\mathrm{lat}}`$, and let $`\chi_S`$ be the [unipotent character](../definitions/grh_unipotent_char.md). Assume that $`s`$ fails the agreement condition: for some $`u,u'\in K^{\mathrm{lat}}\cap U_f`$, one has $`\bar u s=s\bar u'`$ and $`\chi_S(u)\ne\chi_S(u')`$.

Let $`I_S=\prod_{v\mid\infty}I_v`$, with $`I_v`$ the coordinate set of the local Bessel system $`S_v`$. Then the following [amplitude sum](../definitions/grh_amplitude_sum.md) vanishes in the complex Euclidean space indexed by $`I_S\times I_S`$.

```math
A_{S,\sigma,T}(c,s,c')=\sum_{\gamma\in T\cap \mathcal T(c,s,c')}^{\prime}A_{S,\sigma}(c,c',\gamma)=0.
```

Here $`\mathcal T(c,s,c')`$ is the set of [terms](../definitions/grh_terms_over.md) over $`(c,s,c')`$ and $`A_{S,\sigma}(c,c',\gamma)`$ is the [Bessel amplitude](../definitions/grh_amplitude.md), with the fixed side $`\sigma`$. The primed sum is the unconditional sum, which is zero for a nonsummable family.

## Proof

Choose $`u,u'\in K^{\mathrm{lat}}\cap U_f`$ witnessing that $`s`$ does not [agree](../definitions/grh_agrees.md) with $`\chi_S`$. Right multiplication of $`\bar u s=s\bar u'`$ by $`(\bar u')^{-1}`$ gives $`\bar u s(\bar u')^{-1}=s`$. The stability of $`T`$ and the Bessel unipotent membership of $`u,u'`$ allow us to apply the [Bessel-unipotent equivariance of amplitude sums](grh_amplitude_sum_bessel_u_mul.md). Writing $`A=A_{S,\sigma,T}(c,s,c')`$, the resulting identity is

```math
A=A_{S,\sigma,T}\bigl(c,\bar u s(\bar u')^{-1},c'\bigr)=\bigl(\chi_S(u)^{-1}\chi_S(u')\bigr)A.
```

Suppose $`A\ne0`$. Scalar multiplication on the fixed vector $`A`$ is then injective over $`\mathbb C`$. Comparing the displayed identity with $`1A=A`$ gives $`\chi_S(u)^{-1}\chi_S(u')=1`$. By definition, $`\chi_S`$ evaluates the shifted finite-adelic additive character whose values come from the unit circle, so $`\chi_S(u)\ne0`$. Multiplying by $`\chi_S(u)`$ gives $`\chi_S(u')=\chi_S(u)`$, contrary to the choice of $`u,u'`$. Therefore $`A=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/AmplitudeSums.lean#L192-L194)

```lean
/-- If T is stable under 𝖴(E⁺) on both sides and s does not agree, that is the character of Ū
differs from its conjugate by s on Ū ∩ sŪs⁻¹, then the sum of amplitudes of T over (c, s,
c') vanishes. -/
lemma amplitudeSum_eq_zero_of_not_agrees (hs : ¬S.Agrees s) : S.amplitudeSum T c s c' = 0 :=
  by_contra (hs fun _ _ _ _ _ ↦
  eq_of_inv_mul_eq_one <| smul_left_injective _ · (by simp [← amplitudeSum_besselU_mul, *]))
```
