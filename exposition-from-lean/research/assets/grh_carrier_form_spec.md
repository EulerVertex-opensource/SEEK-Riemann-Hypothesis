---
type: lemma
title: "Rapid decay and holomorphy of the carrier form at every principal level"
status: draft
source:
  kind: note
depends_on: [grh_std_class_sum_carrier_xi_eq_carrier_form, grh_apply_det, grh_mul_sum_mem_rapid_of_level, grh_is_adelic_hol_pair_theta, grh_mod_kernel_mul_kf_left, grh_prod_letter_minor_mem_holomorphic_data, grh_is_open_int_gl, grh_adelic_cutoff_finite_volume_level, grh_pair_theta_mod_datum_decay, grh_weighted_norm_poly_vector_ne_top, grh_splitting_char_u1_weights]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_modulus_2, grh_aut_char, grh_is_tame_for, grh_carrier_form, grh_g, grh_signed_space, grh_rapid_of_level, grh_principal_level, grh_kf, grh_is_pos_first_order, grh_is_adelic_hol, grh_mod_kernel_i, grh_mod_kernel, grh_std_space_2, grh_splitting_char, grh_upsilon_u1, grh_space_gamma, grh_pair_theta, grh_poly_vector, grh_holomorphic_data, grh_std_class_sum, grh_pair_theta_ker]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "carrierForm_spec"
  module: "New.Rows.NaturalFormNear"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Rows/NaturalFormNear.lean"
  lines: "23-35"
---

## Statement

Let $`E`$ be a CM field with a chosen [CM type](../definitions/grh_cm_type_2.md) and [Weil data](../definitions/grh_weil_data.md). Let $`m>0`$ be an even natural number. Suppose $`c`$ is a weight-$`0`$ [automorphic character](../definitions/grh_aut_char.md) that is [tame](../definitions/grh_is_tame_for.md) for a [modulus](../definitions/grh_modulus_2.md) $`\mathfrak m`$ and a multiplicative residue character $`\chi`$ of $`\mathcal O_E/\mathfrak m`$, where $`\mathcal O_E`$ is the ring of integers of $`E`$. Let $`S`$ be the [signed Hermitian space](../definitions/grh_signed_space.md) of signature $`(2m,m)`$, indexed by $`\mathrm{Fin}(2m)\oplus\mathrm{Fin}(m)`$. The [carrier form](../definitions/grh_carrier_form.md) $`\mathrm{carrierForm}_{E,m}`$ is a complex-valued function on the [adelic unitary group](../definitions/grh_g.md) of $`S`$. It has the following properties.

1. For every element $`N\in\mathcal O_E`$, including zero, $`\mathrm{carrierForm}_{E,m}`$ belongs to the space of [rapidly decreasing automorphic functions of principal level](../definitions/grh_rapid_of_level.md) $`N`$. The [principal level group](../definitions/grh_principal_level.md) $`K(N)`$ consists of the elements of the [integral finite adelic subgroup](../definitions/grh_kf.md) $`K_f`$ congruent entrywise to the identity modulo $`N\widehat{\mathcal O}_E`$, where $`\widehat{\mathcal O}_E`$ is the ring of finite integral adeles.
2. There is a [positive-first order](../definitions/grh_is_pos_first_order.md) $`o`$ on $`\mathrm{Fin}(2m)\oplus\mathrm{Fin}(m)`$ for which $`\mathrm{carrierForm}_{E,m}`$ is [adelically holomorphic](../definitions/grh_is_adelic_hol.md) with weight $`0`$ on the positive block and $`3m`$ on the negative block at every infinite place.

## Proof

Let $`G_f`$ be the finite adelic unitary group of the [standard definite space](../definitions/grh_std_space_2.md) $`I_{3m}`$ and $`\Gamma_f`$ the image of its rational unitary group. All signs of $`I_{3m}`$ are $`+1`$, and $`K_f`$ is a level subgroup since it is the preimage of the [open integral general linear group](grh_is_open_int_gl.md) over the open subring $`\widehat{\mathcal O}_E`$ and is itself the integral subgroup. By [finiteness at definite level, part 6](grh_adelic_cutoff_finite_volume_level.md), $`D=\Gamma_f\backslash G_f/K_f`$ and each stabilizer $`\Gamma_i=\Gamma_f\cap h_iK_fh_i^{-1}`$ are finite, where $`h_i`$ is the representative used in the [standard class sum](../definitions/grh_std_class_sum.md) for $`i\in D`$. Let $`\gamma`$ and $`\Xi_m(c,h)`$ be the scalar and class-sum factor in the [carrier identity](../assets/grh_std_class_sum_carrier_xi_eq_carrier_form.md). Expanding that identity over $`D`$ gives the same finite linear combination of [specialized modular theta kernels](../definitions/grh_mod_kernel_i.md) for every $`x`$,
```math
\mathrm{carrierForm}_{E,m}(x)=
\sum_{i\in D}\frac{\gamma\,\Xi_m(c,h_i)}{|\Gamma_i|}\,
\theta^{\mathrm{mod},I_{3m}}_{S,\upsilon_{U(1)}^m,c,\mathfrak m}[\chi\circ\det,1](x,h_i).
```
Here $`\upsilon_{U(1)}`$ is the [restriction to the norm-one ideles](../definitions/grh_upsilon_u1.md) of the [splitting character](../definitions/grh_splitting_char.md) $`\upsilon`$.

Each kernel is continuous and left invariant under the [rational subgroup](../definitions/grh_space_gamma.md) $`\Gamma_S`$ by continuity and rational invariance of the [paired theta kernel](../definitions/grh_pair_theta_ker.md), with second argument $`(1,h_i)`$ fixed and second rational element equal to $`1`$. Under right translation by $`k\in K_f`$, the [modular kernel](../definitions/grh_mod_kernel.md) [transformation law in the first argument](../assets/grh_mod_kernel_mul_kf_left.md) replaces the residue datum $`\Psi(y)=\chi(\det y)`$ by $`c(\det_f k)^{-1}\Psi(y\bar k)`$, where $`\bar k`$ denotes the reduction modulo $`\mathfrak m`$ and $`\det_f k`$ is the determinant of the adelic element $`(1,k)`$. The [tame determinant identity](../assets/grh_apply_det.md) gives $`\chi(\det\bar k)=c(\det_f k)`$, so multiplicativity of $`\chi`$ cancels the determinant factor. The kernel is thus right invariant under the open subgroup $`K_f`$ and under every $`K(N)\subseteq K_f`$.

Tameness gives nonempty support for $`\mathfrak m`$. If $`\chi(\det y)\ne0`$, then $`\det y`$ is a unit in $`\mathcal O_E/\mathfrak m`$, so $`y`$ is invertible. Thus $`y^{-1}`$ supplies the left inverse required on the support of the residue datum by the [decay estimate for modular theta data](grh_pair_theta_mod_datum_decay.md). The Fock vector of the constant polynomial $`1`$ has [finite weighted norm at every order](grh_weighted_norm_poly_vector_ne_top.md), so for fixed $`h_i`$ the estimate gives rapid decay in $`x`$. Each kernel therefore belongs to the rapid-decay space of level $`N`$, and [closure under finite linear combinations](../assets/grh_mul_sum_mem_rapid_of_level.md) gives the same for the carrier form.

For holomorphy, take $`o(\mathrm{inl}\,a)=-1-a`$ and $`o(\mathrm{inr}\,b)=b`$, viewing the indices as integers. The values are distinct within each block, and the negative values on the positive block come before the nonnegative values on the negative block. Each kernel is a [paired theta function](../definitions/grh_pair_theta.md) with polynomial datum $`1`$. The character $`\upsilon_{U(1)}^m`$ has weight $`m`$ and trivial tame part by the [natural-power weight formula, part 3](grh_splitting_char_u1_weights.md), and tameness supplies weight $`0`$ and the tame part of $`c`$. With these character weights and the inclusion of the positive block into the rank-$`3m`$ index set, the degree-zero case of the [positive-column minor theorem](../assets/grh_prod_letter_minor_mem_holomorphic_data.md) puts the polynomial’s [Fock vector](../definitions/grh_poly_vector.md) in the [space of holomorphic data](../definitions/grh_holomorphic_data.md) of weight $`0\oplus 3m`$ with respect to $`o`$. The [holomorphy theorem for paired theta functions](../assets/grh_is_adelic_hol_pair_theta.md) then gives this weight for each kernel at every infinite place. The finite linear combination has the same holomorphy and weight.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Rows/NaturalFormNear.lean#L23-L35)

```lean
lemma carrierForm_spec (he : Even m) {𝔪 c χ} (hc : IsTameFor (E := E) 𝔪 c 0 χ) :
  (∀ N, carrierForm E m ∈ rapidOfLevel (signedSpace ..) N)
  ∧ ∃ o, IsPosFirstOrder (1 ⊕ᵥ -1) o ∧ IsAdelicHol o (fun _ ↦ 0 ⊕ᵥ 3 * m) (carrierForm E m) := by
  obtain ⟨⟨n, _, _, _⟩, _, _, H⟩ := id hc, by simpa [classSum, Rat.smul_def, mul_sum,
    ← mul_assoc, ← funext_iff] using (stdClassSum_carrierXi_eq_carrierForm E he).choose_spec hc
  use fun _ ↦ H ▸ (one_mul _).subst (mul_sum_mem_rapidOfLevel fun _ ↦ (one_mul _).substr
    ⟨⟨⟨by fun_prop [modKernel], (pairThetaKer ..).theta_rat_mul, ⟨_, isOpen_Kf⟩, ?l⟩,
    isRapid_modKernel _ _ _ _ n (⟨_, ·.nonsing_inv_mul <| χ.apply_ne_zero_iff.1 ·⟩) _ _⟩,
    (funext <| ?l _ ·.2.1)⟩), (-1 - ·) ⊕ᵥ (·), ?q, H ▸ (.sum _ fun _ ↦ isAdelicHol_pairTheta
    (by simpa +arith using (prod_letterMinor_mem_holomorphicData ?q (@.inl _ (Fin m)) 0 _).2) ·)
  simp [↓Subtype.forall', modKernel_mul_Kf_left, hc.apply_det, Pi.smul_def, mul_comm,
    χ.apply_eq_zero_iff]
  simp [IsPosFirstOrder, Function.Injective]; lia
```
