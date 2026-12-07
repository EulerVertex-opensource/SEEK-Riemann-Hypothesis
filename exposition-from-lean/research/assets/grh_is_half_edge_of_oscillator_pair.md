---
type: lemma
title: "Tensor products of joint harmononics give theta-lift half edges"
status: draft
source:
  kind: note
depends_on: [grh_integral_pi_tensor_eq_integrated_rep, grh_is_cusp_kernel_type_kernel, grh_lift_mul_right, grh_pi_tensor_poly_vector, grh_has_gap_neg, grh_gap_integrable_norm_pow_smul_ds_kernel, grh_gap_re_inner_integrated_rep_pos, grh_gap_exists_bump_integrated_rep_eq, grh_gap_mem_rapid_functions, grh_theta_kernel_exists_clm_lift, grh_gap_integrated_rep_fix, grh_fixes_left_lift, grh_gap_is_form_real_conv, grh_conj_ds_kernel_neg, grh_lift_omega_left, grh_adelic_cutoff_finite_volume_level, grh_compact_dual_haar_measure, grh_weil_model_complete_schwartz_bruhat, grh_theta_kernel_moderate_growth]
uses_definitions: [grh_oscillator_pair, grh_is_joint_harmonic, grh_pi_tensor_2, grh_is_half_edge, grh_type_kernel, grh_poly_vector, grh_real_inner, grh_bump_product, grh_space_lift, grh_weil_data, grh_fock_space, grh_real_signs, grh_fock_dual_pair, grh_ds_kernel, grh_is_cusp_kernel, grh_space_2, grh_theta_kernel, grh_integrated, grh_space_is_form, grh_space_quot_measure, grh_is_unitary_rep_2, grh_is_match_2, grh_has_large_gap]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "isHalfEdge_of_oscillatorPair"
  module: "Lib.Weil.Lift.Edge"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Lift/Edge.lean"
  lines: "76-111"
  statement_hash: "4be541725bf7"
  proof_hash: "e79502a53197"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at every infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`W`$ for its set of infinite places. Let $`n,n',\iota`$ be finite index sets, with $`n`$ and $`n'`$ nonempty, and let $`s,t,\eta`$ be sign functions on $`n,n',\iota`$, respectively, with values in $`\mathbb Z^\times=\{\pm1\}`$. Put $`U_s=U(\mathrm{diag}s)`$ and $`U_t=U(\mathrm{diag}t)`$ over $`\mathbb C`$, and write $`A_s=\prod_{w\in W}U_s`$ and $`A_t=\prod_{w\in W}U_t`$. Let $`\mathcal F_\eta`$ be the signed [Fock space](../definitions/grh_fock_space.md) and $`H=\mathcal F_{\eta_\infty}`$, with the [signs](../definitions/grh_real_signs.md) $`\eta_\infty(w,i)=\eta(i)`$. Write $`J(v)=\bigotimes_w v_w`$ for the [tensor product of Fock vectors](../definitions/grh_pi_tensor_2.md), the Fock vector given by the product of the functions $`v_w`$ in their respective coordinate blocks.

Let $`l_w\in\mathbb Z^n`$, $`l'_w\in\mathbb Z^{n'}`$, and $`\Phi_w\in\mathbb C[X_i\mid i\in\iota]`$ for each $`w\in W`$. Let $`T_w`$ be [Fock dual pairs](../definitions/grh_fock_dual_pair.md) for $`s,t,\iota`$, and let $`\pi_w`$ and $`\pi'_w`$ be monoid homomorphisms from $`U_s`$ and $`U_t`$, respectively, to the bounded complex-linear endomorphisms of $`\mathcal F_\eta`$. Assume that, for every $`w`$, $`(\pi_w,\pi'_w)`$ is an [oscillator pair](../definitions/grh_oscillator_pair.md) for $`T_w`$ and $`\Phi_w`$ is [jointly harmonic](../definitions/grh_is_joint_harmonic.md) for $`(T_w,l_w,l'_w)`$. Let $`\Omega`$ be a map from $`A_s\times A_t`$ to the bounded complex-linear endomorphisms of $`H`$. Assume that for every family $`v=(v_w)_{w\in W}`$ in $`\mathcal F_\eta`$, both identities hold for all $`x\in A_s`$ and all $`b\in A_t`$, respectively.

```math
\Omega(x,1)J(v)=J\bigl((\pi_w(x_w)v_w)_w\bigr),\qquad
\Omega(1,b)J(v)=J\bigl((\pi'_w(b_w)v_w)_w\bigr).
```

For a sign function $`r`$, write $`G_r=G(E,r)`$ for the product of its archimedean unitary group and the finite adelic unitary group of the identity form. For an archimedean point $`a`$, write $`\widetilde a=(a,1)`$ in the corresponding $`G_r`$. Using the [discrete-series kernels](../definitions/grh_ds_kernel.md) $`e_\lambda`$ and [polynomial Fock vectors](../definitions/grh_poly_vector.md) $`v_\Phi`$ for the signs $`\eta`$, set

```math
e(x)=\prod_{w\in W}e_{-l_w/2}(x_w),\qquad
e'(b)=\prod_{w\in W}e_{l'_w/2}(b_w),\qquad
p=J\bigl((v_{\Phi_w})_w\bigr).
```

Thus $`e`$ and $`e'`$ are the [type kernels](../definitions/grh_type_kernel.md) $`e_{-l,s}`$ and $`e_{l',t}`$. Then $`p`$ is a [half edge](../definitions/grh_is_half_edge.md) for $`\Omega`$ from $`e`$ to $`e'`$. In detail, $`e`$ is a [cusp kernel](../definitions/grh_is_cusp_kernel.md) of order zero, and for the [Fock pairing](../definitions/grh_real_inner.md), conjugate-linear in its first entry,

```math
\int_{A_s}\langle p,\Omega(x,1)p\rangle_{\mathcal F}\frac{\overline{e(x)}}{e(1)}\,dx\ne0.
```

Moreover, for every polynomial Fock vector $`u`$ for the signs $`\eta_\infty`$ there is an $`\alpha\in C_c(A_t,\mathbb C)`$ with the following property. Let $`V`$, $`S`$, $`D`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,\iota,\eta)`$, $`(E,n,s)`$, $`(E,n',t)`$, and take any $`Y\colon G_s\to\mathbb C`$, $`f\in\mathcal S(V)`$, and [theta kernel](../definitions/grh_theta_kernel.md) $`K\in\mathcal K^{S,D}(\mathcal S(V))`$. Write $`I_f(z)=I_V(z)f`$, where $`I_V`$ is the [integrated Heisenberg action](../definitions/grh_integrated.md), and let $`\omega`$ be the representation in $`K`$. Suppose $`\omega(\widetilde x,\widetilde b)I_{f_0}(z)=I_{f_0}(\Omega(x,b)z)`$ for all $`x\in A_s`$, $`b\in A_t`$, $`z\in H`$, and $`f_0\in\mathcal S(V)`$. Suppose also that $`Y`$ is a [bounded automorphic form of type](../definitions/grh_space_is_form.md) $`e`$ on $`S`$. Put $`F=\Theta_K(I_f(p),Y)`$, the [theta lift](../definitions/grh_space_lift.md). Then for every open subgroup $`K_f`$ of the target finite adelic group, if $`F`$ is right $`K_f`$-invariant, then $`F`$ is a bounded automorphic form of type $`e'`$ on $`D`$. Independently of the invariance condition, for every $`g\in G_t`$,

```math
\Theta_K(I_f(u),Y)(g)=\int_{A_t}\alpha(b)F(g\widetilde b)\,db.
```

Here a form of type $`e`$ is continuous, left invariant under the space's rational subgroup, right invariant under some open subgroup of the finite adelic group, bounded, and fixed by right convolution with $`e`$ whenever $`e`$ is integrable. Right $`K_f`$-invariance means invariance under right translation by every $`(1,k)`$ with $`k\in K_f`$. The lift uses the product of the theta coefficient with $`Y`$, with no conjugation of $`Y`$, integrated against the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_S`$. Archimedean integrals use the project's product Haar measures.

## Proof

Put $`m=|\iota|`$, $`k_w=e_{l_w/2}`$, $`k'_w=e_{l'_w/2}`$, and $`k(x)=\prod_w k_w(x_w)`$. Write $`\pi_w(k_w)`$ for the integrated representation and set $`Q_w=\pi_w(k_w)`$. Put $`a=|n|`$ and $`r_t=|n'|`$. Both ranks are positive, and the bijection $`n\times n'\simeq\iota`$ in $`T_w`$ gives $`m=ar_t`$. At each $`w`$, the row and column [matching conditions](../definitions/grh_is_match_2.md) give injectivity and the required parity for each parameter, and separate entries of opposite signs by at least $`2h`$ for $`h=500(a+r_t)^3`$. Expanding the cube gives $`(a+r_t)^3-a^3\ge 3a^2r_t\ge ar_t`$ and $`(a+r_t)^3-r_t^3\ge 3ar_t^2\ge ar_t`$. Hence $`500a^3+m\le h`$ and $`500r_t^3+m\le h`$. Lowering the row gap to the first threshold gives a [large gap of order](../definitions/grh_has_large_gap.md) $`m`$ for $`l_w`$. Applying the same argument to the swapped pair lowers the column gap to the second threshold for $`l'_w`$. The gap result also applies at order zero, and [negating](grh_has_gap_neg.md) $`l_w`$ preserves the gap. Thus [the cusp-kernel property of type kernels](grh_is_cusp_kernel_type_kernel.md) gives the order-zero cusp-kernel property for $`e`$ and the order-$`m`$ cusp-kernel property for $`e'`$. In particular $`e`$ is integrable and $`e(1)\ne0`$. By [conjugation of the discrete-series kernel at the negated parameter](grh_conj_ds_kernel_neg.md), $`k=\overline e`$. The inverse identity of the local idempotent kernels gives $`k(x^{-1})=e(x)`$.

We use [integration of Fock tensor products over the archimedean unitary group](grh_integral_pi_tensor_eq_integrated_rep.md) on both sides. For either family of local representations, take continuous local weights that are integrable after multiplication by the $`m`$th power of the matrix operator norm. That result says that the product weight times the action on a pure tensor, followed by any bounded linear map to a complex Banach space, is integrable. Its integral is the same bounded linear map applied to the tensor of the locally integrated vectors. Here the tensor-action formulas identify the two actions on pure tensors with $`\Omega(x,1)`$ and $`\Omega(1,b)`$. The oscillator-pair hypotheses show that each local representation is a [unitary representation](../definitions/grh_is_unitary_rep_2.md) for $`\langle\cdot,\cdot\rangle_{\mathcal F}`$ with growth exponent $`m`$. For $`k_w`$ and $`k'_w`$, the required continuity and integrability are the continuity of discrete-series kernels and [their weighted integrability under the large-gap condition](grh_gap_integrable_norm_pow_smul_ds_kernel.md).

Put $`p_w=v_{\Phi_w}`$, so $`p=J((p_w)_w)`$. Apply the source tensor integral formula with the bounded functional $`z\mapsto\langle p,z\rangle_{\mathcal F}`$. By the factorization of the Fock pairing on tensor products, the required matrix coefficient integral is

```math
\frac{1}{e(1)}\prod_{w\in W}\langle p_w,Q_wp_w\rangle_{\mathcal F}.
```

Each factor has strictly positive real part by [the positivity of the integrated oscillator action on a joint harmonic](grh_gap_re_inner_integrated_rep_pos.md), so every factor is nonzero. The denominator is nonzero by the source cusp-kernel property. This proves the second condition of the half edge.

Fix a polynomial vector $`u=v_P`$ for the signs $`\eta_\infty`$. For each exponent $`a\in\mathrm{supp}P`$ on $`W\times\iota`$, let $`a_w(i)=a(w,i)`$ and $`u_{a,w}=v_{X^{a_w}}`$ for the signs $`\eta`$. By [the existence of bump functions realizing the integrated oscillator action](grh_gap_exists_bump_integrated_rep_eq.md), choose a smooth compactly supported function $`\alpha_{a,w}`$ on $`U_t`$ such that, with $`d_{a,w}(b_w)=\alpha_{a,w}(b_w^{-1})`$,

```math
Q_wu_{a,w}=\pi'_w(d_{a,w})Q_wp_w.
```

Let $`d_a(b)=\prod_w d_{a,w}(b_w)`$. This is the [product of inverted bump functions](../definitions/grh_bump_product.md) $`\check\alpha_a`$ for the family $`(\alpha_{a,w})_w`$. Choose

```math
\alpha=\sum_{a\in\mathrm{supp}P}P_a\,d_a,
```

where $`P_a`$ is the coefficient of $`X^a`$ in $`P`$. Each $`d_a`$ is continuous and compactly supported, as is the finite sum. This choice uses only $`P`$ and the local data.

Now fix the global data in the statement and assume the equivariance and source form conditions. For $`z\in H`$ put $`H_z(g)=\Theta_K(I_f(z),Y)(g)`$. Since $`e`$ is a cusp kernel of order zero and $`Y`$ is a form of type $`e`$, $`Y`$ [is a rapid automorphic function](grh_gap_mem_rapid_functions.md). Write $`\theta`$ for the functional in $`K`$. [The theta lift is given by a bounded linear functional](grh_theta_kernel_exists_clm_lift.md) on $`\mathcal S(V)`$, giving a bounded linear functional $`L_g`$ on $`\mathcal S(V)`$ for each $`g\in G_t`$ with $`H_z(g)=L_g(I_f(z))`$. Moreover, by [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) applied to $`K`$ on the complex Banach space $`\mathcal S(V)`$, there exist constants $`C\ge 0`$ and $`A\in\mathbb N`$ such that $`|\theta(\omega(h,g)\varphi)|\le C\,\mathrm{ht}_S(h)^A\mathrm{ht}_D(g)^A\|\varphi\|`$ for all $`h\in G_s`$, $`g\in G_t`$, and $`\varphi\in\mathcal S(V)`$. Because $`Y`$ is rapidly decreasing on $`S`$, the supremum $`M_A=\sup_{h\in G_s}(|Y(h)|\mathrm{ht}_S(h)^A)`$ is finite. Setting $`C_g=C\,\mathrm{ht}_D(g)^A M_A`$ for each $`g\in G_t`$ yields

```math
|\theta(\omega(h,g)\varphi)Y(h)|\le C_g\|\varphi\|
```

for every $`h\in G_s`$ and every $`\varphi\in\mathcal S(V)`$.

For a family $`v=(v_w)_w`$ of local Fock vectors, put $`q(v)=J((Q_wv_w)_w)`$. We claim $`H_{q(v)}=H_{J(v)}`$. The source tensor integral formula with $`L_g\circ I_f`$ gives

```math
H_{q(v)}(g)=\int_{A_s}k(x)H_{\Omega(x,1)J(v)}(g)\,dx.
```

Equivariance and [first-factor equivariance of the theta lift](grh_lift_omega_left.md) identify the integrand, after expanding the lift, with the inner integral in $`h`$ of

```math
k(x)\theta(\omega(h,g)I_f(J(v)))Y(h\widetilde x^{-1}).
```

To justify exchanging the two integrals, use equivariance and the representation law to write the theta coefficient here as $`\theta(\omega(h\widetilde x^{-1},g)I_f(\Omega(x,1)J(v)))`$. The joint integrand is continuous—hence measurable on the second-countable product $`A_s\times G_s`$—by continuity of $`k`$, strong continuity on the pure tensor, and continuity of the theta action and $`Y`$. Applying the uniform bound at $`h\widetilde x^{-1}`$ gives the $`h`$-independent upper bound $`C_g\|k(x)I_f(\Omega(x,1)J(v))\|`$ for its absolute value. Since $`\mathcal S(V)`$ is a vacuum model on the second-countable topological abelian group $`\mathbb A_E^\iota`$, it is a complex Banach space by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md), so the source tensor integral formula with $`I_f`$ gives integrability of $`x\mapsto C_g\|k(x)I_f(\Omega(x,1)J(v))\|`$ on $`A_s`$. Moreover, $`S`$ is a Hermitian space with a chosen adelic point for $`(E,n,s)`$, so its cutoff-weighted quotient measure $`\mu_S`$ has finite total mass by [finite mass of the cutoff-weighted measure, part 5](grh_adelic_cutoff_finite_volume_level.md); in particular $`\mu_S`$ is a finite (hence $`\sigma`$-finite) measure on $`G_s`$. Since $`\mathrm{diag}s`$ is a Hermitian involution, the Cayley-chart Haar measure on each factor $`U_s`$ is $`\sigma`$-finite by [Cayley-chart facts for the compact-dual Haar measure, part 6](grh_compact_dual_haar_measure.md), so the product measure $`dx`$ on $`A_s`$ is also $`\sigma`$-finite. Because the bound depends only on $`x`$ and $`\mu_S(G_s)<\infty`$, it is integrable on $`A_s\times G_s`$ with respect to $`dx\otimes d\mu_S(h)`$; by domination, the joint integrand is integrable on $`A_s\times G_s`$, and Fubini applies. For each $`h`$, inversion preserves the archimedean Haar measure, and the inner integral in $`x`$ becomes

```math
\int_{A_s}k(x)Y(h\widetilde x^{-1})\,dx
=\int_{A_s}e(x)Y(h\widetilde x)\,dx=Y(h).
```

The last equality is the convolution condition in the definition of a form of type $`e`$, since $`e`$ is integrable. These scalar integrals are absolutely convergent because $`Y`$ is bounded. This proves the claim.

Write $`q_0=q((p_w)_w)`$. The claim gives $`F=H_{q_0}`$. For any $`b\in A_t`$, [right translation of the theta lift](grh_lift_mul_right.md) and equivariance give

```math
F(g\widetilde b)=L_g\bigl(I_f(\Omega(1,b)q_0)\bigr).
```

The target tensor integral formula with local weights $`k'_w`$ now gives integrability of $`b\mapsto e'(b)F(g\widetilde b)`$. It evaluates that integral by replacing each $`Q_wp_w`$ in $`q_0`$ by $`\pi'_w(k'_w)Q_wp_w`$. Each replacement leaves the vector fixed, since [the integrated target action fixes the vectors](grh_gap_integrated_rep_fix.md) $`Q_wp_w`$. Its two analytic hypotheses are the weighted integrability of $`k'_w`$ and $`k'_w*k'_w=k'_w`$, supplied by the large-gap idempotent-kernel property and the self-convolution of an idempotent kernel. Hence $`R_\infty(e')F=F`$, where $`R_\infty`$ is the right convolution over the archimedean group.

The lift is left invariant under $`D`$'s rational subgroup, since [theta lifts inherit the left invariance of the kernel](grh_fixes_left_lift.md). It is continuous because [right translation of the theta lift](./grh_lift_mul_right.md) writes $`F(g)`$ as $`L_1(\omega(1,g)I_f(p))`$, with a jointly continuous action and a bounded functional. If $`F`$ is right $`K_f`$-invariant for an open subgroup $`K_f`$ of the target finite adelic group, these facts show that $`F`$ is automorphic for $`D`$. Apply [the criterion that the convolution of an automorphic function by a cusp kernel is a form](grh_gap_is_form_real_conv.md) to the target cusp kernel $`e'`$, this automorphy, and the pointwise convolution integrability just proved. It gives that $`R_\infty(e')F`$ is a form of type $`e'`$, and the convolution identity identifies it with $`F`$.

Finally, apply the target tensor integral formula with weights $`d_{a,w}`$. Their continuity and compact support give the required weighted integrability, since the matrix norm is bounded on each compact support. Using the local bump identities and then the source averaging claim gives

```math
\int_{A_t}d_a(b)F(g\widetilde b)
\,db=L_g\bigl(I_f(J((Q_wu_{a,w})_w))\bigr)
=H_{J((u_{a,w})_w)}(g).
```

Since [the tensor product of polynomial vectors is the polynomial vector of the product of renamed polynomials](grh_pi_tensor_poly_vector.md), the tensor on the right is the polynomial vector of the global monomial $`X^a`$. Indeed, the local monomials occupy disjoint variable blocks and their product has exponent $`a`$. Both the polynomial-vector map and $`z\mapsto H_z(g)`$ are linear. Summing the displayed identities with coefficients $`P_a`$ therefore gives $`H_u(g)=(R_\infty(\alpha)F)(g)`$. The tensor integral formula supplies integrability for each summand, so the finite sum can be taken inside the integral. This proves the convolution identity with the same $`\alpha`$ for every compatible choice of global data, and completes the half-edge proof.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Lift/Edge.lean#L76-L111)

```lean
/-- Let n, n' ≥ 1, (π_w, π'_w) oscillator pairs, Φ_w joint harmonics of parameters l_w, l'_w,
and let Ω act on pure tensors through ⊗π_w and ⊗π'_w. Then the tensor product of the Fock
vectors of the Φ_w is a half edge e_{−l} → e_{l'}. -/
lemma isHalfEdge_of_oscillatorPair {T : _ → _} (hp : ∀ w, OscillatorPair (T w) (π w) (π' w))
    (hΦ : ∀ w, IsJointHarmonic (T w) (l w) (l' w) (Φ w)) (hΩ : ∀ v, (∀ x, Ω (x, 1) (piTensor v)
    = piTensor fun w ↦ π w (x w) (v w)) ∧ ∀ y, Ω (1, y) (piTensor v) = piTensor fun w ↦ π' w (y w)
  (v w)) : IsHalfEdge Ω (typeKernel (-l) s) (typeKernel l' t) (piTensor (polyVector η <| Φ ·)) := by
  have A := integral_piTensor_eq_integratedRep (hp · |>.unitary_rep) _ (by fun_prop)
    (hΦ · |>.hasLargeGap.integrable_norm_pow_smul_dsKernel)
  simp [← hΩ] at A
  choose α e using fun a w ↦ (hp w).exists_bump_integratedRep_eq (hΦ w) (monomial (.curry a w) 1)
  refine (fun h ↦ ⟨h, by simpa [h.apply_one_ne_zero, conj_dsKernel_neg (hΦ _).gap, ↓mul_div,
    mul_comm, integral_div] using (A _ (realInner _)).2.trans_ne (by simp [realInner_piTensor,
    Finset.prod_eq_zero_iff, ne_zero_of_re_pos
    ((hp _).re_inner_integratedRep_pos (hΦ _))]), fun _ ⟨P, o⟩ ↦ o ▸ ⟨∑ a ∈ P.support, P.coeff a •
    bumpProduct (α a), ?_⟩⟩) (isCuspKernel_typeKernel (l := -l) (hΦ · |>.hasLargeGap.neg))
  introv W hy
  obtain ⟨⟨L, hL⟩, ⟨_, _, hC⟩, B, ⟨⟩⟩ := Θ.exists_clm_lift (hy.mem_rapidFunctions h),
    Θ.exists_norm_theta_mul_le (hy.mem_rapidFunctions h), (hΦ · |>.swap.hasLargeGap le_rfl), hy.1
  have M v g : _ = S.lift Θ (V.integrated (piTensor v) f) y g := (hL (V.integrated _ f) g).trans (by
    erw [← (A v (_ ∘L V.integrated.flip f)).2, ← hy.3 h.1.2]
    simp [← W, ← hL, ↓Θ.lift_omega_left hy.1, Space.lift, ← integral_const_mul]
    rw [← integral_inv_eq_self, integral_integral_swap]
    simp [-integral_const_mul, typeKernel, ((hΦ _).hasLargeGap
      le_rfl).isIdempotentKernel_dsKernel.3, ← conj_dsKernel_neg (hΦ _).gap]; ac_rfl
    exact (((A v (V.integrated.flip f)).1.norm.comp_inv.const_mul _).comp_fst _).mono'
      (by fun_prop) (.of_forall fun ⟨x, a⟩ ↦ (hC _ (a * (x, 1)) g).trans' (by simp [← W])))
  have R {k} b (a := by fun_prop) g :=
    integral_piTensor_eq_integratedRep (hp · |>.column_rep.unitary_rep) k a b
    (fun w ↦ integratedRep (π w) (dsKernel (l w)) (Φ w)) (L g ∘L V.integrated.flip f)
  obtain ⟨R₀, Q⟩ := R (B · |>.integrable_norm_pow_smul_dsKernel), fun a ↦
    R (integrable_bump_inv_smul _ <| α a ·)
  simp [(hp _).integratedRep_fix (hΦ _) (B _).integrable_norm_pow_smul_dsKernel
    (B _).isIdempotentKernel_dsKernel.convolution_self, M, ← e, ← hΩ, ← W, ← hL, ← lift_mul_right,
    -Prod.forall] at R₀ Q
  use (funext (R₀ · |>.2) ▸ T.isForm_realConv (isCuspKernel_typeKernel B) ⟨.congr (by fun_prop)
    (one_mul · ▸ ((lift_mul_right Θ 1 _).trans (hL ..)).symm), Θ.fixesLeft_lift, ·, ·⟩ (R₀ · |>.1))
  ext; simp [bumpProduct, Finset.sum_mul, Q, integral_finsetSum, Integrable.const_mul]
  nth_rw 1 [P.as_sum]; simp [hL, piTensor_polyVector, monomial_eq, C_mul', prod_prod_type]
```
