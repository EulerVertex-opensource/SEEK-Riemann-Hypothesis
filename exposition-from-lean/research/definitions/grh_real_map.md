---
type: definition
title: "Semilinear pullback on archimedean Fock spaces"
status: draft
depends_on: [grh_weil_data, grh_std, grh_adelic_sum, grh_std_lattice_psi0]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Std.realMap"
  module: "Lib.Weil.MixedModel.NameWeilAction"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/MixedModel/NameWeilAction.lean"
  lines: "89-89"
  statement_hash: "448004ae8011"
  proof_hash: "0d8d1f5f633f"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place and with a fixed [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ and $`n_1`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`s_1:n_1\to\mathbb Z^\times`$ be sign functions, and let $`\sigma:\mathbb C\to\mathbb C`$ be an isometric unital ring homomorphism. Fix an [adelic coordinate change](grh_std.md) $`D\in\mathrm{Std}_\sigma(s_1,s)`$, running from the coordinates for $`s`$ to those for $`s_1`$.

Write $`I_\infty`$ for the set of infinite places of $`E`$. For $`(J,t)=(n,s)`$ or $`(n_1,s_1)`$, put $`W_J=\mathbb C^{I_\infty\times J}`$. The sign at $`(w,j)`$ is $`t(j)`$, so the associated diagonal matrix $`S_t`$ has entry $`t(j)`$ at $`(w,j)`$. The archimedean bicharacter, Gaussian vacuum, and measure on $`W_J`$ are

```math
\beta_t(x,y)=\exp\!\left(\frac{y^*S_t x-x^*S_t y}{2}\right),\qquad e_J(x)=\exp\!\left(-\frac{x^*x}{2}\right),\qquad d\mu_J=\pi^{-|I_\infty\times J|}\,d\mathrm{vol}_{W_J},
```

where $`*`$ denotes conjugate transpose and $`\mathrm{vol}_{W_J}`$ is Lebesgue measure. Let $`\mathcal F_t`$ be the space of pointwise-defined complex-valued functions $`v`$ on $`W_J`$ that are integrable for $`\mu_J`$ and satisfy, for every $`x\in W_J`$,

```math
v(x)=\int_{W_J}v(y)\,\beta_t(y,x)\,e_J(x-y)\,d\mu_J(y).
```

The vector-space operations are pointwise and the norm is $`\|v\|=\int_{W_J}|v(x)|\,d\mu_J(x)`$.

The archimedean part $`\phi_\infty`$ of $`D`$ is a topological additive isomorphism $`W_n\to W_{n_1}`$. It is required that for every $`x,y\in W_n`$, $`\sigma(\beta_{s_1}(\phi_\infty x,\phi_\infty y))=\beta_s(x,y)`$, and for every $`x\in W_n`$, $`e_{n_1}(\phi_\infty x)=e_n(x)`$. The other data of $`D`$ are a topological additive isomorphism $`\phi:\mathbb A_E^n\to\mathbb A_E^{n_1}`$ and a topological additive isomorphism $`\phi_f:\mathbb A_{E,f}^n\to\mathbb A_{E,f}^{n_1}`$. With $`\Sigma_t`$ denoting the [orthogonal-sum coordinates](grh_adelic_sum.md) for the signs $`t`$, it is required that $`\phi(\Sigma_s(x,u))=\Sigma_{s_1}(\phi_\infty x,\phi_fu)`$ for every $`x\in W_n`$ and $`u\in\mathbb A_{E,f}^n`$. It is further required, for all $`u,v\in\mathbb A_{E,f}^n`$, that $`\sigma(\psi_0(\tfrac12(\phi_fv)^*\phi_fu))=\psi_0(\tfrac12v^*u)`$, and for every $`u\in\mathbb A_{E,f}^n`$, that $`(\phi_fu)^*\phi_fu=-u^*u`$ and $`\phi_fu\in\widehat{\mathcal O}_E^{n_1}`$ if and only if $`u\in\widehat{\mathcal O}_E^n`$. Here $`\psi_0`$ is the [finite additive character attached to the Weil data](grh_std_lattice_psi0.md).

We write $`\phi_\infty^*:\mathcal F_{s_1}\to\mathcal F_s`$ for the continuous $`\sigma`$-semilinear map obtained by transporting the vacuum model along $`\phi_\infty`$, using the bicharacter and vacuum compatibilities of $`\phi_\infty`$. Its underlying function is given, for every $`v\in\mathcal F_{s_1}`$ and $`x\in W_n`$, by

```math
(\phi_\infty^*v)(x)=\sigma\bigl(v(\phi_\infty x)\bigr).
```

The map is additive and satisfies $`\phi_\infty^*(cv)=\sigma(c)\phi_\infty^*(v)`$ for all $`c\in\mathbb C`$ and $`v\in\mathcal F_{s_1}`$. The vacuum compatibility makes $`\phi_\infty`$ measure preserving from $`(W_n,\mu_n)`$ to $`(W_{n_1},\mu_{n_1})`$, so the norm is preserved and the continuity bound is $`1`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/MixedModel/NameWeilAction.lean#L89-L89)

```lean
/-- For a change of coordinates with archimedean part A and twist σ, the continuous σ-semilinear
map of Fock spaces sending v to σ∘v∘A. -/
noncomputable def Std.realMap := transport D.beta_realEquiv D.vac_realEquiv
```
