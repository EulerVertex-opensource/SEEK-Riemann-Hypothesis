---
type: lemma
title: "Theta lifts are left invariant under rational points"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_space_lift, grh_space_gamma]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.fixesLeft_lift"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "71-71"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding for each infinite place](../definitions/grh_cm_type_2.md), let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`X`$ be a normed complex vector space. Let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) of signs $`s`$ and $`t`$, with [adelic unitary groups](../definitions/grh_g.md) $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$, and let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md). Then for every $`\varphi\in X`$ and every function $`y\colon G_S\to\mathbb C`$, the [theta lift](../definitions/grh_space_lift.md) $`\Theta_K(\varphi,y)\colon G_T\to\mathbb C`$ is left invariant under the [image of the rational unitary group](../definitions/grh_space_gamma.md) $`\Gamma_T`$:

```math
\Theta_K(\varphi,y)(\gamma h)=\Theta_K(\varphi,y)(h)\qquad(\gamma\in\Gamma_T,\ h\in G_T).
```

## Proof

Fix $`\gamma\in\Gamma_T`$ and $`h\in G_T`$. Since $`1\in\Gamma_S`$, the invariance required of a [theta kernel](../definitions/grh_theta_kernel.md) gives $`\theta(\omega_K(g,\gamma h)\varphi)=\theta(\omega_K(g,h)\varphi)`$ for every $`g\in G_S`$. So the integrands defining $`\Theta_K(\varphi,y)(\gamma h)`$ and $`\Theta_K(\varphi,y)(h)`$ in the [theta lift](../definitions/grh_space_lift.md) are the same function of $`g`$, and the two integrals are equal (also when that function is not integrable).

## Formalization

```lean
lemma fixesLeft_lift : T.Γ.FixesLeft (lift K φ y) :=
```
