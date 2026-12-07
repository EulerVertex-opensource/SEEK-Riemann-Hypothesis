---
type: lemma
title: "A vanishing jet series at nonzero scale forces a finite-part vector to vanish"
status: draft
source:
  kind: note
depends_on: [grh_eq_zero_of_real_vec, grh_taylor_line_eq_subst_jet_series, grh_proj_real_of_mem_finite_part, grh_differentiable_entire_theta]
uses_definitions: [grh_cm_type_2, grh_weil_data, grh_space_2, grh_space_finite_part, grh_jet_series, grh_entire_theta, grh_proj_real, grh_real_vec_2]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "Space.eq_zero_of_jetSeries_eq_zero"
  module: "New.Curve.FrameSections"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "New/Curve/FrameSections.lean"
  lines: "42-46"
  statement_hash: "bd3869bd6e30"
  proof_hash: "b6ae459c6c14"
---

## Statement

Let $`E`$ be a CM number field with a [chosen complex embedding inducing each infinite place](../definitions/grh_cm_type_2.md), equipped with [Weil data](../definitions/grh_weil_data.md) $`\mathcal W_E`$. Let $`n`$ be a finite index set, and let $`V`$ be a [Hermitian space with an adelic point](../definitions/grh_space_2.md) whose sign function is identically $`+1`$. Thus $`V`$ consists of a matrix $`J`$ over $`E`$ indexed by $`n\times n`$ and an invertible adelic matrix $`x`$ with $`x^*J_{\mathbb A}x=I`$, where $`J_{\mathbb A}`$ is obtained by applying the diagonal embedding entrywise.

Let $`f\in\mathcal S(V)`$ lie in the [finite part](../definitions/grh_space_finite_part.md) $`\mathcal W_f(V)`$, the complex linear span of the finite Heisenberg translates of the vacuum. For any $`a\in\mathbb C`$ with $`a\ne0`$, if $`T_{V,a} f=0`$ as a formal power series in variables indexed by $`X=\mathrm{Inf}(E)\times n`$ (where $`\mathrm{Inf}(E)`$ is the set of infinite places of $`E`$), then $`f=0`$. Here $`T_{V,a} f`$ is the [scaled theta jet series](../definitions/grh_jet_series.md), whose coefficient at $`z^\alpha`$ is $`a^{|\alpha|}\theta_V\bigl(I_V(v_\alpha)f\bigr)/\alpha!`$, where $`I_V`$ is the integrated Heisenberg representation, $`\alpha\in\mathbb N^X`$, $`|\alpha|=\sum_{i\in X}\alpha_i`$, $`\alpha!=\prod_{i\in X}\alpha_i!`$, and $`v_\alpha`$ is the Fock vector of the monomial $`z^\alpha`$.

## Proof

Membership in the finite part gives $`P^\infty_Vf=f`$ for the [real vacuum projection](../definitions/grh_proj_real.md) $`P^\infty_V`$, since [the real vacuum projection fixes the finite part](grh_proj_real_of_mem_finite_part.md). Since the sign function is identically $`+1`$, the fact that [the normalized theta function of a real vacuum vector is entire](grh_differentiable_entire_theta.md) implies that the [entire theta function](../definitions/grh_entire_theta.md) $`\Theta_f=\theta^{\mathrm{ent}}_f`$ is complex differentiable on all of $`\mathbb C^X`$.

Fix $`y\in\mathbb C^X`$ and define $`g_y(t)=\Theta_f(a(t y))`$ for $`t\in\mathbb C`$. The map $`t\mapsto a(t y)`$ is continuous and complex linear, since each coordinate is multiplication by the fixed scalar $`a y_i`$ and $`X`$ is finite. The chain rule makes $`g_y`$ complex differentiable on all of $`\mathbb C`$. By the [Taylor series of the theta function along a complex line](grh_taylor_line_eq_subst_jet_series.md), the Taylor series of $`g_y`$ at zero is obtained from $`T_{V,a} f`$ by substituting $`z_i=y_i t`$ for each $`i\in X`$. Each substituted series has zero constant term, so formal substitution is defined and sends the zero series to zero. Thus $`T_{V,a} f=0`$ implies that the Taylor series of $`g_y`$ is zero. The zero function is complex differentiable everywhere and has zero Taylor series. Since entire functions are determined by their Taylor series at zero, $`g_y=0`$ on all of $`\mathbb C`$.

Evaluating at $`t=a^{-1}`$ gives $`\Theta_f(y)=0`$, since $`a(a^{-1}y)=y`$. By definition,

```math
\Theta_f(y)=\frac{f(\lambda_\infty(y))}{\exp\!\left(-\tfrac12\sum_{i\in X}|y_i|^2\right)},
```

where $`\lambda_\infty`$ is the [archimedean vector embedding](../definitions/grh_real_vec_2.md) and evaluation of $`f`$ uses the theta-functional realization of $`\mathcal S(V)`$. The complex exponential is nonzero, so $`f(\lambda_\infty(y))=0`$. This holds for every $`y\in\mathbb C^X`$. The [vanishing criterion from archimedean theta evaluations](grh_eq_zero_of_real_vec.md) now gives $`f=0`$.


## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/New/Curve/FrameSections.lean#L42-L46)

```lean
lemma Space.eq_zero_of_jetSeries_eq_zero [Field E] [CMType E] [WeilData E] {V : Space E n 1} {f}
  (hf : f ∈ V.finitePart) {a} (ha : a ≠ 0) (h : V.jetSeries a f = 0) : f = 0 := eq_zero_of_realVec
  fun y ↦ by simpa [entireTheta, realVac, *] using congr($(eq_of_taylorAtZero_eq (g := 0) (by
  fun_prop (disch := aesop)) (by simp) ((taylor_line_eq_subst_jetSeries hf a y).trans
  (h ▸ (subst_coe 0).trans (by aesop)))) a⁻¹)
```
