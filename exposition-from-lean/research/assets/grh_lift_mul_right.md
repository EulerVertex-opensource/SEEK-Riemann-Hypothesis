---
type: lemma
title: "Right translation of the theta lift"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_space_2, grh_theta_kernel, grh_space_quot_measure, grh_space_lift]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lift_mul_right"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "35-35"
  statement_hash: "0ca4b52102e4"
  proof_hash: "7124647306a9"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign functions, and let $`X`$ be a complex normed vector space. Let $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$ be [Hermitian spaces with adelic points](../definitions/grh_space_2.md). Write $`G_s=G(E,s)`$ and $`G_t=G(E,t)`$ for the adelic unitary groups. The group $`G_s`$ has a factor $`U(\mathrm{diag}s)`$ at each infinite place and the finite adelic factor $`U(I_n)`$. The group $`G_t`$ is defined using $`t`$ and $`n'`$ in the same way.

Fix $`\phi\in X`$, any function $`y:G_s\to\mathbb C`$, and a [theta kernel](../definitions/grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$ with representation $`\omega_K`$ and functional $`\theta_K`$. Write $`\mu_S`$ for the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_s`$ used to compute quotient integrals. For $`\psi\in X`$ and $`u\in G_t`$, the [theta lift](../definitions/grh_space_lift.md) is
```math
\Theta_K(\psi,y)(u)=\int_{G_s}\theta_K\bigl(\omega_K(g,u)\psi\bigr)y(g)\,d\mu_S(g).
```
The integral is assigned the value zero when the integrand is nonintegrable. Then for all $`h,k\in G_t`$,
```math
\Theta_K(\phi,y)(hk)=\Theta_K\bigl(\omega_K(1,k)\phi,y\bigr)(h).
```

## Proof

Since $`(g,hk)=(g,h)(1,k)`$ and $`\omega_K`$ is a homomorphism, $`\omega_K(g,hk)\phi=\omega_K(g,h)\,\omega_K(1,k)\phi`$, so the integrands defining the two sides agree at every $`g\in G_s`$. Hence the integrals agree, both being zero when the integrand is not integrable.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L35-L35)

```lean
lemma lift_mul_right h k : lift K φ y (h * k) = lift K (K.ω (1, k) φ) y h := by simp
```
