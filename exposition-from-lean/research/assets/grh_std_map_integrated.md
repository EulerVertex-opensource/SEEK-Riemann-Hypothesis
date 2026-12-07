---
type: lemma
title: "Semilinear transport intertwines the integrated Heisenberg actions"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_ext, grh_map_integrated_eq_integral, grh_map_u3f1, grh_value_at_apply]
uses_definitions: [grh_std_map, grh_integrated, grh_real_map, grh_weil_data, grh_adelic_sum, grh_real_heis, grh_real_signs, grh_std, grh_space_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_rep_left, grh_model_eval]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.map_integrated"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "91-96"
  statement_hash: "d8ca73d8e0c4"
  proof_hash: "5dc7e1d25d72"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set with $`s\colon n\to\mathbb Z^\times`$, let $`n_1`$ be a finite index set with $`s_1\colon n_1\to\mathbb Z^\times`$, and let $`\sigma\colon\mathbb C\to\mathbb C`$ be an isometric ring homomorphism. Write $`V_E^\infty`$ for the set of infinite places of $`E`$ and, for either pair $`(K,t)=(n,s)`$ or $`(n_1,s_1)`$, write $`R_K=\mathbb C^{V_E^\infty\times K}`$, $`F_K=\mathbb A_{E,f}^{K}`$, and $`W_K=\mathbb A_E^{K}`$. Let $`\Sigma_t\colon R_K\times F_K\to W_K`$ be the scaled adelic coordinate isomorphism, the [orthogonal-sum coordinates](../definitions/grh_adelic_sum.md). On $`R_K`$ write $`\varphi^\circ_\infty(y)=\exp(-\|y\|_2^2/2)`$ for the Gaussian vacuum and let $`\beta^\infty_{K,t}`$ be the bicharacter of the [Heisenberg datum](../definitions/grh_real_heis.md) $`\mathrm{Heis}_{t_\infty}`$, where $`t_\infty`$ is the [sign function on pairs](../definitions/grh_real_signs.md); it is given by $`\beta^\infty_{K,t}(x,y)=\exp((y^*S_t x-x^*S_t y)/2)`$, where $`S_t`$ is diagonal with entry $`t(i)`$ at $`(w,i)`$. On $`F_K`$ write $`\beta^f_K(x,y)=\psi_0(\tfrac12 y^*x)`$, with $`\psi_0(u)=\psi_{f,E}(j\alpha\bar\alpha u)`$ for the given Weil datum.

Fix an [adelic coordinate change](../definitions/grh_std.md) $`D\in\mathrm{Std}_\sigma(s_1,s)`$. Its three topological additive isomorphisms are $`\phi\colon W_n\to W_{n_1}`$, $`\phi_\infty\colon R_n\to R_{n_1}`$, and $`\phi_f\colon F_n\to F_{n_1}`$. They satisfy the following identities for all arguments in their respective domains, where $`\widehat{\mathcal O}_E`$ is the ring of integral finite adeles.

```math
\begin{aligned}
\phi(\Sigma_s(y,z))&=\Sigma_{s_1}(\phi_\infty y,\phi_f z),\\
\sigma(\beta^\infty_{n_1,s_1}(\phi_\infty x,\phi_\infty y))&=\beta^\infty_{n,s}(x,y), & \varphi^\circ_\infty(\phi_\infty y)&=\varphi^\circ_\infty(y),\\
\sigma(\beta^f_{n_1}(\phi_f x,\phi_f y))&=\beta^f_n(x,y), & (\phi_f z)^*\phi_f z&=-z^*z,\\
\phi_f z\in\widehat{\mathcal O}_E^{n_1}&\iff z\in\widehat{\mathcal O}_E^n.
\end{aligned}
```

Take [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) $`V`$ for $`(E,n,s)`$ and $`V_1`$ for $`(E,n_1,s_1)`$. Such a space for $`(E,K,t)`$ consists of a $`K\times K`$ matrix $`J`$ over $`E`$ and an $`a\in\mathrm{GL}_K(\mathbb A_E)`$ such that $`a^*J_{\mathbb A}a`$ is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places. Here $`J_{\mathbb A}`$ is obtained from $`J`$ by the diagonal embedding of $`E`$ in its adeles.

Let $`\mathcal F_{K,t}`$ be the Fock model on $`R_K`$ for $`\beta^\infty_{K,t}`$ and $`\varphi^\circ_\infty`$, with measure $`\mu_K`$ equal to Lebesgue measure divided by $`\pi^{|V_E^\infty\times K|}`$. For a space $`U`$ for $`(E,K,t)`$, let $`\mathcal S(U)`$ be the adelic vacuum model on $`W_K`$, using the [adelic Heisenberg datum](../definitions/grh_adelic_heis.md) $`\mathsf H_{\mathbb A,t}`$, the [adelic vacuum function](../definitions/grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$, and the [vacuum Haar measure](../definitions/grh_vacuum_measure.md) $`\mu_{\mathbb A}`$. In both cases the model consists of the integrable complex-valued functions $`h`$ satisfying $`h(x)=\int h(y)\beta(y,x)e(x-y)\,d\mu(y)`$ at every $`x`$, with the $`L^1`$ norm. Denote by $`I_U`$ the [integrated Heisenberg action](../definitions/grh_integrated.md). It integrates the operators $`\varrho_U(\Sigma_t(y,0))`$ against the Fock function and $`\mu_K`$.

Write $`\phi^*\colon\mathcal S(V_1)\to\mathcal S(V)`$ for the [semilinear transport](../definitions/grh_std_map.md) and $`\phi_\infty^*\colon\mathcal F_{n_1,s_1}\to\mathcal F_{n,s}`$ for the [archimedean pullback](../definitions/grh_real_map.md). These maps act by $`\phi^*f=\sigma\circ f\circ\phi`$ and $`\phi_\infty^* v=\sigma\circ v\circ \phi_\infty`$. For every $`v\in\mathcal F_{n_1,s_1}`$ and every $`f\in\mathcal S(V_1)`$, the following equality holds in $`\mathcal S(V)`$.

```math
\phi^*\bigl(I_{V_1}(v)f\bigr)=I_V(\phi_\infty^* v)\,\phi^*f.
```

## Proof

Set $`i(y)=\Sigma_s(y,0)`$ and $`i_1(z)=\Sigma_{s_1}(z,0)`$. By the coordinate identity required of $`D`$ and $`\phi_f(0)=0`$, we have $`\phi(i(y))=i_1(\phi_\infty y)`$ for every $`y\in R_n`$. The definition of $`I_V`$ uses the [restriction of the adelic Heisenberg representation to the first summand](../definitions/grh_rep_left.md), whose operator at $`y`$ is exactly $`\varrho_V(i(y))`$. On the $`V_1`$ side the corresponding operator at $`z`$ is $`\varrho_{V_1}(i_1(z))`$.

Fix $`x\in W_n`$. In either vacuum model, [evaluation at a point](../definitions/grh_model_eval.md) $`\mathrm{ev}_x`$ is a continuous complex-linear functional, by its definition and the [point evaluation formula in the vacuum model](grh_value_at_apply.md). The coefficient spaces are Banach spaces, so the fact that [continuous linear maps commute with the integrated Heisenberg action](grh_map_integrated_eq_integral.md) applies with evaluation at $`\phi(x)`$ on the $`V_1`$ side and at $`x`$ on the $`V`$ side. Set

```math
g(z)=v(z)\bigl(\varrho_{V_1}(i_1(z))f\bigr)(\phi(x)),\qquad z\in R_{n_1}.
```

The evaluated orbit is continuous. Its absolute value is bounded by the norm of evaluation at $`\phi(x)`$ times $`\|f\|`$, since the Heisenberg operators are isometries. Thus $`g`$ is integrable because $`v`$ is integrable. Evaluation of the integrated action followed by the definition of the transport gives

```math
\bigl(\phi^* I_{V_1}(v)f\bigr)(x)=\sigma\left(\int_{R_{n_1}}g(z)\,d\mu_{n_1}(z)\right).
```

The two archimedean measures are additive Haar measures, and the Gaussians are vacua. The spaces are finite-dimensional complex coordinate spaces with their Borel structures. Applying the integral identity of the transport lemma for vacua under a bicharacter-preserving and vacuum-preserving additive isomorphism to $`\phi_\infty`$, using the conditions on archimedean bicharacters and on the Gaussian required of $`D`$, transforms the last expression into

```math
\int_{R_n}\sigma(v(\phi_\infty y))\,\sigma\bigl((\varrho_{V_1}(i_1(\phi_\infty y))f)(\phi(x))\bigr)\,d\mu_n(y),
```

where the factors come from multiplicativity of $`\sigma`$. For each $`y`$, the [intertwining of the Heisenberg operators by coordinate transport](grh_map_u3f1.md) at $`i(y)`$, together with $`i_1(\phi_\infty y)=\phi(i(y))`$, gives

```math
\phi^*\bigl(\varrho_{V_1}(i_1(\phi_\infty y))f\bigr)=\varrho_V(i(y))\phi^*f.
```

Evaluating this equality at $`x`$ and using the definition of the transport identifies the second factor in the integral with $`(\varrho_V(i(y))\phi^*f)(x)`$. The first factor is $`(\phi_\infty^* v)(y)`$ by the definition of the archimedean pullback. Hence

```math
\begin{aligned}
\bigl(\phi^* I_{V_1}(v)f\bigr)(x)
&=\int_{R_n}(\phi_\infty^* v)(y)\bigl(\varrho_V(i(y))\phi^*f\bigr)(x)\,d\mu_n(y)\\
&=\bigl(I_V(\phi_\infty^* v)\,\phi^*f\bigr)(x),
\end{aligned}
```

where the final equality again uses the [commutation of continuous linear maps with the integrated action](grh_map_integrated_eq_integral.md) with point evaluation. Since $`x`$ was arbitrary, the [pointwise extensionality of the vacuum model](grh_is_vacuum_ext.md) gives equality in $`\mathcal S(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L91-L96)

```lean
lemma Std.map_integrated v f : D.map (V₁.integrated v f) = V.integrated (D.realMap v) (D.map f) :=
  IsVacuum.ext fun _ ↦ by
  erw [transport_apply, ← valueAt_apply, Rep.map_integrated_eq_integral,
    (map_integral_and_map_vacuum D.beta_realEquiv D.vac_realEquiv).1, ← valueAt_apply,
    Rep.map_integrated_eq_integral]
  congr! 2; erw [← map_ϱ, apply_adelicSum]; aesop
```
