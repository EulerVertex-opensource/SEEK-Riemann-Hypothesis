---
type: lemma
title: "The finite class-sum kernels realize the adelic theta lift for definite unitary pairs"
status: draft
source:
  kind: note
depends_on: [grh_is_hc_param_hc_parameter, grh_highest_vector_cyclic, grh_pair_weil_integrated, grh_real_pair_weil_poly_vector, grh_is_form_of_alg_form, grh_lift_omega_left, grh_exists_lift_of_alg_form_eq_smul, grh_mem_rapid_functions, grh_is_automorphic_alg_form_coeff, grh_integrable_theta_mul, grh_params_correspond_iff, grh_is_edge_joint_harmonic, grh_fits_ranks_refl, grh_schur_map, grh_integrable_of_compact_space]
uses_definitions: [grh_cm_type_2, grh_weil_data, lib_unitary_group_hermitian_adelic, grh_is_lift_weight, grh_is_theta_lift, grh_theta_kernel_2, grh_conj_weyl_rep, grh_std_space_2, grh_alg_form_coeff, grh_space_finite_part, grh_integrated, grh_poly_vector, grh_weyl_index, grh_kernel_lift, grh_schur_jet, grh_jet_series, grh_space_quot_measure, grh_gram_form, grh_of_alg_form, grh_real_pair_weil, grh_joint_harmonic, grh_space_lift, grh_pair_theta_ker, grh_std_level_index, grh_is_level_2, grh_is_half_edge]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isThetaLift_thetaKernel"
  module: "Lib.Weil.CompactLift.RallisFormula"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/CompactLift/RallisFormula.lean"
  lines: "94-118"
  statement_hash: "5faee6c39bbc"
  proof_hash: "a176ad8b5320"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and fix a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`V_E^\infty`$ for its infinite places. Let $`n,n'`$ be nonempty finite index sets of cardinalities $`N,N'`$. Let $`\kappa\colon V_E^\infty\times\mathbb N\to\mathbb N`$ and $`e,e_a,e_b\colon V_E^\infty\to\mathbb Z`$. Assume $`N< N'`$ and, for each $`\tau\in V_E^\infty`$, assume $`\kappa(\tau,j)=0`$ for every natural number $`N< j< N'`$ and $`e(\tau)=e_b(\tau)+\kappa(\tau,N)`$, with the last summand viewed as an integer.

For $`m=n,n'`$, let $`I_m`$ be the standard definite hermitian space with identity Gram matrix and identity adelic frame. Write $`G_m=G_{m,\infty}\times G_{m,f}`$ for its adelic unitary group, where $`G_{m,\infty}=\prod_{\tau\in V_E^\infty}U(I_m,\mathbb C)`$ and $`G_{m,f}`$ is the group of invertible matrices over the finite adeles of $`E`$ with $`g^*g=1`$. Let $`K\le G_{n,f}`$ be open and contained in the stabilizer $`K_0`$ of the standard integral adelic lattice. Fix $`c\in\mathbb C`$ with $`c\ne 0`$.

Let $`O`$ be an arbitrary index set and let $`a(o,m)`$, for $`o\in O`$ and each finite index set $`m`$, be a continuous circle-valued character of the norm-one adeles of $`E`$ that is trivial on rational points. For each $`o\in O`$ and finite place $`w`$, let $`\psi_{o,w}`$ and $`\psi'_{o,w}`$ be complex multiplicative characters of the residue field at $`w`$, extended by zero at zero. Assume $`a(o,n)`$ has weight $`e_a`$ and tame part $`\psi_o`$, and $`a(o,n')`$ has weight $`e_b`$ and tame part $`\psi'_o`$. Here having weight $`d`$ and tame part $`\eta`$ means that $`\eta_w`$ is trivial for all but finitely many $`w`$ and, on a norm-one adele $`u`$ with integral finite part, the character takes the value $`\prod_{\tau\in V_E^\infty}u_\tau^{d(\tau)}\prod_w\eta_w(u_w\bmod w)`$.

Put $`V=\mathrm{Hom}(I_n,I_{n'})`$, $`X=\mathcal S(V)`$, the Banach Weil model, and $`D=\mathcal W_f(V)\subseteq X`$, the [finite part](../definitions/grh_space_finite_part.md), the span of the finite Heisenberg translates of the vacuum. Write $`\theta`$ for the theta functional of $`V`$, and $`I_V(v)\Phi`$ for the [integrated Heisenberg action](../definitions/grh_integrated.md) of a real Fock vector $`v`$ on $`\Phi\in D`$ viewed in $`X`$. For a complex polynomial $`P`$ in the variables indexed by $`V_E^\infty\times n'\times n`$, let $`v_P`$ be its [polynomial Fock vector](../definitions/grh_poly_vector.md), given in the positive Fock coordinates by $`v_P(z)=P(\bar z)\exp(-\sum_j |z_j|^2/2)`$, with the sum over those coordinates. Let $`\omega_o`$ be the pair Weil representation on $`X`$ twisted by $`a(o,n)(\det h)\,a(o,n')(\det g)^{-1}`$ at $`(g,h)\in G_n\times G_{n'}`$.

Set $`B_m=\mathbb C^{I_{m,\kappa}}`$, with $`I_{m,\kappa}`$ the [Weyl index set](../definitions/grh_weyl_index.md), and write $`\overline\rho_n=\overline\rho^{\,n}_{\kappa,e}`$ and $`\overline\rho_{n'}=\overline\rho^{\,n'}_{\kappa,e_a}`$ for the [complex-conjugate Weyl representations](../definitions/grh_conj_weyl_rep.md) with weights $`(\kappa,e)`$ and $`(\kappa,e_a)`$, respectively. Write $`A_n=\mathcal A^{\mathrm{sm}}_{\kappa,e}(n)`$ and $`A_{n'}=\mathcal A^{\mathrm{sm}}_{\kappa,e_a}(n')`$ for the corresponding spaces of algebraic forms. These are functions on the respective finite adelic groups with values in $`B_m`$, open right stabilizer, and rational equivariance $`\phi(\gamma_f g_f)=\overline\rho_m(\gamma_\infty)\phi(g_f)`$ for rational unitary $`\gamma`$. For a complex-linear functional $`t`$ on $`B_m`$, write $`F^t_\phi(g)=t(\overline\rho_m(g_\infty^{-1})\phi(g_f))`$ for the [coefficient](../definitions/grh_alg_form_coeff.md) of $`\phi`$ along $`t`$.

Let $`L_o\colon D\times A_n\to A_{n'}`$, $`L_o(\Phi,\phi)=\Theta_{k_o}(\Phi)\phi`$, be the bilinear [theta lift](../definitions/grh_kernel_lift.md) of the [theta kernel of the standard definite pair](../definitions/grh_theta_kernel_2.md) $`k_o=k^\theta_c`$ with the given weights, characters, scale and level. Thus, at $`h_f\in G_{n',f}`$, it takes the class integral of $`g_f\mapsto J_c(\omega_{o,f}(g_f,h_f)\Phi)\phi(g_f)`$ modulo the finite adelic image of the rational unitary group of $`I_n`$. Here $`\omega_{o,f}`$ is the restriction to the finite adelic factors, $`J_c(\Phi)=\mathcal J_\kappa(T_{V,c}\Phi)`$ is the matrix obtained by applying the [Schur jet matrix](../definitions/grh_schur_jet.md) with column data $`\kappa`$ to the [scaled theta jet series](../definitions/grh_jet_series.md) at scale $`c`$, and the class integral is normalized by $`\mathrm{vol}(K)=1`$.

For every such polynomial $`P`$ and every complex-linear $`t\colon B_n\to\mathbb C`$, there exists a complex-linear $`t'\colon B_{n'}\to\mathbb C`$ such that for every $`o\in O`$, $`\Phi\in D`$, $`\phi\in A_n`$ and $`h\in G_{n'}`$,

```math
\int_{G_n}\theta\bigl(\omega_o(g,h)(I_V(v_P)\Phi)\bigr)\,F^{t}_{\phi}(g)\,d\mu_n(g)
= F^{t'}_{L_o(\Phi,\phi)}(h).
```

Here $`\mu_n=\mu_{I_n}`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_n`$ obtained from the specified Haar measure by the counting-measure cutoff for the rational subgroup of $`I_n`$. It computes the integral over the rational quotient.

## Proof

Choose the doubled Harish–Chandra parameters $`\ell`$ for $`(n,\kappa,e)`$ and $`\ell'`$ for $`(n',\kappa,e_a)`$ from [the Harish–Chandra parameter indexed by a finite set](grh_is_hc_param_hc_parameter.md). Explicitly, for a finite index set $`m`$ with a fixed numbering $`p_m\colon m\to\{0,\ldots,|m|-1\}`$ and the corresponding integer weight $`d`$, the parameter at $`(\tau,i)`$ is

```math
2\left(d(\tau)+\sum_{p_m(i)< j<|m|}\kappa(\tau,j)\right)+|m|-1-2p_m(i).
```

In particular the parameters are injective at each place. Let $`t_0`$ and $`s_0`$ be the linear functionals obtained by pairing in the second argument of the [Gram form](../definitions/grh_gram_form.md) $`\langle\cdot,\cdot\rangle_{G_{n,\kappa}}`$ (respectively $`\langle\cdot,\cdot\rangle_{G_{n',\kappa}}`$) with the highest vectors for $`\ell`$ and $`\ell'`$, respectively. For $`\phi'\in A_{n'}`$, the corresponding [highest-vector coefficients](../definitions/grh_of_alg_form.md) are $`F^{t_0}_\phi`$ on the source and $`F^{s_0}_{\phi'}`$ on the target.

Fix $`P`$ and $`t`$. If $`u\in B_n`$ is killed by every $`t_0\circ\overline\rho_n(x)`$ with $`x\in G_{n,\infty}`$, the first alternative in the hypothesis of [cyclicity of the highest vector](grh_highest_vector_cyclic.md) gives $`t(u)=0`$. Thus the common kernel of these functionals is contained in $`\ker t`$. In the finite-dimensional dual, a functional vanishing on the common kernel of a family of functionals lies in their span, so $`t`$ lies in their span. Hence there is a finite set $`S\subseteq G_{n,\infty}`$ with complex coefficients $`r_x`$ such that

```math
t=\sum_{x\in S}r_x\,t_0\circ\overline\rho_n(x).
```

Let $`\Omega=\omega^\infty_{e_a,e_b}`$ be the [real pair Weil representation](../definitions/grh_real_pair_weil.md) with weights $`(e_a,e_b)`$, and let $`v_J`$ be the Fock vector of the [joint harmonic polynomial](../definitions/grh_joint_harmonic.md) $`P^{\mathrm{harm}}_{\ell,\ell'}`$ for these weights and the all-positive signs on both sides. The lift-weight hypothesis and the two Harish–Chandra parameter conditions imply parameter correspondence by [the theta correspondence for Harish–Chandra parameters with all signs positive](grh_params_correspond_iff.md). Hence [the product of local joint harmonics gives an edge for the real Weil representation](grh_is_edge_joint_harmonic.md), which supplies the half-edge for $`\Omega`$ with source and target type kernels attached to $`\ell`$ and $`\ell'`$ and with distinguished vector $`v_J`$.

For each $`x\in S`$ set $`v_x=\Omega(x,1)v_{r_xP}`$. By [the archimedean Weil action on polynomial vectors](grh_real_pair_weil_poly_vector.md), $`v_x`$ is a polynomial Fock vector. Indeed, for the all-positive signs the block-diagonal algebra is the full matrix algebra, so the action in that lemma takes a polynomial to a determinant scalar times a polynomial obtained by a linear substitution of the variables. Apply the convolution formula in part 3 of the [half-edge condition](../definitions/grh_is_half_edge.md) to $`v_x`$ and choose the resulting continuous compactly supported function $`\alpha_x`$ on $`G_{n',\infty}`$. The lemma chooses $`\alpha_x`$ before the adelic theta kernel, the finite datum and the source form are supplied.

For $`u\in X`$ and a scalar source function $`F`$, write $`\mathcal T_o(u,F)=\Theta_{\mathcal K_o}(u,F)`$ for the [theta lift](../definitions/grh_space_lift.md) using the [theta kernel for the pair](../definitions/grh_pair_theta_ker.md) $`\mathcal K_o=\mathcal K^{I_n,I_{n'}}_{a(o,n),a(o,n')}`$. Let $`\lambda=\beta/[K_0:K\cap K_0]`$, with $`\beta`$ chosen by [the theta lift as a scaled algebraic class integral](grh_exists_lift_of_alg_form_eq_smul.md) for $`\ell,\ell'`$ and the given weights and scale, and $`[K_0:K\cap K_0]`$ the [standard level index](../definitions/grh_std_level_index.md). The lemma chooses $`\beta`$ before the characters and finite data. The index is $`[K_0:K]`$, which is finite and positive because $`K`$ is open in the compact group $`K_0`$. That lemma gives, for every $`o,\Phi,\phi`$,

```math
\mathcal T_o\bigl(I_V(v_J)\Phi,F^{t_0}_{\phi}\bigr)
=\lambda\,F^{s_0}_{L_o(\Phi,\phi)}.
```

Define a functional on $`B_{n'}`$ by

```math
t'(u)=\sum_{x\in S}\int_{G_{n',\infty}}\alpha_x(y)\lambda\,s_0\bigl(\overline\rho_{n'}(y^{-1})u\bigr)\,dy,
```

where $`dy`$ is the Haar measure used by the right convolution $`R_\infty`$. To see continuity, let $`Z_\tau=(X_{\tau ij})_{i,j\in n'}`$ be the generic matrix at each infinite place over the complex polynomial ring in all these entries. For any tuple $`A`$ of complex matrices of the same sizes, evaluation at $`A`$ sends $`Z_\tau`$ to $`A_\tau`$. Both index sets at each place are $`n'`$, so [reflexivity of the rank-fit condition](grh_fits_ranks_refl.md) applies to $`\kappa`$. By [base change for Schur matrices](grh_schur_map.md), evaluation sends each entry of $`S_\kappa(Z)`$ to the corresponding entry of $`S_\kappa(A)`$. The latter entries are therefore polynomial functions of $`A`$. On the target group the representing matrix is $`S_\kappa(\bar y)`$ multiplied by $`\prod_\tau\det(\bar y_\tau)^{e_a(\tau)}`$. Entrywise conjugation is continuous, and each determinant is nonzero on the unitary group, so its integer power is continuous. For fixed $`u`$, inversion, matrix multiplication by $`u`$, the linear functional $`s_0`$ on the finite-dimensional target, and multiplication by $`\lambda\alpha_x(y)`$ thus give a continuous integrand. Each unitary factor for the identity form is a closed set of matrices with entries of modulus at most one, hence compact. The finite product is compact, so its Haar measure integrates each of these continuous functions. Integration preserves linearity in $`u`$, and evaluation of the strong integral identifies each summand with evaluation of the strong integral of the indicated family of linear functionals. This construction uses $`P,t`$ and the fixed theorem data and supplies a single $`t'`$ before $`o,\Phi,\phi,h`$ are chosen.

Now fix $`o,\Phi,\phi`$. Put $`F_0=F^{t_0}_{\phi}`$ and $`F_x=F^{t_0\circ\overline\rho_n(x)}_{\phi}`$. By [the adelic form attached to an algebraic form](grh_is_form_of_alg_form.md), $`F_0`$ is a form of the required source type. The compatibility required by the half-edge lemma is exactly [the archimedean action of the adelic Weil representation on integrated vectors](grh_pair_weil_integrated.md) with the two character-weight hypotheses at $`o`$. Its convolution identity gives

```math
\mathcal T_o(I_V(v_x)\Phi,F_0)
=R_\infty(\alpha_x)\,\mathcal T_o(I_V(v_J)\Phi,F_0).
```

By the same action formula, the datum on the left is $`\omega_o((x,1),1)(I_V(v_{r_xP})\Phi)`$. Since $`F_0`$ is automorphic, [first-factor equivariance of the theta lift](grh_lift_omega_left.md) moves this action into the source function as $`g\mapsto F_0(g(x^{-1},1))`$. The finite component of $`g`$ is unchanged by this translation, and $`(g_\infty x^{-1})^{-1}=xg_\infty^{-1}`$. Consequently the translated function is $`F_x`$. By linearity of the polynomial vector map, the integrated action and the theta integrand, the left side is $`r_x\mathcal T_o(I_V(v_P)\Phi,F_x)`$.

For the right side, write $`\phi'=L_o(\Phi,\phi)`$. Substitute the identity with scalar $`\lambda`$ and expand the right convolution. At $`h=(h_\infty,h_f)`$ one obtains

```math
r_x\mathcal T_o(I_V(v_P)\Phi,F_x)(h)
=\int_{G_{n',\infty}}\alpha_x(y)\lambda\,s_0\bigl(\overline\rho_{n'}(y^{-1})\overline\rho_{n'}(h_\infty^{-1})\phi'(h_f)\bigr)\,dy.
```

The order of the operators comes from $`(h_\infty y)^{-1}=y^{-1}h_\infty^{-1}`$ in the formula for the coefficient. On the source side each $`F_x`$ is automorphic by [automorphy of coefficients of algebraic forms](grh_is_automorphic_alg_form_coeff.md). Since the source signs are all positive, [rapid decay of automorphic functions when all signs agree](grh_mem_rapid_functions.md) makes each $`F_x`$ rapidly decreasing, and the [integrability of theta integrands against rapidly decreasing functions](grh_integrable_theta_mul.md) gives integrability of each theta integrand. We may therefore sum the displayed identities under the source integral. The sum of the source coefficients is $`F^t_\phi`$ by the expansion of $`t`$. The sum on the right is $`t'(\overline\rho_{n'}(h_\infty^{-1})\phi'(h_f))=F^{t'}_{\phi'}(h)`$ by the definition of $`t'`$. Since the four adelic inputs were arbitrary, this proves the stated identity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/CompactLift/RallisFormula.lean#L94-L118)

```lean
/-- For ranks 0 < |n| < |n′|, weights as in `IsLiftWeight`, a level K, a scale c ≠ 0 and characters
of weights ea, eb, the lifts by the kernels `thetaKernel` are theta lifts in the sense of
`Space.IsThetaLift`.

Known result: Theta lift for a definite unitary pair as a class sum on algebraic modular forms. -/
lemma isThetaLift_thetaKernel [CMType E] [WeilData E] [Fintype n] [Fintype n'] {κ e ea eb} [Nonempty
  n] [Nonempty n'] {O a c} {K : Subgroup (Gf E n)} [IsLevel K] {hκ : IsLiftWeight n n' κ eb e} (hc :
  c ≠ 0) {ψ ψ' : O → _} {ha hb : ∀ _, _} : IsThetaLift κ e ea a fun o ↦ (thetaKernel hκ c
  (ha o : (a o n).HasWeight _ (ψ o)) (hb o : (a o n').HasWeight _ (ψ' o)) K).lift := fun P t ↦ by
  obtain ⟨g, k⟩ := isHCParam_hcParameter n κ e, isHCParam_hcParameter n' κ ea
  obtain ⟨r, rfl⟩ :=
    Finsupp.mem_span_range_iff_exists_finsupp.1 (FiniteDimensional.mem_span_of_iInf_ker_le_ker
    (L := (_ ∘ₗ conjWeylRep κ e ·)) (highestVector_cyclic (g · |>.1) e t · ∘ by aesop))
  apply Exists.intro (∑ x ∈ _,
    (strongIntegral _ (.mk <| (_ : ℂ) • _ ∘ₗ conjWeylRep κ ea ·⁻¹)).1); introv
  simp_rw [algFormCoeff_apply, Finsupp.sum, LinearMap.sum_apply, ← algFormCoeff_apply,
    Finset.mul_sum]
  rw [integral_finsetSum]; rcongr x
  have W := pairWeil_integrated (stdSpace E n) (stdSpace E n') (a o n) (a o n')
  have := W x 1 ↑(r x • P) Φ ▸ ((((g.paramsCorrespond_iff hκ).2
    k).isEdge_jointHarmonic.lift_isForm_and_eq_realConv _ (by simp [↓realPairWeil_polyVector,
    ← map_smul])).choose_spec (pairThetaKer ..) W (isForm_ofAlgForm g φ)).2
  rw [Prod.mk_one_one, ThetaKernel.lift_omega_left,
    (exists_lift_ofAlgForm_eq_smul g k hκ hc).choose_spec K _ rfl] at this
  erw [algFormCoeff_apply, strongIntegral_apply]
  simpa [realConv, algFormCoeff, ← mul_assoc, lift,
    mul_comm _ (r x)] using congr($this h); all_goals intros
  simpa using integrable_of_compactSpace
  any_goals apply_rules [(pairThetaKer ..).integrable_theta_mul, IsAutomorphic.mem_rapidFunctions,
    isAutomorphic_algFormCoeff] <;> simp
```
