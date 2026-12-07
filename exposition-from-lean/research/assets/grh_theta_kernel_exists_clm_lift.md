---
type: lemma
title: "Continuous linear dependence of theta lift values on the datum"
status: draft
source:
  kind: note
depends_on: [grh_integrable_theta_mul]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_rapid_functions, grh_space_quot_measure, grh_space_lift]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.exists_clm_lift"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "98-102"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, with [adelic unitary groups](../definitions/grh_g.md) $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$. Let $`X`$ be a complex Banach space, let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md) with representation $`\omega_K`$ and functional $`\theta`$, and let $`y\colon G_S\to\mathbb C`$ lie in the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) for $`S`$. Let $`\Theta_K(\phi,y)`$ be the [theta lift](../definitions/grh_space_lift.md),

```math
\Theta_K(\phi,y)(h)=\int_{G_S}\theta\bigl(\omega_K(g,h)\phi\bigr)\,y(g)\,d\mu_S(g),
```

where $`\mu_S`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_S`$. Then there exists a family $`L\colon G_T\to\mathcal L_{\mathbb C}(X,\mathbb C)`$ of continuous complex-linear functionals on $`X`$ such that $`\Theta_K(\phi,y)(h)=L(h)(\phi)`$ for every $`\phi\in X`$ and every $`h\in G_T`$.

## Proof

Fix $`h\in G_T`$, and for each $`g\in G_S`$ let $`F_h(g)=y(g)\,(\theta\circ\omega_K(g,h))\in\mathcal L_{\mathbb C}(X,\mathbb C)`$. For every $`\phi\in X`$, the function $`g\mapsto F_h(g)\phi=\theta(\omega_K(g,h)\phi)\,y(g)`$ is $`\mu_S`$-integrable by [integrability of the lift integrand](grh_integrable_theta_mul.md). Define the $`\mathbb C`$-linear map $`T_h\colon X\to L^1(G_S,\mu_S;\mathbb C)`$ sending $`\phi\in X`$ to the $`\mu_S`$-almost-everywhere equivalence class of $`g\mapsto F_h(g)\phi`$.

Both $`X`$ and $`L^1(G_S,\mu_S;\mathbb C)`$ are complex Banach spaces, and $`T_h`$ has a sequentially closed graph: if $`(\phi_j)`$ is a sequence in $`X`$ with $`\phi_j\to\phi`$ in $`X`$ and $`T_h(\phi_j)\to f`$ in $`L^1(G_S,\mu_S;\mathbb C)`$, then passing to a subsequence $`(\phi_{j_k})`$ yields $`F_h(g)\phi_{j_k}\to f(g)`$ for $`\mu_S`$-almost every $`g\in G_S`$, while continuity of each functional $`F_h(g)`$ gives $`F_h(g)\phi_{j_k}\to F_h(g)\phi`$ for every $`g\in G_S`$. Hence $`f(g)=F_h(g)\phi`$ for $`\mu_S`$-almost every $`g\in G_S`$, so $`f=T_h(\phi)`$ in $`L^1(G_S,\mu_S;\mathbb C)`$. By the closed graph theorem, $`T_h`$ is continuous.

Since integration $`I\colon L^1(G_S,\mu_S;\mathbb C)\to\mathbb C`$, $`f\mapsto\int_{G_S}f\,d\mu_S`$, is a continuous $`\mathbb C`$-linear functional (satisfying $`|I(f)|\le\|f\|_{L^1}`$), the composite $`L(h)=I\circ T_h`$ belongs to $`\mathcal L_{\mathbb C}(X,\mathbb C)`$ and satisfies

```math
L(h)(\phi)=\int_{G_S}F_h(g)\phi\,d\mu_S(g)=\int_{G_S}\theta\bigl(\omega_K(g,h)\phi\bigr)\,y(g)\,d\mu_S(g)=\Theta_K(\phi,y)(h)
```

for every $`\phi\in X`$.

## Formalization

```lean
/-- For y automorphic of rapid decay for S and each h in the group of T, the value at h of the
theta lift of y is a continuous linear functional of the datum φ. -/
lemma exists_clm_lift : ∃ L : _ → X →L[ℂ] ℂ, ∀ φ h, lift K φ y h = L h φ
```
