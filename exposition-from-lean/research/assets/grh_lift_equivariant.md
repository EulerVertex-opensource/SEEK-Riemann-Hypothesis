---
type: lemma
title: "Right-translation equivariance of the theta lift"
status: draft
source:
  kind: note
depends_on: [grh_adelic_cutoff_finite_volume_level, grh_is_mul_right_invariant_of_finite_covolume]
uses_definitions: [grh_space_2, grh_theta_kernel, grh_space_lift, grh_space_quot_measure, grh_formalization_conventions]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "ThetaKernel.lift_equivariant"
  module: "Lib.Weil.DualPair.Lift"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/DualPair/Lift.lean"
  lines: "73-75"
  statement_hash: "0a4e82813a23"
  proof_hash: "bfbe11ac52e7"
---

## Statement

Let $`E`$ be a CM number field equipped with a choice of complex embedding inducing each infinite place. Let $`n,n'`$ be finite index sets with sign functions $`s\colon n\to\mathbb Z^\times`$ and $`t\colon n'\to\mathbb Z^\times`$. Let $`S`$ and $`T`$ be [spaces with adelic points](../definitions/grh_space_2.md) for $`(E,n,s)`$ and $`(E,n',t)`$, respectively. Write $`G_s=G(E,s)`$ and $`G_t=G(E,t)`$ for the corresponding adelic unitary groups, and $`\Gamma_S`$ for the rational subgroup attached to $`S`$. Let $`X`$ be a complex normed vector space and $`K=(\omega,\theta)\in\mathcal K^{S,T}(X)`$ a [theta kernel](../definitions/grh_theta_kernel.md) on $`X`$ for $`S,T`$.

Suppose $`y\colon G_s\to\mathbb C`$ is automorphic for $`S`$, meaning that it is continuous, left $`\Gamma_S`$-invariant, and right invariant under $`\{1\}\times U`$ for some open subgroup $`U`$ of the finite adelic factor of $`G_s`$. Define $`R_k y`$ by $`(R_k y)(g)=y(gk)`$. Then for every $`\phi\in X`$, every $`k\in G_s`$, and every $`l,h\in G_t`$,

```math
\Theta_K(\phi,y)(hl)
=\Theta_K\bigl(\omega(k,l)\phi,R_k y\bigr)(h).
```

Here $`\Theta_K(\psi,f)(a)=\int_{G_s}\theta(\omega(g,a)\psi)f(g)\,d\mu_S(g)`$ is the [theta lift](../definitions/grh_space_lift.md), where $`\mu_S`$ is the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) on $`G_s`$ used to compute quotient integrals. The integral is the Bochner integral, which is zero for a nonintegrable integrand.

## Proof

Define $`F\colon G_s\to\mathbb C`$ by $`F(g)=\theta(\omega(g,hl)\phi)\,y(g)`$. By definition of a [theta kernel](../definitions/grh_theta_kernel.md), the evaluation map $`((g,a),v)\mapsto\omega(g,a)v`$ is jointly continuous and $`\theta`$ is continuous, so $`g\mapsto\theta(\omega(g,hl)\phi)`$ is continuous. Since $`y`$ is continuous by automorphy, $`F`$ is continuous and hence Borel measurable. For every $`\gamma\in\Gamma_S`$ and $`g\in G_s`$, rational invariance of $`K`$ (with $`1\in\Gamma_T`$ in the second variable) gives $`\theta(\omega(\gamma g,hl)\phi)=\theta(\omega(g,hl)\phi)`$, and automorphy of $`y`$ gives $`y(\gamma g)=y(g)`$, so $`F(\gamma g)=F(g)`$. Because $`\omega`$ is a monoid homomorphism on $`G_s\times G_t`$,
```math
\omega(gk,hl)\phi=\omega\bigl((g,h)(k,l)\bigr)\phi=\omega(g,h)\bigl(\omega(k,l)\phi\bigr),
```
so $`F(gk)=\theta(\omega(g,h)\,\omega(k,l)\phi)\,(R_k y)(g)`$. Thus the desired identity is $`\int_{G_s} F(g)\,d\mu_S(g)=\int_{G_s} F(gk)\,d\mu_S(g)`$.

Let $`\mu_{G_s}`$ be the product left Haar measure on $`G_s`$ entering the definition of the [cutoff-weighted measure](../definitions/grh_space_quot_measure.md) $`\mu_S=\beta\mu_{G_s}`$. The group $`G_s`$ is locally compact, second countable, and Hausdorff with its Borel measurable structure, so $`\mu_{G_s}`$ is $`\sigma`$-finite. Writing $`S=(J_S,x_S)`$, conjugation $`g\mapsto x_S g x_S^{-1}`$ is continuous and maps $`\Gamma_S`$ injectively into the diagonally embedded rational matrices $`M_{n\times n}(E)\subseteq M_{n\times n}(\mathbb A_E)`$, which is discrete because $`E`$ is discrete in $`\mathbb A_E`$; hence $`\Gamma_S`$ is a discrete (and therefore countable) subgroup of $`G_s`$. By part 3 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`\Gamma_S\le G_s`$ admits a measurable cutoff, so the chosen density $`\beta\colon G_s\to[0,\infty]`$ is measurable and satisfies $`\sum_{\gamma\in\Gamma_S}\beta(\gamma g)=1`$ for every $`g\in G_s`$. By part 5 of [cutoffs, finite quotient volume, and adelic level subgroups](grh_adelic_cutoff_finite_volume_level.md), $`\mu_S=\beta\mu_{G_s}`$ has finite total mass; therefore [unimodularity from finite covolume](grh_is_mul_right_invariant_of_finite_covolume.md) implies that $`\mu_{G_s}`$ is also right invariant.

We show that $`F`$ and $`R_k F`$ have the same distribution under $`\mu_S`$, where $`(R_k F)(g)=F(gk)`$. For any Borel set $`A\subseteq\mathbb C`$, using $`\sum_{\gamma\in\Gamma_S}\beta(\gamma gk)=1`$, Tonelli's theorem for the countable sum and $`\sigma`$-finite measure $`\mu_{G_s}`$, and left $`\Gamma_S`$-invariance $`F(\gamma gk)=F(gk)`$, we obtain
```math
\mu_S\bigl((R_k F)^{-1}(A)\bigr)
=\int_{G_s}\mathbf 1_A\bigl(F(gk)\bigr)\,\beta(g)\left(\sum_{\gamma\in\Gamma_S}\beta(\gamma gk)\right)d\mu_{G_s}(g)
=\sum_{\gamma\in\Gamma_S}\int_{G_s}\mathbf 1_A\bigl(F(\gamma gk)\bigr)\,\beta(g)\,\beta(\gamma gk)\,d\mu_{G_s}(g).
```
Since $`\mu_{G_s}`$ is both left and right invariant, substituting $`u=\gamma gk`$ (so $`g=\gamma^{-1}uk^{-1}`$) in each term and applying Tonelli's theorem again yields
```math
\mu_S\bigl((R_k F)^{-1}(A)\bigr)
=\int_{G_s}\mathbf 1_A\bigl(F(u)\bigr)\left(\sum_{\gamma\in\Gamma_S}\beta(\gamma^{-1}uk^{-1})\right)\beta(u)\,d\mu_{G_s}(u)
=\int_{G_s}\mathbf 1_A\bigl(F(u)\bigr)\,\beta(u)\,d\mu_{G_s}(u)
=\mu_S\bigl(F^{-1}(A)\bigr),
```
because reindexing by $`\delta=\gamma^{-1}`$ gives $`\sum_{\gamma\in\Gamma_S}\beta(\gamma^{-1}uk^{-1})=\sum_{\delta\in\Gamma_S}\beta(\delta uk^{-1})=1`$.

Thus the pushforward measures $`(R_k F)_*\mu_S`$ and $`F_*\mu_S`$ on $`\mathbb C`$ coincide. Since $`F`$ and $`R_k F`$ are Borel measurable with values in the separable space $`\mathbb C`$, they are strongly measurable, and equality of their pushforward measures gives
```math
\int_{G_s}|F(gk)|\,d\mu_S(g)=\int_{\mathbb C}|z|\,d\bigl((R_k F)_*\mu_S\bigr)(z)=\int_{\mathbb C}|z|\,d(F_*\mu_S)(z)=\int_{G_s}|F(g)|\,d\mu_S(g).
```
Hence $`R_k F`$ is $`\mu_S`$-integrable if and only if $`F`$ is $`\mu_S`$-integrable. When both are integrable, the same pushforward equality gives $`\int_{G_s} F(gk)\,d\mu_S(g)=\int_{G_s} F(g)\,d\mu_S(g)`$; when neither is integrable, both Bochner integrals equal $`0`$ by item 16 of the [total-function conventions](../definitions/grh_formalization_conventions.md). In either case, $`\Theta_K(\phi,y)(hl)=\Theta_K(\omega(k,l)\phi,R_k y)(h)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/DualPair/Lift.lean#L73-L75)

```lean
lemma lift_equivariant (hy : S.IsAutomorphic y) φ k l h : lift K φ y (h * l) =
  lift K (K.ω (k, l) φ) (y <| · * k) h
  := by cases hy; simpa using (integral_comp_mul_right k (by grind [theta_rat_mul])).1.symm
```
