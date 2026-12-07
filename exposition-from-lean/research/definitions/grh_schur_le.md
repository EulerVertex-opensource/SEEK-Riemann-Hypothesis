---
type: definition
title: "Schur Bound for the Bessel Integral Operator"
status: draft
depends_on: [grh_bessel_quot_measure, grh_haar_u, grh_is_cutoff, grh_bessel_haar]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "SchurLe"
  module: "New.Filling.BesselSystem"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Filling/BesselSystem.lean"
  lines: "54-55"
  statement_hash: "06e5102855a9"
  proof_hash: "56eedba73249"
uses_definitions: []
---

## Statement

Let $`\mathfrak s`$ be a shape consisting of $`\varrho\in\mathbb N`$, a finite index set $`\kappa`$ for $`X_0`$, and a distinguished index $`k_0\in\kappa`$. Let $`J_1`$ be the Hermitian Gram matrix with $`\varrho`$ hyperbolic planes, the identity on $`X_0`$, and entry $`-1`$ on the extra basis vector $`z`$. Let $`G_1`$ be the group of invertible complex matrices $`g`$ satisfying $`g^*J_1g=J_1`$, equipped with the [Cayley-chart measure](grh_haar_u.md) $`\mu=\mu_{J_1}`$ as its default volume measure.

Write $`d\dot g_{\mathfrak s}`$ for the [Bessel quotient measure](grh_bessel_quot_measure.md), the measure on $`G_1`$ obtained by weighting $`\mu`$ by a density chosen to be a [cutoff](grh_is_cutoff.md) for the left action of the Bessel unipotent subgroup $`\mathsf U`$ with the [measure](grh_bessel_haar.md) $`du_{\mathfrak s}`$. The choice gives a cutoff when one exists and an arbitrary density otherwise.

For a finite index set $`I`$, a function $`W:G_1\to\mathbb C^I`$ with the Euclidean norm on $`\mathbb C^I`$, and $`D\in[0,\infty]`$, we say that $`W`$ satisfies the Schur bound with constant $`D`$ if every $`\mu`$-integrable function $`\varphi:G_1\to\mathbb C`$ satisfies

```math
\int_{G_1}\left\|\int_{G_1}\varphi(y)W(\gamma y)\,d\mu(y)\right\|_{e}^{2}\,d\dot g_{\mathfrak s}(\gamma)
\;\le\;
D\int_{G_1}\|\varphi(y)\|_{e}^{2}\,d\mu(y).
```

Here $`\varphi(y)W(\gamma y)`$ denotes complex scalar multiplication. The inner integral is the Bochner integral and is zero for each $`\gamma`$ for which its integrand is not integrable. The two outer integrals are lower Lebesgue integrals with values in $`[0,\infty]`$. The notation $`\|\cdot\|_e`$ denotes the norm viewed in $`[0,\infty]`$, where multiplication uses $`0\cdot\infty=\infty\cdot0=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Filling/BesselSystem.lean#L54-L55)

```lean
/-- Schur's bound: for every integrable φ on G₁, the function γ ↦ ∫ φ(y)W(γy) dy has squared L²
norm on 𝖴∖G₁ at most D·∫|φ|². -/
def SchurLe D := ∀ φ : _ → ℂ, Integrable φ →
  ∫⁻ γ, ‖∫ y, φ y • W (γ * y)‖ₑ ^ 2 ∂besselQuotMeasure ≤ D * ∫⁻ y, ‖φ y‖ₑ ^ 2
```
