---
type: lemma
title: "Finite adelic equivariance of the auxiliary theta lift"
status: draft
source:
  kind: note
depends_on: [grh_theta_eq_smul_star_lift_swap, grh_is_automorphic_alg_form_coeff, grh_pair_weil_integrated_fin, grh_pair_weil_upsilon, grh_reduce_family_lift_residue, grh_alg_form_coeff_alg_form_rep, grh_lift_equivariant]
uses_definitions: [grh_aux_pair_theta, grh_form_action, grh_pair_theta_kernel, grh_space_lift, grh_weil_data, grh_aux_pair_2, grh_form_v, grh_aux_pair_det_exp, grh_aux_pair_level_group, grh_aux_level_char, grh_first_block_hom, grh_lift_residue, grh_aux_datum, grh_harmonic_poly, grh_highest_vector, grh_param_v, grh_fock_datum, grh_of_alg_form, grh_weyl_index, grh_std_level_index, grh_chosen_gl_rep, grh_level_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "AuxPair.theta_mul_eq_theta_formAction"
  module: "New.Selmer.FitTwists"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Selmer/FitTwists.lean"
  lines: "205-212"
  statement_hash: "7cf62068ae4b"
  proof_hash: "3fd5e0ac0575"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding at each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`r`$ and $`n`$ be finite index sets and let $`O`$ be an [auxiliary pair](../definitions/grh_aux_pair_2.md) for $`(E,r,n)`$. Write $`W`$ for the space of $`O`$ and $`V=I_n`$ for the standard definite space. In the adelic coordinates of $`W`$, write $`G_W=G_\infty(E,\varepsilon_O)\times G_f(E,r)`$, where $`\varepsilon_O`$ are the signs of $`O`$. Let $`K_0(E,r)=G_f(E,r)\cap\mathrm{GL}_r(\widehat{\mathcal O}_E)`$ be the stabilizer of the standard lattice in the finite factor.

Take $`k\in K_0(E,r)`$ and a family $`s=(s_i)_{i\in I_{\mathrm{ch}}}`$ with $`s_i\in\mathrm{GL}_r(k_{w^{\mathrm{ch}}_i})`$, where $`I_{\mathrm{ch}}`$ is the index set of the chosen places of $`O`$, $`w^{\mathrm{ch}}_i`$ is the chosen place at $`i`$, and $`k_{w^{\mathrm{ch}}_i}`$ is the residue field at $`w^{\mathrm{ch}}_i`$. Suppose that the reduction of $`k`$ at each $`w^{\mathrm{ch}}_i`$ is $`s_i`$. Let $`\mathcal F_V`$ denote the space of [algebraic forms at auxiliary level](../definitions/grh_form_v.md) on $`V`$ of weight $`(\kappa_O,e_O)`$, with $`e_O`$ the [determinant exponent](../definitions/grh_aux_pair_det_exp.md), level the [congruence subgroup](../definitions/grh_aux_pair_level_group.md) $`K_O`$, and character induced by the [auxiliary level character](../definitions/grh_aux_level_char.md) $`\bar\chi_O`$ via reduction. Denote the class-sum [theta transform](../definitions/grh_aux_pair_theta.md) by $`\theta_O`$ and the [determinant-twisted right translation](../definitions/grh_form_action.md) of the residue groups by $`\rho_O`$. Then for every $`\Xi\in\mathcal F_V`$ and every $`g\in G_W`$,
```math
(\theta_O\Xi)\bigl(g(1,k)\bigr)=(\theta_O(\rho_O(s)\Xi))(g).
```
Here $`(1,k)`$ has identity archimedean component and finite component the image of $`k`$ in $`G_f(E,r)`$.

## Proof

Let $`G_V=G(E,1)`$ be the adelic group of $`V`$, with all signs equal to $`1`$. Put $`c=\prod_{i\in I_{\mathrm{ch}}}\psi_{w^{\mathrm{ch}}_i}(\det s_i)`$, with $`\psi_w`$ the tame characters of $`O`$. The [first-block embedding](../definitions/grh_first_block_hom.md) sends $`s`$ to the family $`\mathrm{diag}_{u_O}(s,1)`$ with block $`s_i`$ on the coordinates indexed by the image of the injection $`u_O`$ and identity on the complementary coordinates at each chosen place, and with the identity matrix at each twist place. Let $`a\in K_0(E,n)`$ be the [chosen lift](../definitions/grh_lift_residue.md) of this family for the combined family of chosen and twist places. The combined family is finite, injective, and disjoint from its conjugate by the level-place data of $`O`$. Thus [the reduction of the chosen residue lift](grh_reduce_family_lift_residue.md) gives the required reductions $`\mathrm{red}_{\mathbf w}(a)`$ of $`a`$ at all of these places. Write $`a_V=(1,a)\in G_V`$ and $`k_W=(1,k)\in G_W`$.

Let $`\mathcal K_O`$ be the [theta kernel of the auxiliary pair](../definitions/grh_pair_theta_kernel.md), let $`\lambda`$ be its theta functional, and write $`\omega`$ for its representation on $`\mathcal S(\mathrm{Hom}(W,V))`$ in the order $`G_W\times G_V`$. Let $`\Upsilon_O`$ be the [auxiliary finite datum](../definitions/grh_aux_datum.md) and let $`v`$ be the Fock vector of $`P_O^{\mathrm{harm}}(\xi^+)`$, where $`P_O^{\mathrm{harm}}`$ is the [harmonic polynomial map](../definitions/grh_harmonic_poly.md) of $`O`$ and $`\xi^+=v^+_{\kappa_O,l_V}`$ is the [highest weight coordinate vector](../definitions/grh_highest_vector.md) for the mixed weight and the [doubled Harish–Chandra parameter](../definitions/grh_param_v.md) $`l_V`$. Put $`\phi=\phi_O(\xi^+)`$, the [Fock datum](../definitions/grh_fock_datum.md), obtained by integrating $`v`$ against $`\Upsilon_O`$. The hypothesis on $`k`$ and the reductions of $`a`$ give the hypothesis of [the Weil transformation law for the auxiliary datum](grh_pair_weil_upsilon.md) with the identity as the auxiliary-level element. Its auxiliary-level character value is $`1`$, so $`\omega(k_W,a_V)\Upsilon_O=c^{-1}\Upsilon_O`$. Since [finite adelic Weil operators commute with archimedean integration](grh_pair_weil_integrated_fin.md), this finite adelic action commutes with integration against the Fock vector $`v`$. Linearity in the finite datum gives
```math
\omega(k_W,a_V)\phi=c^{-1}\phi.
```

For a form $`\Upsilon\in\mathcal F_V`$, write $`F_\Upsilon`$ for the [highest-vector coefficient](../definitions/grh_of_alg_form.md) of its underlying algebraic form, formed with $`l_V`$ and the all-positive signs. Let $`L=\Theta_{\mathcal K_O^{\mathrm{sw}}}`$ denote the [theta lift](../definitions/grh_space_lift.md) for the swapped kernel $`\mathcal K_O^{\mathrm{sw}}`$. Thus, with $`d\mu_V`$ the cutoff measure used to compute the quotient integral,
```math
L(\eta,y)(h)=\int_{G_V}\lambda\bigl(\omega(h,x)\eta\bigr)y(x)\,d\mu_V(x).
```
By [the expression of the auxiliary theta lift as a normalized conjugate theta integral](grh_theta_eq_smul_star_lift_swap.md), $`(\theta_O\Upsilon)(h)=C\,\overline{L(\phi,\overline{F_\Upsilon})(h)}`$, where $`C=\#I_{n,\kappa_O}\cdot[K_0:K_O\cap K_0]`$ is the cardinality of the [index set of chosen standard fillings](../definitions/grh_weyl_index.md) times the [standard level index](../definitions/grh_std_level_index.md) of $`K_O`$, viewed as a complex scalar. By [the automorphy of coefficients of algebraic forms on a standard unitary space](grh_is_automorphic_alg_form_coeff.md), applied to $`V`$, and since the complex conjugate of an automorphic function is automorphic, the function $`\overline{F_\Xi}`$ is automorphic. Apply [the right-translation equivariance of the theta lift](grh_lift_equivariant.md) to the swapped kernel with $`a_V`$ in the source group and $`k_W`$ in the target group. The swapped representation at $`(a_V,k_W)`$ is $`\omega(k_W,a_V)`$, so the preceding transformation of $`\phi`$ yields
```math
L(\phi,\overline{F_\Xi})(gk_W)
=L\bigl(c^{-1}\phi,\,x\mapsto\overline{F_\Xi(xa_V)}\bigr)(g).
```

Set $`\Xi'=\rho_O(s)\Xi`$. The definitions of $`\rho_O`$, of the [chosen-place representation on level vectors](../definitions/grh_chosen_gl_rep.md) $`\rho_{O,\pi}`$, and of the [representation on a level space](../definitions/grh_level_rep.md) induced by the first-block embedding give its underlying algebraic form as $`c`$ times the right translate of $`\Xi`$ by $`a`$. By linearity of the coefficient map and [the compatibility of algebraic-form coefficients with finite adelic right translation](grh_alg_form_coeff_alg_form_rep.md), this gives $`F_{\Xi'}(x)=c F_\Xi(xa_V)`$. Each determinant $`\det s_i`$ lies in the finite multiplicative group $`k_{w^{\mathrm{ch}}_i}^\times`$, and its character value is a root of unity because the character preserves products and the identity. Therefore $`\overline c=c^{-1}`$, and $`\overline{F_{\Xi'}(x)}=c^{-1}\overline{F_\Xi(xa_V)}`$. In the displayed integral for $`L`$, complex linearity of $`\omega(g,x)`$ and $`\lambda`$ then gives the pointwise identity
```math
\lambda\bigl(\omega(g,x)(c^{-1}\phi)\bigr)\overline{F_\Xi(xa_V)}
=\lambda\bigl(\omega(g,x)\phi\bigr)\overline{F_{\Xi'}(x)}.
```
The integrals agree by equality of their integrands. Taking complex conjugates and multiplying by the common factor $`C`$ gives $`(\theta_O\Xi)(gk_W)=(\theta_O\Xi')(g)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Selmer/FitTwists.lean#L205-L212)

```lean
/-- If k stabilises the standard lattice of W and has reduction s at the chosen places above g,
then (θΞ)(gk) = θ(sΞ)(g) for every form Ξ on V and every adelic g. -/
lemma AuxPair.theta_mul_eq_theta_formAction k {s} (hk : reduceFamily _ k = s) Ξ g :
  O.θ Ξ (g * (1, k.1)) = O.θ (O.formAction s Ξ) g := by
  simp [← hk, theta_eq_smul_star_lift_swap]; left
  erw [O.pairThetaKernel.swap.lift_equivariant (isAutomorphic_algFormCoeff Ξ.1).conj, map_smul,
    pairWeil_integrated_fin O.W, O.pairWeil_upsilon k _ 1 (reduceFamily_liftResidue _)]
  simp [Space.lift, ← algFormCoeff_algFormRep, ← Finset.prod_inv_distrib, ← inv_apply_eq_inv',
    ← star_apply']
  ac_rfl
```
