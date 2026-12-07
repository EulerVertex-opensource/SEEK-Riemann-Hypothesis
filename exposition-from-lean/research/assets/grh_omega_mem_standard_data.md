---
type: lemma
title: "Preservation of standard data by the Weil action of elements integral above p"
status: draft
source:
  kind: note
depends_on: [grh_omega_vac_elem_sum, grh_norm_fin_multiplier_eq_one, grh_fin_multiplier_inv, grh_fin_heis_op_mem_standard_data, grh_of_integral, grh_space_omega_u3f1, grh_mul_vec_fin_vec]
uses_definitions: [grh_space_2, grh_standard_data, grh_space_omega, grh_integral_after, grh_int_vacuum, grh_parameters_2, grh_fin_heis_op, grh_vacuum_scale, grh_std_lattice_2, grh_fin_multiplier, grh_fin_vec_2, grh_semichar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Parameters.omega_mem_standardData"
  module: "New.Curve.ConjugatesOfJets"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/ConjugatesOfJets.lean"
  lines: "40-50"
  statement_hash: "b01f6146ea9e"
  proof_hash: "241ff23d8e57"
---

## Statement

Let $`P=(N_0,d)`$ be a [parameter record](../definitions/grh_parameters_2.md) with $`N_0,d\in\mathbb N`$, $`18480\mid N_0`$, $`d`$ prime, $`N_0\mid 2(d+1)`$, and $`N_0\nmid d+1`$. Put $`K=\mathbb Q(i\sqrt d)`$. For $`s\in\mathbb N`$, let $`E`$ be the cyclotomic extension of $`K`$ obtained by adjoining a primitive $`N_1(s)`$-th root of unity, with the CM type and Weil data attached to $`P,s`$. Let $`n`$ be a finite index set, let $`\varepsilon:n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) for $`(E,n,\varepsilon)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`t`$ whose transformed Gram matrix $`t^*Jt`$ is $`\mathrm{diag}(\varepsilon)`$ at each infinite place and the identity at the finite places, with $`J`$ embedded in the adeles.

Let $`p\in\mathbb N`$ be prime and fix a $`p`$-adic place $`\iota_p:\mathbb C\to\mathbb C_p`$. Write $`\mathcal O_{\iota_p}=\{a\in\mathbb C:|\iota_p(a)|_p\le 1\}`$ for its valuation subring. For $`\delta\in\mathcal O_K`$, let $`\mathcal X_\delta=\mathcal X_{\delta,S_p}`$ be the [additive subgroup](../definitions/grh_integral_after.md) of $`\mathbb A_{E,f}^n`$ consisting of vectors $`x`$ such that $`\delta x_i`$ has integral component at every finite place $`w\mid p`$, for every $`i\in n`$. Here $`\delta`$ acts via $`K\to E\to\mathbb A_{E,f}`$. Write $`\varrho_f(x)`$ for the [finite Heisenberg operator](../definitions/grh_fin_heis_op.md) and $`\theta^{\mathrm{vac}}_V=c_{\mathrm{vac}}^{|n|}\varphi^\circ_V`$ for the [scaled vacuum](../definitions/grh_int_vacuum.md), with $`c_{\mathrm{vac}}`$ the [vacuum scaling factor](../definitions/grh_vacuum_scale.md) and $`\varphi^\circ_V`$ the vacuum vector. The [standard data](../definitions/grh_standard_data.md) are the $`\mathcal O_{\iota_p}`$-submodule

```math
\mathcal S^{\mathrm{std}}_\delta(V)=\mathrm{span}_{\mathcal O_{\iota_p}}\{\varrho_f(x)\theta^{\mathrm{vac}}_V:x\in \mathcal X_\delta\}\subseteq\mathcal S(V).
```

For every $`\delta\in\mathcal O_K`$, $`f\in\mathcal S(V)`$, and $`g\in G_f(E,n)=\{g\in\mathrm{GL}_n(\mathbb A_{E,f}):g^*g=1\}`$, assume that $`g_w\in\mathrm{GL}_n(\mathcal O_{E_w})`$ for every $`w\mid p`$, that is, $`g`$ lies in the subgroup $`K_p`$ integral above $`p`$, and that $`f\in \mathcal S^{\mathrm{std}}_\delta(V)`$. Then $`\omega_V(1,g)f\in \mathcal S^{\mathrm{std}}_\delta(V)`$, where $`\omega_V`$ is the [adelic Weil representation](../definitions/grh_space_omega.md). Here $`1`$ is the identity in the archimedean factor of the adelic unitary group.

## Proof

For $`x\in \mathcal X_\delta`$ and $`w\mid p`$, let $`x_w`$ denote the component vector at $`w`$ and $`\delta_w`$ the image of $`\delta`$ in $`E_w`$. Evaluation at $`w`$ is a ring homomorphism, so it commutes with the finite sums and products in matrix-vector multiplication. Since scalar multiplication by $`\delta_w`$ commutes with $`g_w`$, we have

```math
(\delta gx)_w=g_w(\delta_w x_w)\in\mathcal O_{E_w}^{\,n}.
```

The inclusion follows from $`\delta_w x_w\in\mathcal O_{E_w}^{\,n}`$ and $`g_w\in\mathrm{GL}_n(\mathcal O_{E_w})`$, by the forward direction of the fact that subring-valued vectors are preserved by invertible matrices over the subring. Thus $`g\mathcal X_\delta\subseteq \mathcal X_\delta`$.

Put $`L=\widehat{\mathcal O}_E^{\,n}`$, the [standard lattice](../definitions/grh_std_lattice_2.md) of vectors integral at every finite place, and set $`Q=L/(L\cap g^{-1}L)`$. For each $`q\in Q`$, use the representative $`r_q\in L`$ chosen in the [finite coset expansion of the Weil action on the vacuum](grh_omega_vac_elem_sum.md). That formula, together with complex linearity and the definition of $`\theta^{\mathrm{vac}}_V`$, gives

```math
\omega_V(1,g)\theta^{\mathrm{vac}}_V
=\frac{a}{|a|^2}\sum_{q\in Q}^{\!\mathrm f} \varrho_f(g r_q)\theta^{\mathrm{vac}}_V,
\qquad a=\Delta_f(g),
```

where $`\Delta_f`$ is the [finite multiplier](../definitions/grh_fin_multiplier.md). Here $`|a|`$ is the usual complex modulus and $`\sum^{\mathrm f}`$ is the finite-support sum: it sums over the support when that support is finite and gives zero when the support is infinite. Since [the standard lattice is integral after scaling](grh_of_integral.md), each $`r_q`$ lies in $`\mathcal X_\delta`$. The preservation just proved then gives $`gr_q\in \mathcal X_\delta`$, so every summand lies in $`\mathcal S^{\mathrm{std}}_\delta(V)`$. The sum belongs to $`\mathcal S^{\mathrm{std}}_\delta(V)`$ by closure under finite sums and by $`0\in \mathcal S^{\mathrm{std}}_\delta(V)`$ in the infinite-support case.

Since [the finite multiplier has](grh_norm_fin_multiplier_eq_one.md) $`p`$-adic absolute value $`1`$ on elements integral above $`p`$, $`|\iota_p(a)|_p=1`$, hence $`a\ne 0`$. Cancelling $`a`$ in $`a/|a|^2=a/(a\overline a)`$ gives $`a/|a|^2=1/\overline a`$. Since [inversion conjugates the finite multiplier](grh_fin_multiplier_inv.md), $`\overline a=\Delta_f(g^{-1})`$. The local integrality condition holds for $`g^{-1}`$ because each $`\mathrm{GL}_n(\mathcal O_{E_w})`$ is a group. Applying the same norm statement to $`g^{-1}`$ gives $`|\iota_p(\Delta_f(g^{-1}))|_p=1`$. Since $`a/|a|^2=1/\Delta_f(g^{-1})`$, its $`p`$-adic absolute value is $`|\iota_p(\Delta_f(g^{-1}))|_p^{-1}=1`$. The coefficient of the sum belongs to $`\mathcal O_{\iota_p}`$, and it follows that $`\omega_V(1,g)\theta^{\mathrm{vac}}_V\in \mathcal S^{\mathrm{std}}_\delta(V)`$.

Fix $`x\in\mathcal X_\delta`$. By definition, $`\varrho_f(x)=\mathrm{sc}(x)\varrho_V(\lambda_f(x))`$, where $`\varrho_V`$ is the adelic Heisenberg operator and the [embedded vector](../definitions/grh_fin_vec_2.md) is $`\lambda_f(x)=(0,\alpha x)`$ for the finite idele $`\alpha`$ of the Weil datum. Since $`(1,g)`$ is adelic unitary, apply [adelic Heisenberg intertwining](grh_space_omega_u3f1.md) to $`(1,g)`$, $`\lambda_f(x)`$ and $`\theta^{\mathrm{vac}}_V`$. The transformed vector is $`(1,g)\lambda_f(x)=(0,g(\alpha x))=(0,\alpha gx)=\lambda_f(gx)`$ by [matrix multiplication on embedded finite vectors](grh_mul_vec_fin_vec.md), since the scalar $`\alpha`$ commutes with the entries of $`g`$. The [semicharacter](../definitions/grh_semichar.md) depends on $`x`$ only through $`x^*x`$, and $`(gx)^*(gx)=x^*g^*gx=x^*x`$ since $`g^*g=I`$. Thus $`\mathrm{sc}(gx)=\mathrm{sc}(x)`$. Pulling this scalar through the complex-linear operator $`\omega_V(1,g)`$ in the intertwining identity gives

```math
\omega_V(1,g)(\varrho_f(x)\theta^{\mathrm{vac}}_V)=\varrho_f(gx)(\omega_V(1,g)\theta^{\mathrm{vac}}_V).
```

The right-hand side belongs to $`\mathcal S^{\mathrm{std}}_\delta(V)`$ by the [stability of standard data under finite Heisenberg operators](grh_fin_heis_op_mem_standard_data.md), since $`gx\in \mathcal X_\delta`$ and the transformed scaled vacuum belongs to $`\mathcal S^{\mathrm{std}}_\delta(V)`$. Thus $`\omega_V(1,g)`$ sends every generator of $`\mathcal S^{\mathrm{std}}_\delta(V)`$ into $`\mathcal S^{\mathrm{std}}_\delta(V)`$. This operator is complex-linear, so it is also $`\mathcal O_{\iota_p}`$-linear by restriction of scalars. It therefore carries every finite $`\mathcal O_{\iota_p}`$-linear combination of the generators into $`\mathcal S^{\mathrm{std}}_\delta(V)`$, which proves the claim for $`f`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/ConjugatesOfJets.lean#L40-L50)

```lean
/-- If the finite adelic unitary element g is integral above p, then ω(1, g) maps the standard
data `Parameters.standardData` of V, for ι: ℂ → ℂ_p and δ, into itself. -/
lemma omega_mem_standardData {ε} {V : Space (E P s) n ε} {p : ℕ} [q : Fact p.Prime] [PadicPlace p]
  {δ f g} (hg : g ∈ integralAbove n p) (hf : f ∈ standardData V δ) : V.ω (1,
  g) f ∈ standardData V δ := have m {x} (h : x ∈ integralAfter ..) :
    g.1.1 *ᵥ x ∈ integralAfter .. := fun i w e ↦ by simpa [Finset.mul_sum,
    mulVec, dotProduct, mul_left_comm] using! (mulVec_mem_intVectors_iff (hg w e)).2 (h · w e) i
  span_induction (by simp [intVacuum, omega_vacElem_sum,
    smul_comm (_ ^ _)]; exact fun _ h ↦ smul_mem _ (⟨_, show ‖_‖ ≤ 1 by simp_all
    [norm_finMultiplier_eq_one, ← Complex.mul_conj', ← finMultiplier_inv]⟩ : embValRing) (by
    simpa only [← map_smul, smul_finsum] using! finHeisOp_mem_standardData (m h) (finsum_induction _
      (by simp) (by bound) fun q ↦ subset_span ⟨_, m (integralAfter.of_integral q.out.2), rfl⟩)))
    (by simp) (by aesop) (by aesop) hf
```
