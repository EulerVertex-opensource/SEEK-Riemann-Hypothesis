---
type: lemma
title: "Intertwining of adelic Weil actions under a twisted change of coordinates"
status: draft
source:
  kind: note
depends_on: [grh_is_vacuum_ext, grh_smul_apply, grh_beta_phi, grh_vacuum_fn_apply, grh_smul_eq_mat_mul_vec]
uses_definitions: [grh_weil_multiplier, grh_std_map, grh_space_omega, grh_weil_data, grh_std, grh_space_2, grh_weil_rep]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.ω_map"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "80-85"
  statement_hash: "d83c68e99c44"
  proof_hash: "741173156240"
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`n_1`$ be finite index sets, with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`s_1\colon n_1\to\mathbb Z^\times`$. Let $`\sigma\colon\mathbb C\to\mathbb C`$ be an isometric ring endomorphism and let $`D\in\mathrm{Std}_\sigma(s_1,s)`$ be an [adelic coordinate change](../definitions/grh_std.md), with underlying continuous additive isomorphism $`\phi\colon W\to W_1`$, where $`W=(\mathbb A_E)^n`$ and $`W_1=(\mathbb A_E)^{n_1}`$. Let $`V`$ and $`V_1`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n_1,s_1)`$. On their vacuum reproducing spaces, write $`\phi^*\colon\mathcal S(V_1)\to\mathcal S(V)`$ for the [transport](../definitions/grh_std_map.md) $`(\phi^*f)(x)=\sigma(f(\phi(x)))`$, and write $`\omega_V`$ and $`\omega_{V_1}`$ for the [adelic Weil representations](../definitions/grh_space_omega.md).

Let $`g\in G(E,s)`$ and $`g_1\in G(E,s_1)`$, where $`G(E,s)`$ is the adelic unitary group for the form with matrix $`\mathrm{diag}(s)`$ at every infinite place and the identity matrix at the finite places, and likewise for $`s_1`$. Write $`gx`$ and $`g_1z`$ for the actions by their adelic matrices. Suppose that $`\phi(gx)=g_1\phi(x)`$ for every $`x\in W`$. For every $`c\in\mathbb C`$ satisfying $`\sigma(\Delta_{\mathbb A}(g_1))=c\Delta_{\mathbb A}(g)`$, where $`\Delta_{\mathbb A}`$ denotes the [adelic Weil multiplier](../definitions/grh_weil_multiplier.md) on the respective groups, and every $`f\in\mathcal S(V_1)`$, one has

```math
\phi^*\bigl(\omega_{V_1}(g_1)f\bigr)=c\,\omega_V(g)(\phi^*f).
```

## Proof

Write $`(\beta,e,\mu)`$ and $`(\beta_1,e_1,\mu_1)`$ for the Heisenberg bicharacter, vacuum function, and vacuum Haar measure on $`W`$ and $`W_1`$, respectively. By the [preservation of the adelic bicharacter](grh_beta_phi.md) and the [invariance of the adelic vacuum](grh_vacuum_fn_apply.md) under $`D`$, for all $`u,v\in W`$ one has $`\sigma(\beta_1(\phi(u),\phi(v)))=\beta(u,v)`$ and $`e_1(\phi(u))=e(u)`$. Applying the transport lemma for vacua under a bicharacter-preserving and vacuum-preserving additive isomorphism to these identities gives both $`\sigma(e_1(\phi(u)))=e(u)`$ and, for every $`\mu_1`$-integrable function $`F:W_1\to\mathbb C`$, the change-of-variables formula

```math
\sigma\left(\int_{W_1} F(z)\,d\mu_1(z)\right)=\int_W \sigma(F(\phi(y)))\,d\mu(y).
```

By the definitions of $`\omega_V`$ and of the [Weil representation for a trivial cocycle](../definitions/grh_weil_rep.md), the Weil operator is the integrated Heisenberg action on the vacuum, multiplied by $`\Delta_{\mathbb A}(g)`$. The pointwise evaluation of the integrated Heisenberg representation evaluates this action using the formula for the moved Heisenberg operators and the translation formula for the Heisenberg representation $`\varrho_V`$. The parameter $`y`$ acts by Heisenberg translation at $`gy`$, since [the adelic unitary action is matrix–vector multiplication](grh_smul_eq_mat_mul_vec.md). Thus for $`a\in\mathcal S(V)`$,

```math
(\omega_V(g)a)(x)=\Delta_{\mathbb A}(g)\int_W a(y)\,\beta(gy,x)\,e(x-gy)\,d\mu(y),
```

and the same formula holds on $`W_1`$ with the corresponding data. The integrands are integrable because the coefficient functions are integrable in the reproducing models, the bicharacters have modulus one, and each adelic vacuum has modulus at most one by its Gaussian and finite character formula.

Fix $`x\in W`$ and define $`F_x(z)=f(z)\beta_1(g_1z,\phi(x))e_1(\phi(x)-g_1z)`$ for $`z\in W_1`$. By the definition of the transport $`\phi^*`$, the integral formula and multiplicativity of $`\sigma`$ give

```math
\bigl(\phi^*(\omega_{V_1}(g_1)f)\bigr)(x)
=\sigma(\Delta_{\mathbb A}(g_1))\int_W \sigma(F_x(\phi(y)))\,d\mu(y).
```

For every $`y\in W`$, the intertwining hypothesis gives $`g_1\phi(y)=\phi(gy)`$. Additivity then gives $`\phi(x)-g_1\phi(y)=\phi(x-gy)`$. Applying multiplicativity of $`\sigma`$, the bicharacter identity, and the twisted vacuum identity to the three factors of $`F_x(\phi(y))`$ yields

```math
\sigma(F_x(\phi(y)))=(\phi^*f)(y)\,\beta(gy,x)\,e(x-gy).
```

Substitute this expression and $`\sigma(\Delta_{\mathbb A}(g_1))=c\Delta_{\mathbb A}(g)`$ into the pointwise equality. The integral formula on $`W`$ now gives $`c(\omega_V(g)(\phi^*f))(x)`$, which is the evaluation of the scalar multiple by [pointwise scalar multiplication in the vacuum model](grh_smul_apply.md). Since $`x`$ was arbitrary, the [pointwise extensionality of the vacuum model](grh_is_vacuum_ext.md) gives the asserted equality in $`\mathcal S(V)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L80-L85)

```lean
/-- Let φ be a vacuum-preserving change of coordinates with twist σ. If φ(gx) = g₁φ(x) for all x
and σ(Δ(g₁)) = c·Δ(g), then (ω(g₁)f)^φ = c·ω(g)(f^φ) for all f in 𝒮(V₁). -/
lemma Std.ω_map {g g₁} (h : ∀ x, D.φ (g.mat *ᵥ x) = g₁.mat *ᵥ D.φ x) {c} (hc : σ (weilMultiplier
  g₁) = c * weilMultiplier g) f : D.map (V₁.ω g₁ f) = c • V.ω g (D.map f) := IsVacuum.ext fun _ ↦ by
  erw [transport_apply]; show _ =
    c * _; repeat erw [Space.ω, weilRep, IsVacuum.smul_apply, integrated_apply_eq_integral]
  simp [hc, ← h, ← map_sub, beta_phi,
    map_integral_and_map_vacuum D.beta_phi D.vacuumFn_apply]; ring!
```
