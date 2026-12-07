---
type: lemma
title: "Existence of a normalized adelic theta functional"
status: draft
source:
  kind: note
depends_on: [grh_summable_model_inner, grh_is_dual_family_beta_sq, grh_beta_vec_at_point_eq_one, grh_gap_has_sum_model_inner, grh_weil_model_complete_schwartz_bruhat, grh_is_vacuum_fin_vac]
uses_definitions: [grh_is_theta_functional, grh_is_rat_invariant, grh_model_inner, grh_is_vacuum_heis_op, grh_vec_at_point, grh_vacuum_fn, grh_is_vacuum_vac_elem, grh_quot_mean, grh_weil_data, grh_std_form_2, grh_adelic_heis, grh_vacuum_measure, grh_adelic_sum, grh_heisenberg_is_vacuum]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.exists_isThetaFunctional"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "253-264"
  statement_hash: "c87a46786775"
  proof_hash: "ae320f2cd206"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set and let $`s\colon n\to\mathbb Z^\times`$ be a sign function. Write $`W=\mathbb A_E^n`$ and let $`J_{s,\mathbb A}`$ be the [standard form](../definitions/grh_std_form_2.md), the adelic matrix equal to $`\mathrm{diag}(s)`$ at every infinite place and to the identity at every finite place. For every $`V=(J,x)`$ with $`J\in\mathrm{Mat}_{n\times n}(E)`$ and $`x\in\mathrm{GL}_n(\mathbb A_E)`$ satisfying $`x^*J_{\mathbb A}x=J_{s,\mathbb A}`$, put $`b_\gamma=x_V^{-1}\gamma=x^{-1}\gamma_{\mathbb A}`$, the [adelic coordinates](../definitions/grh_vec_at_point.md) of $`\gamma\in E^n`$, and $`\Lambda=\{b_\gamma:\gamma\in E^n\}`$. Here the subscript $`\mathbb A`$ denotes the diagonal adelic embedding and $`*`$ denotes conjugate transpose.

Use the bicharacter $`\beta`$ of the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, and the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$. Let $`X`$ be the complex normed space of $`\mu_{\mathbb A}`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying

```math
v(z)=\int_W v(y)\beta(y,z)\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y)\qquad(z\in W),
```

with the $`L^1(\mu_{\mathbb A})`$ norm. For $`a\in W`$ let $`\varrho(a)`$ be the [Heisenberg operator](../definitions/grh_is_vacuum_heis_op.md) $`(\varrho(a)v)(z)=\beta(a,z)v(z-a)`$. Then there exists a bounded complex-linear functional $`\theta\colon X\to\mathbb C`$ such that

```math
\theta(\varrho(b)v)=\theta(v)\qquad(b\in\Lambda,\ v\in X)
```

and

```math
\int_{W/\Lambda}|\theta(\varrho(a)\varphi^\circ_{\mathbb A})|^2\,d\bar a=1,
```

where $`d\bar a`$ is Haar probability measure on the compact quotient and $`a`$ is any representative of the coset being integrated.

## Proof

Write $`\langle u,v\rangle_H=\int_W\overline{u(z)}v(z)\,d\mu_{\mathbb A}(z)`$, for $`H=\mathsf H_{\mathbb A,s}`$, for the [bounded sesquilinear form](../definitions/grh_model_inner.md) on $`X`$, conjugate-linear in its first argument. For each $`u\in X`$, define

```math
T_u(v)=\sum_{\gamma\in E^n}\langle u,\varrho(b_\gamma)v\rangle_H\qquad(v\in X).
```

The sum is summable for every $`u,v`$ by the [absolute summability of adelic Heisenberg matrix coefficients over rational vectors](grh_summable_model_inner.md). For fixed $`u`$, the sums over finite subsets of $`E^n`$ are bounded linear functionals on $`X`$. They are pointwise bounded because the scalar family is summable. Indeed, for a fixed $`v`$, choose a finite set $`F_0`$ beyond which all finite sums lie within distance $`1`$ of their limit. The sum over any finite $`F`$ is the difference between the sums over $`F\cup F_0`$ and $`F_0`$, plus the sum over $`F\cap F_0`$. The latter ranges over finitely many values. To check the vacuum hypothesis for completeness, put $`e=\varphi^\circ_{\mathbb A}`$. For the given Weil datum and signs $`s`$, the [adelic orthogonal sum](../definitions/grh_adelic_sum.md) gives an additive homeomorphism $`T`$ under which $`e`$ and $`\beta`$ factor into their archimedean and finite parts. The archimedean factor $`e_\infty`$ is the Gaussian vacuum for the signs $`(w,i)\mapsto s_i`$. The [finite vacuum identity](grh_is_vacuum_fin_vac.md) applies to the same Weil datum and finite index set $`n`$, with $`\widehat{\mathcal O}_E^{\,n}`$ of mass one in the finite coordinates. The scale map $`T`$ is independent of $`s`$, so the [vacuum measure](../definitions/grh_vacuum_measure.md) is the pushforward under $`T`$ of the product of the two factor measures.

For $`x=T(x_\infty,x_f)`$ and $`y=T(y_\infty,y_f)`$, pulling back the integrand below gives the product of the two factor integrands. For each $`j\in\{\infty,f\}`$, the factor integrand has modulus at most $`|e_j(z_j)|`$, since the bicharacter has modulus one and $`|e_j|\le 1`$. Both vacua are integrable, so Fubini and their twisted convolution identities give

```math
\int_W e(z)\beta(z,y)\beta(z+y,x)e(x-(z+y))\,d\mu_{\mathbb A}(z)
= e_\infty(y_\infty)e_\infty(x_\infty)e_f(y_f)e_f(x_f)=e(y)e(x).
```

The product formula for $`e\circ T`$ also gives continuity, integrability, evenness, real values, and $`e(0)=1`$. Thus $`e`$ satisfies all the [vacuum axioms](../definitions/grh_heisenberg_is_vacuum.md). Since $`W=\mathbb A_E^n`$ is a second-countable topological abelian group with its Borel $`\sigma`$-algebra, $`X`$ is complete for its $`L^1(\mu_{\mathbb A})`$ norm by [completeness of the vacuum model, part 1](grh_weil_model_complete_schwartz_bruhat.md). The uniform boundedness principle therefore gives a common operator norm bound for the finite sums. Their pointwise limit $`T_u`$ is therefore bounded and complex-linear.

For $`\delta,\gamma\in E^n`$, the [triviality of the adelic Heisenberg bicharacter on rational vectors](grh_beta_vec_at_point_eq_one.md) gives $`\beta(b_\gamma,b_\delta)=1`$. The projective multiplication law of the Heisenberg operators and additivity of $`\gamma\mapsto b_\gamma`$ therefore give $`\varrho(b_\gamma)\varrho(b_\delta)=\varrho(b_{\gamma+\delta})`$. Reindexing the summable family by the bijection $`\gamma\mapsto\gamma+\delta`$ shows that $`T_u(\varrho(b_\delta)v)=T_u(v)`$. Thus every $`T_u`$ is [invariant under the rational vectors](../definitions/grh_is_rat_invariant.md) of $`V`$.

For any bounded linear functional $`L`$ invariant under the rational vectors of $`V`$, let $`c_L=\int_{W/\Lambda}|L(\varrho(\tilde q)\varphi^\circ_{\mathbb A})|^2\,dq`$ be the [Haar mean over chosen coset representatives](../definitions/grh_quot_mean.md) $`\tilde q`$. This is a finite nonnegative real number. In fact, for $`b\in\Lambda`$, the projective multiplication law and invariance of $`L`$ give $`L(\varrho(a+b)\varphi^\circ_{\mathbb A})=\beta(b,a)^{-1}L(\varrho(a)\varphi^\circ_{\mathbb A})`$. Since $`|\beta(b,a)|=1`$, the squared modulus is constant on cosets. Strong continuity of $`\varrho`$ and continuity of $`L`$ make it continuous on the quotient. Compactness of $`W/\Lambda`$ then gives integrability against Haar probability measure. Applying the [summation formula for products of invariant functionals](grh_gap_has_sum_model_inner.md), with both functionals equal to $`L`$ and both model vectors equal to $`v`$, and taking the sum, gives

```math
|L(v)|^2=c_L\sum_{\gamma\in E^n}\langle v,\varrho(b_\gamma)v\rangle_H\qquad(v\in X).
```

Thus $`c_L=0`$ forces $`L=0`$. If $`L`$ is nonzero, then $`c_L>0`$ and $`c_L^{-1/2}L`$ is invariant under the rational vectors with mean of its squared modulus over $`W/\Lambda`$ equal to $`1`$.

It remains to exhibit a nonzero $`T_u`$. For each $`a\in W`$, put $`u_a=\varrho(-a)\varphi^\circ_{\mathbb A}`$ and set $`d_\gamma=\langle \varphi^\circ_{\mathbb A},\varrho(b_\gamma)\varphi^\circ_{\mathbb A}\rangle_H`$. The reproducing identities for point evaluation by Heisenberg translates of the vacuum and for the vacuum itself give, for $`b=b_\gamma`$,

```math
\langle u_a,\varrho(b)u_a\rangle_H=(\varrho(b)\varrho(-a)\varphi^\circ_{\mathbb A})(-a),\qquad d_\gamma=(\varrho(b)\varphi^\circ_{\mathbb A})(0)=\varphi^\circ_{\mathbb A}(-b).
```

By the operator formula, $`(\varrho(b)\varrho(-a)\varphi^\circ_{\mathbb A})(-a)=\beta(b,-a)\beta(-a,-a-b)\varphi^\circ_{\mathbb A}(-b)`$. The bicharacter identities and $`\beta(a,a)=1`$ give $`\beta(b,-a)=\beta(a,b)`$ and $`\beta(-a,-a-b)=\beta(a,b)`$. Consequently

```math
T_{u_a}(u_a)=\sum_{\gamma\in E^n}\beta(a,b_\gamma)^2d_\gamma.
```

By the [dual family property of the squared adelic Heisenberg pairing](grh_is_dual_family_beta_sq.md), the characters $`a\mapsto\beta(a,b_\gamma)^2`$ form the dual family indexed by $`E^n`$ on $`W/\Lambda`$. The coefficient family $`(d_\gamma)`$ is summable by the absolute summability of the matrix coefficients. Apply the formula expressing the mean over $`W/\Lambda`$ of a dual-family series through its coefficients, with the identity map on $`E^n`$ and the zero-index set $`\{0\}`$. It gives

```math
\int_{W/\Lambda}T_{u_{\tilde q}}(u_{\tilde q})\,dq=d_0=\varphi^\circ_{\mathbb A}(0)=1,
```

where the last equality is the vacuum normalization. Hence some $`a`$ satisfies $`T_{u_a}(u_a)\ne0`$. Taking $`L=T_{u_a}`$ for such an $`a`$ and applying the normalization above yields the required $`\theta`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L253-L264)

```lean
/-- Every space V has a theta functional: a bounded functional θ on 𝒮(V), invariant under the
rational Heisenberg operators, with |θ(ϱ(x)vac)|² of mean 1 over 𝔸^n modulo the rational
points.

Known result: Adelic Weil representation of a unitary group and the invariant theta functional. -/
lemma exists_isThetaFunctional : ∃ θ, V.IsThetaFunctional θ := by
  by_contra! n
  have k ℓ (hℓ : V.IsRatInvariant ℓ) u : ℓ u = 0 := (CStarAlgebra.nonneg_iff_eq_mul_star_self.1
    (integral_nonneg fun _ ↦ mul_star_self_nonneg _)).elim fun s e ↦
    have := And.intro (hℓ.hasSum_modelInner hℓ e u u).tsum_eq (n (s⁻¹ • ℓ))
    by by_cases s = 0 <;> simp_all [IsThetaFunctional, IsRatInvariant, mul_mul_mul_comm]
  let ℓ u := continuousLinearMapOfTendsto (∑ γ ∈ ·, modelInner u ∘L heisOp (V.vecAtPoint γ))
    (by simpa [tendsto_pi_nhds] using! (summable_modelInner u · |>.hasSum))
  simpa [vacuumFn] using (isDualFamily_beta_sq.tsum_coeff_eq_quotMean id (S := {0}) (by simp)
    (summable_modelInner vacElem vacElem)).trans congr(quotMean _ fun a ↦ $((tsum_congr
    (by simp [field])).trans (k (ℓ (heisOp (-a) vacElem)) (fun _ ⟨γ, h⟩ f ↦ .trans (tsum_congr (by
    simp [beta_vecAtPoint_eq_one, ← h])) ((Equiv.addRight γ).tsum_eq _)) (heisOp (-a) vacElem))))
```
