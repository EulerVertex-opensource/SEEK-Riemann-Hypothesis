---
type: lemma
title: "Finite adelic translation of the entire theta function"
status: draft
source:
  kind: note
depends_on: [grh_apply_vec_at_point_add, grh_heis_rep_right_rho, grh_u3f1_apply, grh_vec_at_point_eq_adelic_sum, grh_adelic_sum_real_eq_real_vec]
uses_definitions: [grh_entire_theta, grh_space_u3f1, grh_fin_vec_2, grh_real_image, grh_orthogonal_sum, grh_real_heis, grh_weil_data, grh_space_2, grh_real_vec_2, grh_raw_theta, grh_theta_shift, grh_adelic_sum, grh_vec_at_point, grh_real_signs]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "entireTheta_translate_finiteImage"
  module: "Lib.Weil.Construction.FockThetaFunctions"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/FockThetaFunctions.lean"
  lines: "43-48"
  statement_hash: "ebe1025cf455"
  proof_hash: "7e407b43a0c3"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding $`\Phi_w`$ at each infinite place $`w`$ and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Write $`j\in E`$ and $`\alpha\in\mathbb A_{E,f}^\times`$ for the corresponding entries of the Weil datum. Let $`n`$ be a finite index set, let $`\varepsilon\colon n\to\mathbb Z^\times`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](../definitions/grh_space_2.md) of type $`(E,n,\varepsilon)`$ that is standard, meaning that $`\varepsilon_i=1`$ for every $`i`$ and the adelic point of $`V`$ is the identity.

Fix $`\gamma\in E^n`$ and set $`I=V_E^\infty\times n`$ and $`X=\mathbb C^I`$. Let $`r=c_\infty(\gamma)\in X`$ be the [archimedean image](../definitions/grh_real_image.md) of $`\gamma`$, so $`r_{w,i}=\sqrt{2\pi\mathrm{Im}\Phi_w(j)}\,\Phi_w(\gamma_i)`$. Let $`q=c_f(\gamma)\in\mathbb A_{E,f}^n`$ be the finite adelic image, so $`q_i=\alpha^{-1}\gamma_i`$, where $`\gamma_i`$ is embedded diagonally in the finite adeles. Let $`t=\lambda_f(q)`$ be its image under the [finite-place vector embedding](../definitions/grh_fin_vec_2.md), so $`t`$ has zero archimedean part and finite coordinates $`\alpha q_i`$. Write $`\langle l,z\rangle=\sum_{p\in I}\overline{l_p}z_p`$.

Let $`B\colon X\times X\to\mathbb C`$ be a continuous form, real-linear in its first argument and complex-linear in its second, and assume that $`B(l,z)=\langle l,z\rangle`$ for all $`l,z\in X`$. For $`f\in\mathcal S(V)`$, let $`\theta^{\mathrm{ent}}_f(y)=f(\lambda_\infty(y))/\varphi^\circ_\infty(y)`$ be the [entire theta function](../definitions/grh_entire_theta.md), where $`\lambda_\infty`$ is the [archimedean scaling map](../definitions/grh_real_vec_2.md), $`\varphi^\circ_\infty`$ is the Gaussian vacuum, and $`f`$ is evaluated in the theta realization $`f(a)=\theta^{\mathrm{raw}}_V(\varrho_V(a)f)`$ with the [raw theta functional](../definitions/grh_raw_theta.md) $`\theta^{\mathrm{raw}}_V`$. Then for every $`f\in\mathcal S(V)`$ the following equality holds as functions on $`X`$, where $`\mathrm{sh}^B_{-r}`$ is the [twisted translation](../definitions/grh_theta_shift.md) by $`-r`$:

```math
\theta^{\mathrm{ent}}_{\varrho_V(t)f}=\mathrm{sh}^B_{-r}\,\theta^{\mathrm{ent}}_f.
```

Equivalently, for every $`y\in X`$,

```math
\theta^{\mathrm{ent}}_{\varrho_V(t)f}(y)=\exp\!\left(\langle r,y\rangle-\frac{\langle r,r\rangle}{2}\right)\theta^{\mathrm{ent}}_f(y-r).
```

## Proof

Let $`\Sigma_\varepsilon`$ be the additive isomorphism of the [orthogonal sum decomposition of the adelic Heisenberg datum](../definitions/grh_adelic_sum.md) for $`E`$ and $`\varepsilon`$. Write $`\beta`$ for the adelic Heisenberg bicharacter and $`\beta_\infty,\beta_f`$ for its archimedean and finite factors. Since $`\Sigma_\varepsilon`$ is an orthogonal sum, the value of $`\beta`$ on two images under $`\Sigma_\varepsilon`$ is the product of the corresponding values of $`\beta_\infty`$ and $`\beta_f`$. Put $`a(u)=\lambda_\infty(u)=\Sigma_\varepsilon(u,0)`$, by the [archimedean restriction of the orthogonal-sum isomorphism](grh_adelic_sum_real_eq_real_vec.md). The definition of $`\Sigma_\varepsilon`$ gives $`t=\Sigma_\varepsilon(0,q)`$ because the finite component of the scaling idele is $`\alpha`$. By the [reconstruction of the adelic vector at a standard point](grh_vec_at_point_eq_adelic_sum.md), the vector $`d=x_V^{-1}\gamma`$ of [adelic coordinates](../definitions/grh_vec_at_point.md) of $`\gamma`$ is $`\Sigma_\varepsilon(r,q)`$. Additivity now gives $`d+a(y-r)=a(y)+t`$ for every $`y\in X`$.

Fix $`f\in\mathcal S(V)`$ and $`y\in X`$. Both factors in $`\beta(a(y),t)=\beta_\infty(y,0)\beta_f(0,q)`$ equal $`1`$, since a Heisenberg bicharacter is $`1`$ when one argument is zero. Thus the [pointwise formula for the Heisenberg action in the theta realization](grh_u3f1_apply.md), in the same realization as $`\theta^{\mathrm{ent}}`$, gives $`(\varrho_V(t)f)(a(y))=f(a(y)+t)`$. On the other hand, the [quasi-periodicity of theta functions under rational translations](grh_apply_vec_at_point_add.md) gives

```math
f(a(y-r))=\beta(d,a(y-r))f(a(y)+t).
```

Factoring $`\beta(d,a(y-r))`$ through $`\Sigma_\varepsilon`$ gives $`\beta_\infty(r,y-r)\beta_f(q,0)=\beta_\infty(r,y-r)`$. All archimedean signs $`s_\infty`$ are $`1`$ by standardness and the definition of the [sign function](../definitions/grh_real_signs.md) $`s_\infty`$. Consequently the defining formula of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{s_\infty}`$ gives

```math
\beta_\infty(r,y-r)=\exp\!\left(\frac{\langle y-r,r\rangle-\langle r,y-r\rangle}{2}\right)
=\exp\!\left(\frac{\langle y,r\rangle-\langle r,y\rangle}{2}\right).
```

This exponential is nonzero, and so is $`\varphi^\circ_\infty(u)=\exp(-\langle u,u\rangle/2)`$ for every $`u\in X`$. We can therefore use the preceding identities in the definition of $`\theta^{\mathrm{ent}}`$ to obtain

```math
\begin{aligned}
\theta^{\mathrm{ent}}_{\varrho_V(t)f}(y)
&=\beta_\infty(r,y-r)^{-1}\frac{\varphi^\circ_\infty(y-r)}{\varphi^\circ_\infty(y)}\,\theta^{\mathrm{ent}}_f(y-r)\\
&=\exp\!\left(\frac{\langle r,y\rangle-\langle y,r\rangle+\langle y,y\rangle-\langle y-r,y-r\rangle}{2}\right)\theta^{\mathrm{ent}}_f(y-r).
\end{aligned}
```

Expanding $`\langle y-r,y-r\rangle`$ as $`\langle y,y\rangle-\langle y,r\rangle-\langle r,y\rangle+\langle r,r\rangle`$ reduces the exponent to $`\langle r,y\rangle-\langle r,r\rangle/2`$. By the definition of $`\mathrm{sh}^B_{-r}`$, the shift by $`-r`$ has exponent $`-B(-r,-r)/2-B(-r,y)`$ and evaluates $`\theta^{\mathrm{ent}}_f`$ at $`y-r`$. The hypothesis on $`B`$ identifies this exponent with the one just computed. Since $`y`$ was arbitrary, the functions are equal.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/FockThetaFunctions.lean#L43-L48)

```lean
/-- For standard V, γ in E^n and f in 𝒮(V), translation ϱ by the finite part of γ turns the
theta function Θ_f into y ↦ exp(⟨r,y⟩ − ⟨r,r⟩/2)·Θ_f(y − r), where r = `realImage` γ and ⟨z,w⟩
= ∑ z̄_i w_i. -/
lemma entireTheta_translate_finiteImage (hB : ∀ l z, B l z = star l ⬝ᵥ z) f :
  entireTheta (V.ϱ (finVec (finiteImage γ)) f) = thetaShift B (-realImage γ) (entireTheta f) := by
  ext; erw [thetaShift_apply, entireTheta, entireTheta, ← V.apply_vecAtPoint_add f γ,
    ← heisRep_right_rho, ϱ_apply]
  simp_rw [vecAtPoint_eq_adelicSum, ← adelicSum_real_eq_realVec ε, OrthogonalSum.beta_equiv,
    ← map_add]; simp [i.1, hB, mul_assoc, realHeis, ← exp_add, mul_add, add_mul, -realImage]; grind
```
