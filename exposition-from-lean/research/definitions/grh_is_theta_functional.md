---
type: definition
title: "Theta functional on an adelic Hermitian space"
status: draft
depends_on: [grh_is_rat_invariant, grh_quot_mean, grh_space_rat_vectors, grh_is_vacuum_heis_op, grh_is_vacuum_vac_elem, grh_weil_data, grh_space_2, grh_std_form_2, grh_adelic_heis, grh_vacuum_fn, grh_vacuum_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.IsThetaFunctional"
  module: "Lib.Weil.Construction.ThetaFunctional"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Construction/ThetaFunctional.lean"
  lines: "198-199"
  statement_hash: "2b28308ae391"
  proof_hash: "c398a46c75a4"
uses_definitions: []
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place, equipped with a [Weil datum](grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, let $`s\colon n\to\mathbb Z^\times=\{\pm1\}`$, and put $`W=\mathbb A_E^n`$. Let $`V=(J,a)`$ be a [Hermitian space with a chosen adelic point](grh_space_2.md) for $`(E,n,s)`$, so $`J`$ is an $`n\times n`$ matrix over $`E`$ and $`a\in\mathrm{GL}_n(\mathbb A_E)`$ satisfies $`a^*\iota(J)a=J_{s,\mathbb A}`$, where $`\iota`$ is the diagonal embedding into the adeles applied entrywise and $`J_{s,\mathbb A}`$ is the [standard form](grh_std_form_2.md), the diagonal matrix with entries $`s`$ at every infinite place and the identity at the finite places. The subgroup of [rational vectors](grh_space_rat_vectors.md) in this frame is $`R_V=\{a^{-1}\iota(y):y\in E^n\}\subseteq W`$.

Let $`\beta`$ be the bicharacter of the [adelic Heisenberg datum](grh_adelic_heis.md) $`\mathsf H_{\mathbb A,s}`$, given by $`\beta(x,z)=\psi_E(\iota(j/2)\,z^*J_{s,\mathbb A} x)`$, where $`j`$ is from the Weil datum and $`\psi_E`$ is the standard adelic additive character. Write $`\varphi^\circ_{\mathbb A}`$ for the [adelic vacuum function](grh_vacuum_fn.md) and $`\mu_{\mathbb A}`$ for the [vacuum Haar measure](grh_vacuum_measure.md). The vacuum model $`M`$ consists of the $`\mu_{\mathbb A}`$-integrable functions $`v\colon W\to\mathbb C`$ satisfying, for every $`z\in W`$,

```math
v(z)=\int_W v(y)\,\beta(y,z)\,\varphi^\circ_{\mathbb A}(z-y)\,d\mu_{\mathbb A}(y).
```

Equip $`M`$ with the $`L^1(\mu_{\mathbb A})`$ norm. The [vacuum vector](grh_is_vacuum_vac_elem.md) $`\varphi^\circ_V`$ is $`\varphi^\circ_{\mathbb A}`$ viewed as an element of $`M`$, and the [Heisenberg operator](grh_is_vacuum_heis_op.md) $`\varrho(x)`$ acts by $`(\varrho(x)v)(z)=\beta(x,z)v(z-x)`$.

We say that a continuous complex-linear functional $`\theta\colon M\to\mathbb C`$ is a theta functional for $`V`$ if both conditions hold:

1. $`\theta`$ is [invariant under the rational vectors](grh_is_rat_invariant.md) of $`V`$: for every $`\gamma\in R_V`$ and every $`v\in M`$, $`\theta(\varrho(\gamma)v)=\theta(v)`$.
2. Let $`m`$ be the normalized additive Haar probability measure on the compact quotient $`W/R_V`$. For each coset $`q`$, let $`\tilde q`$ be a fixed representative of $`q`$. The vacuum coefficient satisfies the normalization, a [Haar mean over the chosen coset representatives](grh_quot_mean.md),

   $`\displaystyle \int_{W/R_V} \theta(\varrho(\tilde q)\varphi^\circ_V)\,\overline{\theta(\varrho(\tilde q)\varphi^\circ_V)}\,dm(q)=1.`$

   The integrand is the squared modulus of the vacuum coefficient, viewed in $`\mathbb C`$. The integral is defined to be zero when the integrand is nonintegrable.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Construction/ThetaFunctional.lean#L198-L199)

```lean
/-- A theta functional of V: a bounded θ on 𝒮(V), invariant under the rational Heisenberg
operators, with |θ(ϱ(x)vac)|² of mean 1 over 𝔸^n modulo rational points. -/
def IsThetaFunctional := V.IsRatInvariant θ ∧
  quotMean V.ratVectors (fun x ↦ θ (heisOp x vacElem) * conj (θ (heisOp x vacElem))) = 1
```
