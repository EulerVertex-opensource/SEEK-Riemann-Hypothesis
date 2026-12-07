---
type: lemma
title: "Theta lifts for a kernel and its swap are transposes"
status: draft
source:
  kind: note
depends_on: [grh_theta_kernel_moderate_growth, grh_adelic_cutoff_finite_volume_level]
uses_definitions: [grh_rapid_functions, grh_space_quot_measure, grh_theta_kernel_swap, grh_space_2, grh_theta_kernel, grh_space_lift, grh_space_height]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel.integral_lift_eq_integral_descent"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "117-120"
  statement_hash: "18d6c78125dd"
  proof_hash: "b72e71aed616"
---

## Statement

Let $`E`$ be a CM number field with a chosen complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets and let $`s:n\to\mathbb Z^\times`$ and $`t:n'\to\mathbb Z^\times`$ be sign functions. Let $`X`$ be a complex Banach space, and let $`S`$ for $`(E,n,s)`$ and $`T`$ for $`(E,n',t)`$ be [hermitian spaces with their specified adelic points](../definitions/grh_space_2.md). Write $`G_S=G(E,s)`$ and $`G_T=G(E,t)`$ for the associated adelic unitary groups, and write $`\mu_S`$ and $`\mu_T`$ for the [cutoff-weighted Haar measures](../definitions/grh_space_quot_measure.md) on those groups.

Fix $`\phi\in X`$, functions $`y:G_S\to\mathbb C`$ and $`y':G_T\to\mathbb C`$, and a [theta kernel](../definitions/grh_theta_kernel.md) $`K\in\mathcal K^{S,T}(X)`$. Suppose $`y\in\mathcal A^{\mathrm{rd}}(S)`$ and $`y'\in\mathcal A^{\mathrm{rd}}(T)`$, the [spaces of rapidly decreasing automorphic functions](../definitions/grh_rapid_functions.md), so each is automorphic and of rapid decay for its respective space. Then, with $`\Theta_K`$ the [theta lift](../definitions/grh_space_lift.md),

```math
\int_{G_T} y'(h)\,\Theta_K(\phi,y)(h)\,d\mu_T(h)
=
\int_{G_S} y(g)\,\Theta_{K^{\mathrm{swap}}}(\phi,y')(g)\,d\mu_S(g).
```

Here $`K^{\mathrm{swap}}`$ is the [swapped kernel](../definitions/grh_theta_kernel_swap.md), which exchanges the two group arguments of the kernel, and both products use ordinary complex multiplication.

## Proof

Write $`K=(\omega_K,\theta_K)`$ and let $`F(h,g)=y'(h)\,\theta_K(\omega_K(g,h)\phi)\,y(g)`$ on $`G_T\times G_S`$. Pulling the outer factor inside the inner Bochner integral on each side and noting that $`K^{\mathrm{swap}}`$ only exchanges the two group arguments while keeping the same functional $`\theta_K`$, we see that the left- and right-hand sides are the iterated integrals $`\int_{G_T}\int_{G_S} F(h,g)\,d\mu_S(g)\,d\mu_T(h)`$ and $`\int_{G_S}\int_{G_T} F(h,g)\,d\mu_T(h)\,d\mu_S(g)`$, respectively.

We check that $`F`$ is integrable with respect to the product measure $`\mu_T\otimes\mu_S`$. By continuity of $`y`$ and $`y'`$ (as elements of $`\mathcal A^{\mathrm{rd}}(S)`$ and $`\mathcal A^{\mathrm{rd}}(T)`$), joint continuity of $`((g,h),v)\mapsto\omega_K(g,h)v`$, and continuity of $`\theta_K`$, the function $`F`$ is continuous on $`G_T\times G_S`$, hence Borel measurable. Because $`X`$ is a complex Banach space and $`K\in\mathcal K^{S,T}(X)`$, [joint moderate growth of a theta kernel](grh_theta_kernel_moderate_growth.md) gives $`C\in\mathbb R`$ and $`A\in\mathbb N`$ such that, for all $`g\in G_S`$ and $`h\in G_T`$,
```math
\bigl|\theta_K(\omega_K(g,h)\phi)\bigr|\le C\,\|\phi\|\,\bigl(\mathrm{ht}_S(g)\,\mathrm{ht}_T(h)\bigr)^A\le |C|\,\|\phi\|\,\mathrm{ht}_S(g)^A\,\mathrm{ht}_T(h)^A,
```
where $`\mathrm{ht}_S,\mathrm{ht}_T\ge 0`$ are the [heights](../definitions/grh_space_height.md) of $`S`$ and $`T`$ (nonnegative as reciprocals of infima of nonnegative sets). Applying the rapid decay of $`y\in\mathcal A^{\mathrm{rd}}(S)`$ and $`y'\in\mathcal A^{\mathrm{rd}}(T)`$ at the exponent $`A`$ gives constants $`C_1,C_2\ge 0`$ such that $`|y(g)|\,\mathrm{ht}_S(g)^A\le C_1`$ for all $`g\in G_S`$ and $`|y'(h)|\,\mathrm{ht}_T(h)^A\le C_2`$ for all $`h\in G_T`$. Combining these estimates yields the uniform bound
```math
|F(h,g)|=|y'(h)|\,\bigl|\theta_K(\omega_K(g,h)\phi)\bigr|\,|y(g)|\le |C|\,C_1\,C_2\,\|\phi\|
```
for all $`(h,g)\in G_T\times G_S`$. By part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), both $`\mu_S`$ and $`\mu_T`$ have finite total mass; consequently $`\mu_T\otimes\mu_S`$ is a finite measure and both $`\mu_S,\mu_T`$ are $`\sigma`$-finite. Being continuous and uniformly bounded on a finite measure space, $`F`$ is integrable for $`\mu_T\otimes\mu_S`$. Fubini's theorem therefore equates the two iterated integrals.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L117-L120)

```lean
/-- The theta lifts in the two directions are transposes: for y, y' automorphic of rapid decay
for S, T, ∫_{[T]} y'·(lift of y by φ) = ∫_{[S]} y·(lift of y' by φ along the swapped
kernel). -/
lemma integral_lift_eq_integral_descent (hr' : y' ∈ T.rapidFunctions) :
    ∫ h, y' h * lift K φ y h ∂T.quotMeasure = ∫ g, y g * lift K.swap φ y' g ∂S.quotMeasure := by
  simp; rw [integral_integral_swap]; ac_rfl
  simpa using! K.integrable_prod_weightFn hr ⟨1, .id _, ⟨1, 0, by simp⟩, 1, by simp⟩ hr' φ
```
