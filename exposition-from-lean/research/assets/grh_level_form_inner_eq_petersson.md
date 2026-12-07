---
type: lemma
title: "The level-form inner product as a normalized Petersson product"
status: draft
source:
  kind: note
depends_on: [grh_integral_mul_eq_class_integral, grh_is_form_of_alg_form, grh_star_of_alg_form, grh_gram_form_apply, grh_level_of_le_kf, grh_weyl_norm_sq_weyl_eval_perm_array]
uses_definitions: [lib_unitary_group_hermitian_adelic, grh_space_2, grh_space_is_std, grh_is_hc_param_2, grh_level_places, grh_level_form, grh_level_of_2, grh_weyl_index, grh_space_petersson, grh_of_alg_form, grh_conj_weyl_rep, grh_highest_vector, grh_space_quot_measure, grh_std_level_index, grh_class_integral, grh_inner_at, grh_smooth_pairing, grh_to_smooth_form, grh_kf]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "LevelPlaces.LevelForm.inner_eq_petersson"
  module: "New.Exchange.AlgebraicPartDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Exchange/AlgebraicPartDefs.lean"
  lines: "76-82"
  statement_hash: "262f89423ed4"
  proof_hash: "369a491e2c58"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, and let $`n`$ be a finite matrix index set of cardinality $`N`$. Write $`V_E^\infty`$ for the set of infinite places. For $`s\colon n\to\mathbb Z^\times`$, let $`V=(J,x)`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md): a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at each infinite place and the identity at the finite adeles. Assume $`V`$ is [standard](../definitions/grh_space_is_std.md), meaning that $`s(i)=1`$ for every $`i\in n`$ and $`x=1`$.

Let $`\kappa\colon V_E^\infty\to(\mathbb N\to\mathbb N)`$, $`e\colon V_E^\infty\to\mathbb Z`$, and $`l\colon V_E^\infty\to(n\to\mathbb Z)`$. Assume that $`l`$ is [twice the Harish–Chandra parameter](../definitions/grh_is_hc_param_2.md) of $`(\kappa,e)`$. Explicitly, for each $`w\in V_E^\infty`$ the function $`l_w`$ is injective, and for every $`a\in n`$ there exists $`p\in\mathbb N`$ with $`p< N`$ such that

```math
l_w(a)=2\left(e_w+\sum_{p< h< N}\kappa_w(h)\right)+N-1-2p,
```

where the arithmetic outside the sum is in $`\mathbb Z`$.

Let $`\mathsf P`$ be any [level-places datum](../definitions/grh_level_places.md), with finite chosen-place and twist-place index sets. Write $`(w_i)_{i\in I}`$ for the combined family on their disjoint union. This family is injective and satisfies $`\overline{w_i}\ne w_j`$ for every $`i,j\in I`$, where the bar denotes CM conjugation. Let $`k_{w_i}`$ be the residue field of the completion at $`w_i`$, take any subgroup $`H\leq\prod_{i\in I}\mathrm{GL}_n(k_{w_i})`$, and take any multiplicative character $`\chi\colon H\to\mathbb C`$. Set $`G_f=\mathrm U(I_n)(\mathbb A_{E,f})`$, let $`K_0`$ [↗](../library/platonov_algebraic_groups/definitions/lib_unitary_group_hermitian_adelic.md) be its standard lattice stabilizer, and let $`K_H\leq K_0`$ be the [congruence level subgroup](../definitions/grh_level_of_2.md) whose family of reductions lies in $`H`$. Write $`r\colon K_H\to H`$ for its reduction map. Take any two algebraic forms $`\phi,\phi'`$ of weight $`(\kappa,e)`$ on the standard space $`I_n`$ in the space $`\mathcal A_{\kappa,e}`$ [↗](../definitions/grh_level_form.md) of level forms for $`(\mathsf P,H,\chi)`$. Thus right translation by each $`k\in K_H`$ acts on each form by the scalar $`\chi(r(k))`$.

Write $`\mathcal W=I_{n,\kappa}`$ for the finite [set of families of chosen standard fillings](../definitions/grh_weyl_index.md), one at each infinite place, with row set $`n`$, heights less than $`N`$, and multiplicities prescribed by $`\kappa`$. Let $`\rho=\overline\rho_{\kappa,e}`$, the [complex-conjugate Weyl representation](../definitions/grh_conj_weyl_rep.md), act on $`\mathbb C^{\mathcal W}`$, let $`B`$ be the Weyl Gram form, conjugate-linear in its first argument, and let $`v^+=v^+_{\kappa,l}`$ be the [highest weight coordinate vector](../definitions/grh_highest_vector.md). For a form $`\psi`$, its [highest-vector coefficient](../definitions/grh_of_alg_form.md) on $`G_\infty\times G_f`$ is $`F_\psi(u,g)=B(v^+,\rho(u^{-1})\psi(g))`$. Then the canonical complex inner product $`\langle\phi,\phi'\rangle_{\mathrm{id}}`$ on $`\mathcal A_{\kappa,e}`$ satisfies

```math
\langle\phi,\phi'\rangle_{\mathrm{id}}=[K_0:K_H]\,|\mathcal W|\,\langle F_\phi,F_{\phi'}\rangle,
\qquad \langle F,F'\rangle=\int_{G_\infty\times G_f}\overline{F(y)}F'(y)\,d\mu_V(y),
```

where $`\langle F,F'\rangle`$ is the [Petersson product](../definitions/grh_space_petersson.md) and $`\mu_V`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md). The index $`[K_0:K_H]`$ is a natural number, taken to be zero at infinite index. Both natural-number factors are viewed in $`\mathbb C`$. The integral is taken to be zero for a nonintegrable integrand.

## Proof

Put $`d=|\mathcal W|`$, $`m=[K_0:K_H]`$, and let $`\Gamma_{I_n,f}`$ be the image of $`\mathrm U(I_n)(E)`$ in $`G_f`$. When forming the coefficients $`F_\phi`$ and $`F_{\phi'}`$, forget the level condition on either form. Define the complex-linear functional $`L_g`$ on $`\mathbb C^{\mathcal W}`$ by $`L_g(v)=B(\phi(g),v)`$, and set $`b(g)=L_g(\phi'(g))`$.

By [the adelic form attached to an algebraic form](grh_is_form_of_alg_form.md) and the Harish–Chandra parameter hypothesis, $`F_\phi`$ is a form on $`V`$. Its pointwise conjugate is also a form, hence is automorphic. The standardness equation $`s=1`$ permits [complex conjugation of an algebraic-form coefficient in the definite case](grh_star_of_alg_form.md), which gives, for every $`u\in G_\infty`$ and $`g\in G_f`$,

```math
\overline{F_\phi(u,g)}=B(\phi(g),\rho(u)v^+)=L_g(\rho(u)v^+).
```

These are the automorphy and coefficient hypotheses of the [integral of an automorphic function against an algebraic form](grh_integral_mul_eq_class_integral.md), with $`\Phi=\overline{F_\phi}`$ and underlying algebraic form $`\phi'`$. Use $`K=K_0`$, which is a level subgroup. By the definition of the Petersson product and that integral identity,

```math
\langle F_\phi,F_{\phi'}\rangle
=\bigl(d\,[K_0:K_0\cap K_0]\bigr)^{-1}\int_{\Gamma_{I_n,f}\backslash G_f}b\,dg_{K_0}
=d^{-1}\int_{\Gamma_{I_n,f}\backslash G_f}b\,dg_{K_0}.
```

Here the [standard level index](../definitions/grh_std_level_index.md) is relative to $`K_0`$, so $`[K_0:K_0\cap K_0]=1`$, and the integral is the [class integral](../definitions/grh_class_integral.md) normalized at $`K_0`$.

For the algebraic inner product, the inner product on $`\mathcal A_{\kappa,e}`$ is the [index-normalized twisted Weyl pairing](../definitions/grh_inner_at.md) $`\langle\phi,\phi'\rangle_\sigma`$ at the identity automorphism $`\sigma=\mathrm{id}`$ of $`\mathbb C`$. At that automorphism the conjugation used in the pairing is ordinary complex conjugation. By [evaluation of the complex Weyl Gram form](grh_gram_form_apply.md), its coordinate pairing at $`g`$ is $`\overline{\phi(g)}^{\mathsf T}G_\kappa\phi'(g)=b(g)`$, where $`G_\kappa`$ is the integer Weyl Gram matrix viewed over $`\mathbb C`$. In this specialization, the [pairing of algebraic forms](../definitions/grh_smooth_pairing.md) $`\langle\cdot,\cdot\rangle_B`$ in $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ computes $`\int_{\Gamma_{I_n,f}\backslash G_f}b\,dg_{K_0}`$, by unfolding the definitions. The two [inclusions into smooth forms](../definitions/grh_to_smooth_form.md) retain the underlying functions. The scalar in $`\langle\cdot,\cdot\rangle_{\mathrm{id}}`$ is $`[K_0:K_H\cap K_0]=[K_0:K_H]`$ because $`K_H\leq K_0`$ by [containment of the level subgroup](grh_level_of_le_kf.md) in $`K_0`$. Consequently

```math
\langle\phi,\phi'\rangle_{\mathrm{id}}=m\int_{\Gamma_{I_n,f}\backslash G_f}b\,dg_{K_0}.
```

At each infinite place, use the fixed bijection from the finite row set $`n`$ to $`\{j\in\mathbb N:j< N\}`$. For this family of bijections and the given weight $`\kappa`$, the [Weyl evaluation vector at the resulting permutation array has squared Gram norm one](grh_weyl_norm_sq_weyl_eval_perm_array.md). If $`\mathcal W`$ were empty, the dot product defining this squared norm would be an empty sum and hence zero. Thus $`d>0`$ and its image in $`\mathbb C`$ is nonzero. Multiplying the Petersson identity by $`md`$ cancels $`d^{-1}`$ and gives the claimed equality. This cancellation requires only $`d\ne0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Exchange/AlgebraicPartDefs.lean#L76-L82)

```lean
/-- On a standard space V, with l the parameter of the weight (κ,e), the class sum inner product
of two algebraic forms is the index of the level in K₀, times the cardinality of `WeylIndex` n
κ, times the Petersson product of the associated functions. -/
lemma LevelPlaces.LevelForm.inner_eq_petersson {s} (V : Space E n s) {κ e l} [i : V.IsStd] (h :
  IsHCParam κ e l) {S : LevelPlaces E} {H χ}
  (φ φ' : S.LevelForm H χ κ e) : inner ℂ φ φ' = (levelOf _ H).relIndex (Kf E n) * Fintype.card
  (WeylIndex n κ) * V.petersson (ofAlgForm l s φ.1) (ofAlgForm l s φ'.1) := by
  erw [petersson,
    integral_mul_eq_classIntegral h (Kf ..) (isForm_ofAlgForm h _).conj.1 _ (star_ofAlgForm i.1)]
  simp [mul_assoc, -Fintype.card_pi, gramForm_apply, ← toLinearMap₂'_apply']; rfl'
```
