---
type: lemma
title: "Convergence of the Taylor series across a removable singularity"
status: draft
source:
  kind: note
depends_on: []
uses_definitions: []
tags: [lean, grh-lean, kb-fill]
formal:
  system: lean4
  decl: "summable_taylor_of_removable"
  module: "Lib.Analytic.Landau.PolarLandau"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Analytic/Landau/PolarLandau.lean"
  lines: "78-82"
---

## Statement

Let $`\Psi \colon \mathbb{C} \to \mathbb{C}`$, let $`a, z, \sigma \in \mathbb{C}`$, and let $`\varepsilon \in \mathbb{R}`$. Assume that $`s \mapsto (s - a)\Psi(s)`$ is complex-analytic on the open ball $`B(z, \varepsilon)`$, that $`z \ne a`$, and that $`a, \sigma \in B(z, \varepsilon)`$. Then the Taylor series of $`\Psi`$ at $`z`$ evaluated at $`\sigma`$ is summable:

```math
\sum_{k=0}^{\infty} \frac{(\sigma - z)^k}{k!} \Psi^{(k)}(z) \quad \text{is summable.}
```

## Proof

Let $`g(s) = (s - a)\Psi(s)`$, so $`g`$ is complex-differentiable on $`B(z, \varepsilon)`$ and $`g(a) = 0`$. By the removable singularity theorem for difference quotients (`Complex.differentiableOn_dslope`), the function $`\mathrm{dslope}(g, a)`$ (with value $`\frac{g(s)-g(a)}{s-a}`$ at $`s\ne a`$ and $`g'(a)`$ at $`s=a`$) is complex-differentiable on $`B(z, \varepsilon)`$, so its Taylor series centered at $`z`$ converges at $`\sigma \in B(z, \varepsilon)`$ (`Complex.hasSum_taylorSeries_on_ball`). On the open set $`\mathbb{C} \setminus \{a\}`$, $`\mathrm{dslope}(g, a)`$ agrees with $`\Psi`$; since $`z \ne a`$, all iterated derivatives of $`\mathrm{dslope}(g, a)`$ and $`\Psi`$ at $`z`$ coincide, so the Taylor series of $`\Psi`$ at $`z`$ is summable at $`\sigma`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Analytic/Landau/PolarLandau.lean#L78-L82)

```lean
lemma summable_taylor_of_removable {Ψ ε} {a z : ℂ} σ (D :
  AnalyticOnNhd ℂ (fun z ↦ (z - a) * Ψ z) (ball z ε)) (u : z ≠ a ∧ a ∈ ball z ε ∧ σ ∈ ball z ε) :
  Summable fun k ↦ (k ! : ℂ)⁻¹ • (σ - z) ^ k • iteratedDeriv k Ψ z := (hasSum_taylorSeries_on_ball
  ((differentiableOn_dslope (isOpen_ball.mem_nhds u.2.1)).2 D.differentiableOn) u.2.2
  ).summable.congr (by erw [(eqOn_dslope_sub_smul ..).iteratedDeriv_of_isOpen isOpen_ne · u.1])
```
