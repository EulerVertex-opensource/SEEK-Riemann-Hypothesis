---
type: definition
title: "Semilinear transport under an adelic change of coordinates"
status: draft
depends_on: [grh_u1d4ae, grh_weil_data, grh_std, grh_adelic_sum, grh_real_heis, grh_real_signs, grh_fin_heis, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.map"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "64-64"
  statement_hash: "96a013174db9"
  proof_hash: "4ab221c96383"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding at each infinite place inducing that place, and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`I`$ and $`I_1`$ be finite index sets with sign functions $`s:I\to\mathbb Z^\times`$ and $`s_1:I_1\to\mathbb Z^\times`$. Let $`\sigma:\mathbb C\to\mathbb C`$ be a unital ring homomorphism that is isometric for the usual complex norm.

Take an [adelic coordinate change](grh_std.md) $`D\in\mathrm{Std}_\sigma(s_1,s)`$. Its data are continuous additive isomorphisms $`\phi:\mathbb A_E^I\to\mathbb A_E^{I_1}`$, $`\phi_\infty:\mathbb C^{V_E^\infty\times I}\to\mathbb C^{V_E^\infty\times I_1}`$, and $`\phi_f:\mathbb A_{E,f}^I\to\mathbb A_{E,f}^{I_1}`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Write $`\Sigma_t`$ for the [orthogonal-sum coordinates](grh_adelic_sum.md) for the signs $`t`$, $`\beta_t^\infty`$ for the bicharacter of the [Heisenberg datum](grh_real_heis.md) $`\mathrm{Heis}_{t_\infty}`$, where $`t_\infty`$ is the [sign function on pairs (infinite place, coordinate)](grh_real_signs.md) induced by $`t`$, and $`\beta_K^f`$ for that of the [finite Heisenberg datum](grh_fin_heis.md) $`\mathsf H_f`$ on finite adelic vectors indexed by $`K`$. Write $`g(u)=\exp(-\sum_k|u_k|^2/2)`$ on each complex coordinate space and let $`\widehat{\mathcal O}_E`$ be the ring of everywhere-integral finite adeles. The six compatibility conditions on $`D`$ require the following identities for all inputs in the indicated source coordinate spaces.

```math
\begin{aligned}
\phi(\Sigma_s(u,z))&=\Sigma_{s_1}(\phi_\infty u,\phi_f z),\\
\sigma\bigl(\beta_{s_1}^\infty(\phi_\infty u,\phi_\infty v)\bigr)&=\beta_s^\infty(u,v),\\
g(\phi_\infty u)&=g(u),\\
\sigma\bigl(\beta_{I_1}^f(\phi_f z,\phi_f w)\bigr)&=\beta_I^f(z,w),\\
\sum_{i\in I_1}\overline{(\phi_f z)_i}(\phi_f z)_i&=-\sum_{i\in I}\overline{z_i}z_i,\\
\phi_f z\in\widehat{\mathcal O}_E^{I_1}&\iff z\in\widehat{\mathcal O}_E^I.
\end{aligned}
```

Here the bar on finite adeles denotes the CM involution. Take Hermitian spaces with chosen adelic points $`V`$ for $`(E,I,s)`$ and $`V_1`$ for $`(E,I_1,s_1)`$. For either index set and its signs $`t`$, such a space consists of a matrix $`J`$ over $`E`$ and an invertible adelic matrix $`X`$ for which $`X^*J_{\mathbb A}X`$ is $`\mathrm{diag}(t)`$ at each infinite place and the identity at the finite places. The matrix $`J_{\mathbb A}`$ is obtained from $`J`$ by the diagonal embedding of $`E`$ in its adeles.

For a space $`U`$ with index set $`K`$ and signs $`t`$, let $`\beta_t`$ be the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,t}`$, let $`\varphi^\circ_{\mathbb A}`$ be the [adelic vacuum function](grh_vacuum_fn.md), and let $`\mu_{\mathbb A}`$ be the [vacuum Haar measure](grh_vacuum_measure.md) on $`\mathbb A_E^K`$. The measure $`\mu_{\mathbb A}`$ is the pushforward by $`\Sigma_1`$ for the all-positive signs on $`K`$ of the product of Lebesgue measure divided by $`\pi^{|V_E^\infty\times K|}`$ and the finite adelic additive Haar measure giving $`\widehat{\mathcal O}_E^K`$ mass one. The [space](grh_u1d4ae.md) $`\mathcal S(U)`$ consists of $`\mu_{\mathbb A}`$-integrable functions $`c:\mathbb A_E^K\to\mathbb C`$ satisfying, at every $`x\in\mathbb A_E^K`$,

```math
c(x)=\int_{\mathbb A_E^K} c(y)\,\beta_t(y,x)\,\varphi^\circ_{\mathbb A}(x-y)\,d\mu_{\mathbb A}(y).
```

Its norm is $`\|c\|=\int_{\mathbb A_E^K}|c(y)|\,d\mu_{\mathbb A}(y)`$. We write $`\phi^*:\mathcal S(V_1)\to\mathcal S(V)`$ for the semilinear transport under $`D`$, given by the pointwise formula

```math
(\phi^*c)(x)=\sigma\bigl(c(\phi(x))\bigr)
\qquad(c\in\mathcal S(V_1),\ x\in\mathbb A_E^I).
```

The map comes with additivity, the scalar law $`\phi^*(ac)=\sigma(a)\phi^*(c)`$ for $`a\in\mathbb C`$, and continuity in the displayed norms. The definition transports the vacuum model along $`\phi`$, using the [preservation of the adelic bicharacter](../assets/grh_beta_phi.md) and the [invariance of the adelic vacuum](../assets/grh_vacuum_fn_apply.md) under $`D`$, which give, for all $`x,y\in\mathbb A_E^I`$,

```math
\sigma\bigl(\beta_{s_1}(\phi(x),\phi(y))\bigr)=\beta_s(x,y),
\qquad \varphi^\circ_{\mathbb A}(\phi(x))=\varphi^\circ_{\mathbb A}(x).
```

The transport construction uses the measure-preserving identity $`\phi_*\mu_{\mathbb A}=\mu_{\mathbb A}`$, from $`\mathbb A_E^I`$ to $`\mathbb A_E^{I_1}`$, and the isometry of $`\sigma`$ to give $`\|\phi^*c\|=\|c\|`$ and hence the required continuity.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L64-L64)

```lean
/-- For a change of coordinates φ with twist σ, the continuous σ-semilinear map from 𝒮(V₁) to
𝒮(V) sending the coefficient function c to σ∘c∘φ. -/
noncomputable def Std.map : 𝒮 V₁ →SL[σ] 𝒮 V := transport D.beta_phi D.vacuumFn_apply
```
