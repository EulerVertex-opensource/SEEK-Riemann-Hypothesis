---
type: lemma
title: "Integration of invariant functions against the orbit measure"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: [grh_is_cutoff, grh_orbit_measure, grh_formalization_conventions]
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "IsCutoff.integral_orbitMeasure"
  module: "Lib.Adelic.QuotientMeasure.Packing"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Adelic/QuotientMeasure/Packing.lean"
  lines: "62-65"
---

## Statement

Let $`H`$ be a group with a measurable structure and measurable inversion. Suppose $`H`$ acts measurably on a measurable space $`X`$, with an inversion-invariant $`s`$-finite measure $`\nu`$ on $`H`$ and an $`H`$-invariant $`s`$-finite measure $`\mu`$ on $`X`$. Let $`\beta`$ be a [cutoff function](../definitions/grh_is_cutoff.md) for $`\nu`$, and let $`f\colon X\to W`$ be measurable, where $`W`$ is a real normed vector space equipped with its Borel $`\sigma`$-algebra. Assume $`f(h\bullet y)=f(y)`$ for every $`h\in H`$ and $`y\in X`$. Write $`\rho=\alpha\mu`$ for the [orbit measure](../definitions/grh_orbit_measure.md), where $`\alpha`$ is the chosen cutoff. Let $`b\colon X\to\mathbb R`$ equal $`\beta`$ wherever $`\beta`$ is finite and $`0`$ wherever $`\beta=+\infty`$, as in item 18 of the [formalization conventions](../definitions/grh_formalization_conventions.md). Then the total Bochner integrals satisfy

```math
\int_X f\,d\rho=\int_X b(y)\bullet f(y)\,d\mu(y).
```

Here $`\bullet`$ on the right denotes real scalar multiplication in $`W`$. When $`W`$ is incomplete, the total Bochner integral is defined to be $`0`$. For a nonintegrable integrand it is $`0`$ by item 16 of the [formalization conventions](../definitions/grh_formalization_conventions.md).

## Proof

Write $`T(x,h)=h\bullet x`$ and let $`\beta\mu`$ denote the measure with density $`\beta`$ relative to $`\mu`$. By $`s`$-finiteness, write $`\mu=\sum_n\mu_n`$ with each $`\mu_n`$ finite. Integration over a measurable set against this sum gives $`\beta\mu=\sum_n\beta\mu_n`$. Since $`\beta`$ is measurable, $`B=\{\beta=+\infty\}`$ is measurable. On $`B^c`$, the sets $`\{\beta\le k\}`$ for positive integers $`k`$ exhaust $`B^c`$ and have $`\beta\mu_n`$-mass at most $`k\mu_n(X)`$, so the restriction of $`\beta\mu_n`$ to $`B^c`$ is $`\sigma`$-finite. On $`B`$, its restriction is a countable sum of copies of the finite measure $`\mu_n|_B`$, since $`\beta=\sum_{k\ge1}1`$ there. Thus each $`\beta\mu_n`$ is $`s`$-finite, and so is their sum $`\beta\mu`$.

For each measurable $`E\subseteq X`$, Tonelli's theorem and the $`\mu`$-preserving substitution $`y=h\bullet x`$ give

```math
\begin{aligned}
((\beta\mu)\times\nu)(T^{-1}E)
&=\int_H^{-}\int_X^{-}\mathbf 1_E(h\bullet x)\,\beta(x)\,d\mu(x)\,d\nu(h)\\
&=\int_E^{-}\left(\int_H^{-}\beta(h^{-1}\bullet y)\,d\nu(h)\right)d\mu(y)
=\mu(E).
\end{aligned}
```

Both products $`(\beta\mu)\times\nu`$ and $`\mu\times\nu`$ therefore have $`s`$-finite factors, as required for the two applications of Tonelli to the measurable nonnegative integrands. The inner integral in the last line is $`1`$ by inversion invariance of $`\nu`$ and the cutoff identity for $`\beta`$. Thus $`T`$ carries $`(\beta\mu)\times\nu`$ to $`\mu`$.

For Borel $`C\subseteq W`$, the set $`A=f^{-1}(C)`$ is measurable and $`H`$-invariant. Integrating $`\mathbf 1_A\alpha`$ using this pushforward gives

```math
\rho(A)=\int_X^{-}\mathbf 1_A(x)\left(\int_H^{-}\alpha(h\bullet x)\,d\nu(h)\right)d(\beta\mu)(x)=(\beta\mu)(A),
```

where the inner integral is $`1`$ because $`\alpha`$ is a cutoff. Let $`\lambda=f_*\rho=f_*(\beta\mu)`$ be the common law. If $`f`$ is almost everywhere strongly measurable for either source measure, choose simple functions converging to $`f`$ almost everywhere for that measure. The closure $`S`$ of the union of their finite ranges is separable and contains $`f(x)`$ almost everywhere. Since $`S`$ is closed, its complement is Borel, and the pushforward identity gives $`\lambda(W\setminus S)=0`$. Thus $`f`$ takes values in $`S`$ almost everywhere for both source measures, as does the identity on $`W`$ for $`\lambda`$. These maps are Borel measurable in the target, so the criterion of measurability and essentially separable range gives almost-everywhere strong measurability for all three.

The extended norm integral of $`f`$ for each source measure equals $`\int_W^{-}\|w\|\,d\lambda(w)`$ by pushforward. Hence $`f`$ is Bochner integrable for one source measure exactly when it is integrable for the other. If $`W`$ is complete and $`f`$ is integrable, Bochner change of variables for the identity on $`W`$ identifies both integrals with $`\int_W w\,d\lambda(w)`$. If $`f`$ is nonintegrable, both integrals vanish by item 16 of the [formalization conventions](../definitions/grh_formalization_conventions.md). If $`W`$ is incomplete, both vanish by the convention in the statement.

For each $`x`$, the orbit integral of $`\beta`$ is $`1`$, so $`\beta(h\bullet x)<\infty`$ for $`\nu`$-almost every $`h`$. Tonelli gives the same finiteness for $`((\beta\mu)\times\nu)`$-almost every $`(x,h)`$. Pushing forward by $`T`$ gives $`\beta<\infty`$ $`\mu`$-almost everywhere.

On $`D=\{0<\beta<\infty\}`$ the measures $`\beta\mu`$ and $`\mu`$ have the same null sets. Multiplication by the measurable scalars $`b`$ and $`1/b`$ on $`D`$ therefore transfers almost-everywhere strong measurability in both directions between $`f`$ and $`b\bullet f`$. Outside $`D`$, $`\beta\mu`$ has mass zero and $`b\bullet f`$ vanishes. The density formula and homogeneity of the norm give the equality of extended nonnegative Lebesgue integrals

```math
\int_X^{-}\|f(x)\|\,d(\beta\mu)(x)=\int_X^{-}\|b(x)\bullet f(x)\|\,d\mu(x).
```

Their common value is finite exactly when the corresponding functions have finite norm integral. Together with the strong measurability equivalence, this gives equivalent Bochner integrability. If $`W`$ is incomplete, both total integrals vanish by the incomplete-codomain clause in the statement. If $`W`$ is complete and the functions are nonintegrable, both vanish by item 16 of the [formalization conventions](../definitions/grh_formalization_conventions.md). In the complete, integrable case the density formula gives the claimed identity first for integrable simple functions. Approximating $`f`$ in $`L^1(\beta\mu)`$ gives the identity for $`f`$, since the same norm equality applied to each approximation error gives convergence of the weighted approximants in $`L^1(\mu)`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Adelic/QuotientMeasure/Packing.lean#L62-L65)

```lean
lemma IsCutoff.integral_orbitMeasure (h : IsCutoff ν β) (i : ∀ (h : H) y, f (h • y) = f y) (m :
  Measurable f := by fun_prop) : (orbitMeasure ν μ)[f] = ∫ y, (β y).toReal • f y ∂μ :=
  (identDistrib_orbitMeasure h m
  i).integral_eq.trans (integral_withDensity_eq_integral_toReal_smul h.1 h.ae_lt_top _)
```
