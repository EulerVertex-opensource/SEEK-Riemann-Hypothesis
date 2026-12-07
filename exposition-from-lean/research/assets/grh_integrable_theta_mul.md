---
type: lemma
title: "Integrability of a theta kernel multiplied by a rapidly decreasing automorphic function"
status: draft
source:
  kind: note
depends_on: [grh_theta_kernel_is_moderate, grh_adelic_cutoff_finite_volume_level, lib_adele_fundamental_domain_volume, grh_mat_rat_embed]
uses_definitions: [grh_cm_type_2, grh_space_2, grh_g, grh_theta_kernel, grh_rapid_functions, grh_space_quot_measure, grh_formalization_conventions]
tags: [lean, filled-from-lean]
formal:
  system: lean4
  decl: "ThetaKernel.integrable_theta_mul"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "88-89"
---

## Statement

Let $`E`$ be a [CM number field with a chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md). Let $`n,n'`$ be finite index sets with sign vectors $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$, and let $`S`$ and $`T`$ be [Hermitian spaces with a chosen adelic point](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, with [adelic unitary groups](../definitions/grh_g.md) $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$. Let $`X`$ be a complex Banach space, let $`K\in\mathcal K^{S,T}(X)`$ be a [theta kernel](../definitions/grh_theta_kernel.md) with representation $`\omega_K`$ and functional $`\theta`$, and let $`y\colon G_S\to\mathbb C`$ lie in the space $`\mathcal A^{\mathrm{rd}}(S)`$ of [rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md) for $`S`$. Then for every $`\phi\in X`$ and every $`h\in G_T`$, the function

```math
g\longmapsto\theta\bigl(\omega_K(g,h)\phi\bigr)\,y(g)
```

is integrable on $`G_S`$ with respect to the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_S`$.

## Proof

Fix $`\phi\in X`$ and $`h\in G_T`$ and put $`F(g)=\theta(\omega_K(g,h)\phi)`$. The function $`F`$ is continuous, as the composite of $`g\mapsto((g,h),\phi)`$, the jointly continuous evaluation map of the theta kernel and the continuous functional $`\theta`$; the function $`y`$ is continuous by the definition of $`\mathcal A^{\mathrm{rd}}(S)`$. By [moderate growth of theta kernels](grh_theta_kernel_is_moderate.md) there are $`C\in\mathbb R`$ and $`B\in\mathbb N`$ with $`|F(g)|\le C\,\mathrm{ht}_S(g)^B`$ for all $`g`$, and by the rapid decay of $`y`$ there is $`C'`$ with $`|y(g)|\mathrm{ht}_S(g)^B\le C'`$ for all $`g`$. Since $`\mathrm{ht}_S\ge0`$,

```math
|F(g)\,y(g)|\le|C|\,\mathrm{ht}_S(g)^B|y(g)|\le|C|\,C'\qquad(g\in G_S).
```

Thus $`Fy`$ is a bounded continuous, hence Borel measurable, function on $`G_S`$. Write $`x_S`$ for the adelic frame of $`S`$ and $`\Gamma_S`$ for its rational subgroup in $`G_S`$. Since $`E`$ is a number field, its [diagonal image in the adeles is discrete](../library/tate_fourier_analysis/assets/lib_adele_fundamental_domain_volume.md). The rational $`n\times n`$ matrices are therefore discrete in the adelic matrix space, since $`n`$ is finite. By the [matrix formula for the rational embedding](grh_mat_rat_embed.md) applied to $`S`$, conjugation $`g\mapsto x_S g x_S^{-1}`$ gives a continuous injection of $`\Gamma_S`$ into those rational matrices. Hence $`\Gamma_S`$ is discrete. Its left translation action on the locally compact, second-countable Hausdorff group $`G_S`$ with its Borel structure admits a counting-measure cutoff by [part 3 of the cutoff lemma](grh_adelic_cutoff_finite_volume_level.md). With this witness, item 21 of the [total-function conventions](../definitions/grh_formalization_conventions.md) gives that the density $`\beta`$ selected for $`\mu_S`$ is measurable and satisfies $`\sum_{\gamma\in\Gamma_S}\beta(\gamma g)=1`$ for every $`g\in G_S`$.

Since $`S`$ is a Hermitian space with a chosen adelic point over $`E`$ and a finite index set $`n`$ (including the case $`n=\emptyset`$), [part 5 of the same lemma](grh_adelic_cutoff_finite_volume_level.md) directly gives $`\mu_S(G_S)<\infty`$. A bounded Borel measurable complex-valued function on a finite measure space is integrable, so $`Fy`$ is integrable with respect to $`\mu_S`$.

## Formalization

```lean
lemma integrable_theta_mul φ h : Integrable (fun g ↦ K.θ (K.ω (g, h) φ) * y g) S.quotMeasure
```
