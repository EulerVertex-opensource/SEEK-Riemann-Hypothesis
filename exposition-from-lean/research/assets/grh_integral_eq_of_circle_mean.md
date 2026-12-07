---
type: lemma
title: "Circle averaging preserves the integral"
status: draft
source:
  kind: note
depends_on: [grh_integral_skew_product]
uses_definitions: []
tags: [lean, lean-source-deps, grh-lean, native, kb-fill-promoted]
formal:
  system: lean4
  decl: "integral_eq_of_circle_mean"
  module: "Lib.DiscreteSeries.CuspKernel.CircleMean"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/DiscreteSeries/CuspKernel/CircleMean.lean"
  lines: "153-156"
  statement_hash: "357eee2b3717"
  proof_hash: "776e8b49ae1a"
---

## Statement

Let $`W`$ be a measurable space with an s-finite measure $`\mu`$, so that $`\mu`$ is a countable sum of finite measures. Write $`C=\mathbb R/\mathbb Z`$ for the additive unit circle and let $`\lambda`$ be its normalized Haar measure. Let $`f,g\colon W\to\mathbb C`$ and let $`T_\theta\colon W\to W`$ for each $`\theta\in C`$. Assume that $`(T_\theta)_*\mu=\mu`$ for every $`\theta\in C`$, that $`f`$ is Bochner integrable with respect to $`\mu`$, and that for every $`x\in W`$,

```math
\int_C f(T_\theta x)\,d\lambda(\theta)=g(x).
```

Assume also that $`(\theta,x)\mapsto T_\theta x`$ is jointly measurable. The inner integral uses Lean’s convention that the Bochner integral of a nonintegrable function is zero. Then

```math
\int_W f(x)\,d\mu(x)=\int_W g(x)\,d\mu(x).
```

## Proof

Define $`F(\theta,x)=f(x)`$ on $`C\times W`$. The second projection sends $`\lambda\otimes\mu`$ to $`\mu`$. Indeed, for each measurable $`A\subseteq W`$, the inverse image is $`C\times A`$, whose product measure is $`\lambda(C)\mu(A)=\mu(A)`$. Pulling $`f`$ back along this measure-preserving projection preserves almost-everywhere strong measurability and the integral of its norm. Thus $`F`$ is integrable with respect to $`\lambda\otimes\mu`$.

Since $`\lambda`$ is a probability measure, it is s-finite. We can therefore apply [Fubini’s theorem for a measure-preserving skew product](grh_integral_skew_product.md) to $`F`$ and the family $`T_\theta`$, using joint measurability and the pushforward equality for every $`\theta`$. The lemma gives integrability of the function $`x\mapsto\int_C f(T_\theta x)\,d\lambda(\theta)`$ and the identity

```math
\int_W\left(\int_C f(T_\theta x)\,d\lambda(\theta)\right)d\mu(x)
=
\int_C\left(\int_W f(x)\,d\mu(x)\right)d\lambda(\theta).
```

By the pointwise averaging hypothesis, the left-hand side is the integral of $`g`$. The right-hand side integrates a constant over a measure of total mass one, so it equals the integral of $`f`$. Reversing the resulting equality gives the stated conclusion.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/DiscreteSeries/CuspKernel/CircleMean.lean#L153-L156)

```lean
/-- Let T_θ, θ on the circle, be a jointly measurable family of maps preserving an s-finite
measure μ. If f is integrable and the mean over θ of f(T_θ x) is g(x) for every x, then ∫ f
dμ = ∫ g dμ. -/
lemma integral_eq_of_circle_mean {μ} [SFinite μ] {f g : W → ℂ} {T : UnitAddCircle → _}
    (hT : ∀ θ, μ.map (T θ) = μ) (hi : Integrable f μ) (h : ∀ x, ∫ θ, f (T θ x) = g x)
    (c : Measurable T.uncurry := by apply Continuous.measurable; fun_prop) : μ[f] = μ[g] := by
  simp [← h, integral_skew_product hT (hi.comp_snd _), Measure.real]
```
