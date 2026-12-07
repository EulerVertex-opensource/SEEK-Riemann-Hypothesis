---
type: definition
title: "The real vacuum projection on the adelic Heisenberg model"
status: draft
depends_on: [grh_integrated, grh_vac_vector, grh_weil_data, grh_space_2, grh_u1d4ae, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure, grh_adelic_sum, grh_scale_idele]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.projReal"
  module: "Lib.Weil.Construction.PairDefs"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/PairDefs.lean"
  lines: "149-149"
  statement_hash: "f79a11f8f8f4"
  proof_hash: "0ceb76a16be6"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field equipped with a CM type and a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and let $`V`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ and a point $`x\in\mathrm{GL}_n(\mathbb A_E)`$ such that $`x^*J_{\mathbb A_E}x`$ is $`\mathrm{diag}(s)`$ at every infinite place and the identity at the finite places. Here $`J_{\mathbb A_E}`$ is obtained by applying the diagonal embedding to each entry of $`J`$.

Write $`\mathcal S(V)`$ for the [complex Banach space](grh_u1d4ae.md) of integrable functions on $`\mathbb A_E^n`$ satisfying the pointwise reproducing identity for the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, the [adelic vacuum function](grh_vacuum_fn.md) $`\varphi^\circ_{\mathbb A}`$ and the [vacuum Haar measure](grh_vacuum_measure.md) $`\mu_{\mathbb A}`$, with the $`L^1`$ norm. Set $`I=V_E^\infty\times n`$, where $`V_E^\infty`$ is the set of infinite places of $`E`$. Let $`\varrho_V`$ be the Heisenberg representation on $`\mathcal S(V)`$, and let $`\Sigma_s`$ be the [orthogonal-sum coordinate isomorphism](grh_adelic_sum.md) of $`\mathbb A_E^n`$. The archimedean action in Fock coordinates sends $`y\in\mathbb C^I`$ to $`\varrho_V(\Sigma_s(y,0))`$, where $`0`$ is the zero finite adelic vector. In particular, the $`i`$th adelic coordinate of $`\Sigma_s(y,0)`$ is $`\xi_{\mathcal W}\cdot((y_{w,i})_w,0)`$, where $`\xi_{\mathcal W}`$ is the [scaling idele](grh_scale_idele.md) of the Weil datum.

We write $`P^\infty_V`$ for the real vacuum projection: the bounded complex-linear operator $`P^\infty_V\colon\mathcal S(V)\to\mathcal S(V)`$ obtained by applying the [integrated archimedean Heisenberg action](grh_integrated.md) $`I_V`$ to the [Gaussian vacuum vector](grh_vac_vector.md) $`\varphi^\circ_\varepsilon`$ for the sign function $`\varepsilon\colon I\to\mathbb Z^\times`$ given by $`\varepsilon(w,i)=s(i)`$, that is, $`P^\infty_V=I_V(\varphi^\circ_\varepsilon)`$. For every $`f\in\mathcal S(V)`$ its defining formula is the Bochner integral

```math
P^\infty_V f=\int_{\mathbb C^I}\exp\!\left(-\frac12\sum_{p\in I}|y_p|^2\right)\varrho_V\bigl(\Sigma_s(y,0)\bigr)f\,d\mu_I(y),
\qquad d\mu_I=\pi^{-|I|}\,d\lambda_{\mathbb C^I},
```

where $`\lambda_{\mathbb C^I}`$ is Lebesgue measure on the underlying real vector space.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/PairDefs.lean#L149-L149)

```lean
/-- The real vacuum projection: the bounded operator f ↦ ∫ exp(−|y|²/2) ϱ(y)f dy on 𝒮(V), y over
real vectors in Fock coordinates with measure `realMeasure`. -/
abbrev projReal := V.integrated vacVector
```
