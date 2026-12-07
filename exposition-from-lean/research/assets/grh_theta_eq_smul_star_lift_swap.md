---
type: lemma
title: "The auxiliary theta lift as a normalized conjugate theta integral"
status: draft
source:
  kind: note
depends_on: [grh_conj_kernel_equivariant, grh_star_highest_vector, grh_integral_mul_eq_class_integral, grh_is_hc_param_param_v, grh_pair_weil_integrated_fin, grh_exists_level_pair_weil, grh_pair_theta_mul, grh_pair_weil_fock_datum, grh_weyl_norm_sq_weyl_eval_perm_array, grh_adelic_cutoff_finite_volume_level, grh_level_of_le_kf, grh_is_open_level_of]
uses_definitions: [grh_aux_pair_theta, grh_weyl_index, grh_aux_pair_kappa, grh_std_level_index, grh_aux_pair_level_group, grh_space_lift, grh_pair_theta_kernel, grh_fock_datum, grh_highest_vector, grh_param_v, grh_of_alg_form, grh_aux_datum, grh_conj_kernel, grh_pair_theta, grh_aux_pair_a, grh_aux_pair_b, grh_aux_pair_2, grh_level_char, grh_aux_level_char, grh_aux_pair_det_exp, grh_form_v, grh_harmonic_poly, grh_space_quot_measure, grh_conj_weyl_rep, grh_weight_rep, grh_is_hc_param_2, grh_class_integral, grh_class_sum, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.theta_eq_smul_star_lift_swap"
  module: "New.Forms.AuxiliaryPair"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Forms/AuxiliaryPair.lean"
  lines: "169-179"
  statement_hash: "b812c9be0632"
  proof_hash: "d12810908007"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`r`$ and $`n`$ be finite index sets, let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`E`$ with index sets $`r`$ and $`n`$, and equip $`E`$ with Weil data. Write $`W`$ for the space of $`O`$ and $`V=I_n`$ for the standard definite hermitian space of $`O`$. For $`S=V,W`$, write $`G_S`$ for its adelic unitary group in the coordinates of $`S`$, and write $`G_V=G_{V,\infty}\times G_{V,f}`$.

Let $`K=K_O\subseteq K_0`$ be the [level group](../definitions/grh_aux_pair_level_group.md) of $`O`$, where $`K_0`$ is the stabilizer of the standard finite adelic lattice of $`V`$. Modulo the chosen places of $`O`$, the level $`K`$ fixes the basis vectors indexed by the image of the injection $`u_O\colon r\hookrightarrow n`$. Modulo the twist places, it preserves the span of the other basis vectors. Put $`\chi=\chi_O`$, the [level character](../definitions/grh_level_char.md), obtained by reduction and application of the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$. Let $`(\kappa,e)=(\kappa_O,e_O)`$ be the weight of the forms on $`V`$, given by the mixed weight and the [determinant exponent](../definitions/grh_aux_pair_det_exp.md) of $`O`$. With $`N=|n|`$, its components are $`\kappa(w,i)=k^+_O(w,i)+k^-_O(w,\max(N-i,0))`$ and $`e(w)=-\sum_{1\le i< N}k^-_O(w,i)`$, where $`k^\pm_O`$ are the column multiplicities of $`O`$. Set $`I=I_{n,\kappa}`$, the set of [Weyl indices](../definitions/grh_weyl_index.md), and $`d=|I|`$.

For every $`\Xi\in\mathcal F_V`$, the [space of algebraic forms](../definitions/grh_form_v.md) on $`V`$ of weight $`(\kappa,e)`$ and level $`(K,\chi)`$, write $`\phi_\Xi`$ for its underlying algebraic form. Let $`l=l_V`$ be the [doubled Harish–Chandra parameter](../definitions/grh_param_v.md) on $`V`$, in the standard indexing of $`n`$. Put $`v^+=v^+_{\kappa,l}`$, the [highest vector](../definitions/grh_highest_vector.md), and let $`F_\Xi=F_{\phi_\Xi}`$ be the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of $`\phi_\Xi`$ on $`G_V`$, formed with the parameter $`l`$ and the all-positive sign vector $`\mathbf 1`$. For $`\xi\in\mathbb C^I`$, let $`D(\xi)=\phi_O(\xi)=v_{P_\xi}\otimes\Upsilon`$ be the [Fock datum](../definitions/grh_fock_datum.md), the integrated datum on $`\mathrm{Hom}(W,V)`$, where $`P_\xi=P^{\mathrm{harm}}_O(\xi)`$ is the [harmonic polynomial](../definitions/grh_harmonic_poly.md), $`v_{P_\xi}`$ is its Fock vector, and $`\Upsilon`$ is the underlying vector of the [auxiliary finite datum](../definitions/grh_aux_datum.md) $`\Upsilon_O`$. Denote the theta kernel evaluated on a datum $`u`$ by $`T_u(y,z)=\theta^{W,V}_{a,b}(u)(y,z)`$ for $`(y,z)\in G_W\times G_V`$, where $`\theta^{W,V}_{a,b}`$ is the [theta kernel for the pair](../definitions/grh_pair_theta.md) with the characters $`a,b`$ of $`O`$.

Then, for every $`y\in G_W`$, the [theta lift](../definitions/grh_aux_pair_theta.md) $`\theta_O`$ satisfies

```math
\theta_O(\Xi)(y)=d[K_0:K]\,\overline{\int_{G_V}T_{D(v^+)}(y,z)\,\overline{F_\Xi(z)}\,d\mu_V(z)}.
```

Here $`\mu_V`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_V`$ computing the quotient integral by a cutoff for the rational subgroup. The Bochner integral uses item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). The factor $`d[K_0:K]`$ is viewed in $`\mathbb C`$ and acts by pointwise scalar multiplication. The integral is the lift of $`\overline{F_\Xi}`$ with datum $`D(v^+)`$ using the swapped kernel, which takes the $`V`$ variable first.

## Proof

Fix $`\Xi`$ and $`y\in G_W`$. Let $`\rho_\infty=\overline\rho_{\kappa,e}`$ be the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md) on $`G_{V,\infty}`$ and let $`\rho_{\mathrm{rat}}=\rho^V_{\kappa,e}`$ be the [weight representation](../definitions/grh_weight_rep.md) on the rational unitary group of $`V`$. For $`h\in G_{V,f}`$, define the complex-linear functional $`L_y(h)=\overline{\mathcal K}_O(y,h)`$ on $`\mathbb C^I`$, the [conjugated theta kernel](../definitions/grh_conj_kernel.md). By definition,

```math
L_y(h)(\xi)=\overline{T_{D(\overline\xi)}(y,(1,h))},
\qquad
\Phi_y(z):=\overline{T_{D(v^+)}(y,z)}.
```

Conjugation commutes with the integral. Thus the conjugated integral in the statement is $`\int_{G_V}\Phi_y(z)F_\Xi(z)\,d\mu_V(z)`$.

The datum $`\Upsilon`$ belongs to the finite part by the definition of $`\Upsilon_O`$. Apply the [open-subgroup invariance of finite-part vectors in the dual-pair Weil representation](grh_exists_level_pair_weil.md) to $`\Upsilon`$ for the pair $`(W,V)`$ with characters $`a,b`$. Taking the identity in the finite subgroup on the $`W`$ side gives an open subgroup on the $`V`$ side whose finite action fixes $`\Upsilon`$. Since [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), this action commutes with integration against the archimedean Fock vector $`v_{P_{v^+}}`$, so the same open subgroup fixes $`D(v^+)`$. For the swapped kernel this is the open stabilizer in the first variable required for the theta kernel to be automorphic. Hence $`z\mapsto T_{D(v^+)}(y,z)`$ is automorphic on $`V`$, and so is its complex conjugate $`\Phi_y`$.

For $`x\in G_{V,\infty}`$ and $`h\in G_{V,f}`$, we have $`(y,(x,h))=(y,(1,h))(1,(x,1))`$. By the [right translation of the theta kernel by the pair Weil representation](grh_pair_theta_mul.md), evaluation at this product equals evaluation at $`(y,(1,h))`$ with the datum acted on by the second factor. Since [the highest vector is fixed by complex conjugation](grh_star_highest_vector.md), $`\overline{v^+}=v^+`$, and the [Weil equivariance of the auxiliary Fock datum](grh_pair_weil_fock_datum.md) at the identity of $`K`$ says that this action sends $`D(v^+)`$ to $`D(\overline{\rho_\infty(x)v^+})`$. The character factor is $`\chi(1)=1`$. Taking complex conjugates and using the definition of $`L_y`$ yields

```math
\Phi_y(x,h)=L_y(h)\bigl(\rho_\infty(x)v^+\bigr).
```

The auxiliary subgroup $`K`$ is defined by reduction at the finitely many chosen and twist places. It is [contained](grh_level_of_le_kf.md) in $`K_0`$ and [open](grh_is_open_level_of.md) in $`G_{V,f}`$, so it is a level subgroup by part 7 of [Cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md). Now $`V=I_n`$ is a standard space, and by the [Harish–Chandra parameter of an auxiliary pair](grh_is_hc_param_param_v.md) on $`V`$, $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. Apply the [integral of an automorphic function against an algebraic form on a standard unitary space](grh_integral_mul_eq_class_integral.md) with the automorphic function $`\Phi_y`$, the linear functionals $`L_y(h)`$, and the form $`\phi_\Xi`$. With $`f_y(h)=L_y(h)(\phi_\Xi(h))`$ and $`\Gamma_f=\Gamma_{I_n,f}`$, the finite-adelic image of the rational unitary group, this gives

```math
\int_{G_V}\Phi_y(z)F_\Xi(z)\,d\mu_V(z)
=\bigl(d[K_0:K]\bigr)^{-1}\int_{\Gamma_f\backslash G_{V,f}}f_y(h)\,dh_K,
```

where the right side is the [class integral](../definitions/grh_class_integral.md) normalized at $`K`$.

For every $`h\in G_{V,f}`$ and $`k\in K`$, the transformation law for smooth forms in a character level space at the rational identity gives $`\phi_\Xi(hk)=\chi(k)\phi_\Xi(h)`$. At the rational identity, the [rational and level equivariance of the conjugated theta kernel](grh_conj_kernel_equivariant.md) gives $`L_y(hk)(\chi(k)\xi)=L_y(h)(\xi)`$ for every $`\xi`$. Substituting $`\xi=\phi_\Xi(h)`$ proves $`f_y(hk)=f_y(h)`$. Therefore, since the class integral equals the class sum at a right-invariant level, the class integral is the [stabilizer-weighted class sum](../definitions/grh_class_sum.md) $`\Sigma_{\Gamma_f\backslash G_{V,f}/K}(f_y)`$, which is $`\theta_O(\Xi)(y)`$ by the definition of $`\theta_O`$.

At each infinite place, use the standard bijection from the finite row set $`n`$ to $`\{0,\ldots,N-1\}`$. For this family of bijections and the weight $`\kappa`$, the [Weyl evaluation at the permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md). If $`I`$ were empty, the evaluation vector in $`\mathbb C^I`$ would be zero and its squared Gram norm would be zero. Thus $`d=|I|>0`$. The open cosets of $`K`$ cover the compact group $`K_0`$, so there are finitely many, including $`K`$ itself. Hence the [standard level index](../definitions/grh_std_level_index.md) $`[K_0:K\cap K_0]=[K_0:K]`$ is positive. Multiplication by the nonzero complex scalar $`d[K_0:K]`$ now gives the asserted equality at $`y`$. Since $`y`$ was arbitrary, the functions are equal.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Forms/AuxiliaryPair.lean#L169-L179)

```lean
/-- For a form Ξ on V, the lift θΞ to W is dim V_λ' · [K₀ : level] times the complex conjugate
of the descent of conj(F_Ξ) with datum P_{v⁺} ⊗ Υ, where F_Ξ and v⁺ are taken for the
parameter `AuxPair.paramV`. -/
lemma AuxPair.theta_eq_smul_star_lift_swap Ξ : O.θ Ξ = (card (WeylIndex n O.κ) * stdLevelIndex
  O.levelGroup : ℂ) • star (Space.lift O.pairThetaKernel.swap
  (O.fockDatum (highestVector _ O.paramV)) (star (ofAlgForm O.paramV 1 Ξ.1))) := by
  ext y; simp [Space.lift, ← integral_conj, -Fintype.card_pi]
  have H k g := levelSpace_smoothFormRep_apply Ξ.2 1 g k ▸ O.conjKernel_equivariant _ _ _ y g
  erw [← star_highestVector, Space.integral_mul_eq_classIntegral O.isHCParam_paramV O.levelGroup
    ((O.pairThetaKernel.swap.isAutomorphic _ (by erw [pairWeil_integrated_fin O.W,
    (exists_level_pairWeil _ _ O.auxDatum.2).choose_spec.choose_spec _ (one_mem _) · ·]) y).conj)
    (O.conjKernel y) (by simpa [← pairTheta_mul]
    using! congr(star <| pairTheta _ _ O.a O.b $(O.pairWeil_fockDatum · 1 _) ⟨_, 1, ·⟩)),
    classIntegral_eq_classSum (by simpa using! H)]; simp [field, θ, -Fintype.card_pi]
```
