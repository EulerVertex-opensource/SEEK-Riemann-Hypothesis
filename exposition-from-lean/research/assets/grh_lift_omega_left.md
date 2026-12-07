---
type: lemma
title: "First-factor equivariance of the theta lift"
status: draft
source:
  kind: note
depends_on: [grh_lift_equivariant]
uses_definitions: [grh_space_2, grh_theta_kernel, grh_space_lift, grh_space_quot_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel.lift_omega_left"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "77-78"
  statement_hash: "4a2478c62f9e"
  proof_hash: "1aa1a51b489f"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets, with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$. Let $`X`$ be a complex normed vector space, and let $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$ be [pointed Hermitian spaces](../definitions/grh_space_2.md). Write $`G_s=G(E,s)`$ and $`G_t=G(E,t)`$ for the corresponding adelic unitary groups. The archimedean factors preserve the diagonal forms given by the signs, and the finite adelic factors preserve the identity forms.

Fix $`\phi\in X`$, $`y\colon G_s\to\mathbb C`$, and a [theta kernel](../definitions/grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$, whose continuous complex-linear functional is denoted by $`\theta_K`$. For $`v\in X`$ and $`f\colon G_s\to\mathbb C`$, write $`\Theta_K(v,f)\colon G_t\to\mathbb C`$ for the [theta lift](../definitions/grh_space_lift.md) given by

```math
\Theta_K(v,f)(h)=\int_{G_s}\theta_K\bigl(\omega_K(g,h)v\bigr)f(g)\,d\mu_S(g),
```

where $`\mu_S`$ is the [cutoff-weighted Haar measure](../definitions/grh_space_quot_measure.md) on $`G_s`$ used to compute integrals over $`\Gamma_S\backslash G_s`$, and $`\Gamma_S`$ is the rational subgroup attached to $`S`$. The integral is assigned the value zero when the integrand is nonintegrable.

Suppose $`y`$ is automorphic for $`S`$, meaning that it is continuous, left invariant under $`\Gamma_S`$, and right invariant under $`\{1\}\times U`$ for some open subgroup $`U`$ of the finite adelic factor of $`G_s`$. Then for every $`k\in G_s`$ one has the following equality of functions on $`G_t`$.

```math
\Theta_K\bigl(\omega_K(k,1)\phi,y\bigr)=\Theta_K\bigl(\phi,g\mapsto y(gk^{-1})\bigr).
```

## Proof

Apply the [right-translation equivariance of the theta lift](./grh_lift_equivariant.md) to $`y`$, with vector $`\omega_K(k,1)\phi`$, first-factor element $`k^{-1}`$ and second-factor element $`1`$. Since $`\omega_K(k^{-1},1)\,\omega_K(k,1)\phi=\phi`$, it gives the claim at every $`h\in G_t`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L77-L78)

```lean
lemma lift_omega_left (hy : S.IsAutomorphic y) k : lift K (K.ω (k, 1) φ) y =
  lift K φ (y <| · * k⁻¹) := funext (by simpa using K.lift_equivariant hy (K.ω (k, 1) φ) k⁻¹ 1)
```
