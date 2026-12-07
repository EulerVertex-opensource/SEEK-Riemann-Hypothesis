---
type: lemma
title: "Weighted-norm bound for a Fock-space-valued function scaled by a Fock vector"
status: draft
source:
  kind: note
depends_on: [grh_weighted_norm_smul]
uses_definitions: [grh_fock_space, grh_weighted_norm, grh_real_measure]
tags: [lean, lean-source-deps, grh-lean, native]
formal:
  system: lean4
  decl: "lintegral_weightedNorm_smul_le"
  module: "Lib.Weil.Fock.MixedFockModel"
  repo: "https://github.com/lsernau/grh-lean"
  rev: "72fead102f663d5c7a407964a13dc0cf9d977207"
  file: "Lib/Weil/Fock/MixedFockModel.lean"
  lines: "74-78"
  statement_hash: "8796275d568d"
  proof_hash: "2f32fc5e2d0f"
---

## Statement

Let $`\iota,\kappa`$ be finite index sets, $`\varepsilon\colon\iota\to\{\pm1\}`$, $`\eta\colon\kappa\to\{\pm1\}`$. Let $`v`$ be an element of the [Fock space](../definitions/grh_fock_space.md) $`\mathcal F_\varepsilon`$, viewed as a continuous function $`v\colon\mathbb C^\iota\to\mathbb C`$. Let $`F\colon\mathbb C^\iota\to\mathcal F_\eta`$ be any map, let $`N,N'`$ be natural numbers and $`C\in[0,\infty]`$. For a Fock vector $`w`$ on $`\mathbb C^J`$, let $`\|w\|_{(M)}=\int^-(1+\|y\|)^M\,|w(y)|\,d\mu_J(y)\in[0,\infty]`$ be its [weighted norm](../definitions/grh_weighted_norm.md), with $`\|\cdot\|`$ the sup norm and $`\mu_J`$ the [scaled Lebesgue measure](../definitions/grh_real_measure.md), Lebesgue measure divided by $`\pi^{|J|}`$. Assume $`\|F(y)\|_{(N')}\le C(1+\|y\|)^N`$ for every $`y\in\mathbb C^\iota`$. Then $`\int^-_{\mathbb C^\iota}\|v(y)F(y)\|_{(N')}\,d\mu_\iota(y)\le C\,\|v\|_{(N)}`$.

## Proof

By homogeneity of the weighted norm and the hypothesis, $`\|v(y)F(y)\|_{(N')}=|v(y)|\,\|F(y)\|_{(N')}\le C(1+\|y\|)^N|v(y)|`$ for every $`y`$. Integrating this pointwise bound and pulling the constant $`C\in[0,\infty]`$ out of the lower integral, which is allowed because $`y\mapsto(1+\|y\|)^N|v(y)|`$ is measurable ($`v`$ is continuous), gives $`C\|v\|_{(N)}`$; all arithmetic is in $`[0,\infty]`$ with $`0\cdot\infty=0`$.

## Formalization

[Pinned Lean declaration](https://github.com/lsernau/grh-lean/blob/72fead102f663d5c7a407964a13dc0cf9d977207/grh-compact/src/Lib/Weil/Fock/MixedFockModel.lean#L74-L78)

```lean
/-- If F maps ℂ^ι to a Fock space with mom_{N'}(F(y)) ≤ C(1 + ‖y‖)^N for all y (sup norm), then
∫ mom_{N'}(v(y)F(y)) dy ≤ C·mom_N(v) for v in the Fock space on ℂ^ι; dy is Lebesgue measure
divided by π^|ι|. -/
lemma lintegral_weightedNorm_smul_le {κ} [Fintype κ] {η} {F : _ → @fockSpace κ _ η} {N N' C} (h :
  ∀ y, weightedNorm N' (F y) ≤ C *
  (1 + ‖y‖ₑ) ^ N) : ∫⁻ y, weightedNorm N' (v y • F y) ∂realMeasure ι ≤ C * weightedNorm N v := by
  grw [(weightedNorm_smul ..).le, h, weightedNorm, ← lintegral_const_mul]
  ac_nf; fun_prop
```
